---
name: kingdee-k3cloud-integration
description: Comprehensive reference for Kingdee K3Cloud (金蝶云星空) ERP integration, including all WebAPI interfaces, authentication flows, data models, and auto-approval pipeline. Use when modifying, debugging, or extending the K3Cloud integration.
---

# 金蝶 K3Cloud 集成参考

## 架构概览

```
┌─────────────────────────┐
│   金蝶 K3Cloud ERP      │
│  (xxx.kingdee.com/k3cloud) │
└────────┬────────────────┘
         │ HTTP/WebAPI
         ▼
┌─────────────────────────┐
│  k3cloud_client.py      │  ◄── 双通道客户端（1297 行）
│  ├─ WebAPI 通道（无验证码）  │
│  └─ HTML5 表单通道（OCR）   │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Django Ninja API       │  ◄── /api/v1/ai-review/*
│  api.py (L1868-2174)    │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  React 前端              │
│  SettingsTab / DashboardTab │
└─────────────────────────┘
```

项目包含**两套并行架构**：
- **当前系统**：`newhtsc/backend/ai_review/` (Django + Django Ninja)，已上线运行
- **规划中的二代系统**：`jindie/` 目录 (FastAPI + SQLAlchemy)，尚未实施，仅供参考

> **重要**：对金蝶集成做任何修改时，优先参考当前系统 `newhtsc/backend/ai_review/`。`jindie/` 仅为规划文档。

---

## 一、全部后端 API 端点

所有端点挂在 `/api/v1/ai-review/` 下。

| 方法 | 路径 | 文件位置 | 用途 |
|------|------|---------|------|
| `POST` | `/detect-system` | api.py:1868 | 探测 URL 是否为 K3Cloud 系统 |
| `GET` | `/external-accounts` | api.py:1880 | 列出所有已配置的外部账号 |
| `POST` | `/external-accounts` | api.py:1890 | 创建新外部账号（默认 system_name="金蝶云星空"） |
| `PUT` | `/external-accounts/{acc_id}` | api.py:1907 | 更新外部账号 |
| `DELETE` | `/external-accounts/{acc_id}` | api.py:1929 | 删除外部账号 |
| `POST` | `/external-accounts/{acc_id}/fetch-environments` | api.py:1937 | 获取可用数据中心/环境列表 |
| `POST` | `/external-accounts/{acc_id}/test-login` | api.py:1950 | 测试登录（HTML5 表单方式，含 OCR） |
| `POST` | `/external-accounts/{acc_id}/pending-approvals` | api.py:1979 | 查询待审批列表（WebAPI 方式） |
| `POST` | `/auto-review` | api.py:2003 | **一键自动审批**：登录→查询→匹配规则→获取详情→下载附件→AI 分析→审批提交 |
| `GET` | `/status` | api.py:2132 | 获取全局状态（含 external_account_status） |

### detect-system 请求/响应

```json
// 请求
{ "url": "https://xxx.kingdee.com/k3cloud" }

// 响应 — api.py:1868 DetectResultSchema
{
  "reachable": true,
  "latency_ms": 245,
  "system_type": "k3cloud",          // "k3cloud" | "unknown"
  "api_support": {
    "k3cloud_webapi": true,          // WebAPI 端点是否可用
    "description": ""
  },
  "environments": [
    { "value": "xxx", "label": "xxx账套" }
  ],
  "error": null
}
```

### auto-review 请求/响应

```json
// 请求
{
  "acc_id": 1,          // 可选，外部账号 ID
  "confirm": true,      // 必须为 true 才执行审批
  "max_items": 10       // 最多处理数，默认 10，上限 50
}

// 响应 — api.py:2003 AutoReviewResult
{
  "success": true,
  "account_name": "金蝶云星空",
  "total": 10,
  "processed": 8,
  "skipped": 1,
  "approved": 5,
  "rejected": 3,
  "errors": 0,
  "items": [
    {
      "bill_no": "QJ202405001",
      "title": "某某报销单",
      "decision": "approve",        // "approve" | "reject" | "pending" | "error" | "skipped" | "audit_failed"
      "reason": "符合公司规定...",
      "review_log_id": 123,
      "audit_success": true,
      "audit_error": ""
    }
  ],
  "error": ""
}
```

---

## 二、上游 K3Cloud WebAPI 服务端点

所有在 `k3cloud_client.py` 中调用的金蝶 BOS 服务端点：

| BOS 服务路径 | 调用函数 | 用途 |
|---|---|---|
| `Kingdee.BOS.WebApi.ServicesStub.AuthService.ValidateUser.common.kdsvc` | `webapi_login()` | WebAPI 登录（无验证码） |
| `Kingdee.BOS.ServiceFacade.ServicesStub.Account.AccountService.GetDataCenterList.common.kdsvc` | `fetch_environments()` | 获取可用数据中心列表 |
| `Kingdee.BOS.ServiceFacade.ServicesStub.Account.AccountService.GetVImageInfo4CookieOnly.common.kdsvc` | `_k3cloud_login_once()` | 获取验证码图片（HTML5 登录方式） |
| `Kingdee.BOS.ServiceFacade.ServicesStub.User.UserService.GetPublicKeyInfo.common.kdsvc` | `_k3cloud_login_once()` | 获取公钥建立会话 |
| `Kingdee.BOS.ServiceFacade.ServicesStub.User.UserService.ValidateLoginInfo.common.kdsvc` | `_k3cloud_login_once()` | 提交登录凭据 |
| `Kingdee.BOS.WebApi.ServicesStub.DynamicFormService.ExecuteBillQuery.common.kdsvc` | `query_pending_via_webapi()` / `webapi_get_form_detail()` | 执行业务单据查询 |
| `Kingdee.BOS.WebApi.ServicesStub.DynamicFormService.QueryBusinessInfo.common.kdsvc` | `webapi_get_form_detail()` | 获取表单元数据（字段Key→标签） |
| `Kingdee.BOS.WebApi.ServicesStub.DynamicFormService.AttachmentDownLoad.common.kdsvc` | `webapi_download_attachment()` | 下载附件（支持分片） |
| `Kingdee.BOS.WebApi.ServicesStub.DynamicFormService.WorkflowAudit.common.kdsvc` | `webapi_audit_bill()` | 提交审批决定（通过/拒绝） |

---

## 三、数据模型

### ExternalAccount (`models.py:80-107`)

表名：`htsc_ai_external_account`

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | AutoField | 主键 |
| `system_name` | CharField(100) | 系统名称，默认 `"金蝶云星空"` |
| `login_url` | CharField(500) | K3Cloud 登录地址 |
| `acct_id` | CharField(100) | 账套 ID（数据中心） |
| `username` | CharField(100) | K3Cloud 用户名 |
| `password_encrypted` | TextField | 密码（Django Signer 签名存储） |
| `selected_env_value` | CharField(100) | 选中的环境 ID |
| `selected_env_label` | CharField(200) | 选中的环境显示名 |
| `session_data` | JSONField | K3Cloud 会话数据（含 session_id） |
| `session_expires_at` | DateTimeField | 会话过期时间 |
| `last_login_at` | DateTimeField | 上次成功登录时间 |
| `login_status` | CharField(20) | `disconnected` / `connected` / `error` |
| `error_message` | TextField | 上次错误信息 |
| `created_at` | DateTimeField | 创建时间 |
| `updated_at` | DateTimeField | 更新时间 |

### 密码加密机制 (`models.py:5-28`)

```python
# 使用 Django Signer（HMAC 签名），非真正的加密
_K3_SIGNER = Signer(salt='htsc-external-account-password')

def encrypt_password(raw: str) -> str:
    return _K3_SIGNER.sign(raw)  # → "plaintext:HMAC_signature"

def decrypt_password(signed: str) -> str:
    try:
        return _K3_SIGNER.unsign(signed)
    except BadSignature:
        return signed  # 兼容旧明文数据
```

> **安全注意**：安全审查报告 (`/www/wwwroot/hetongshencha/安全审查报告_v2.md`) 将此列为 C-03 严重风险。Signer 是签名而非加密，建议升级为 AES-256-GCM。

---

## 四、认证流程

### 方式一：WebAPI 登录（推荐，无验证码）

**函数**：`k3cloud_client.py:943` `webapi_login()`

```
POST /Kingdee.BOS.WebApi.ServicesStub.AuthService.ValidateUser.common.kdsvc
Body: { "acctID": "...", "username": "...", "password": "MD5大写(password)", "lcid": 2052 }
→ 返回 session_id + cookies
→ Session 有效期约 1 小时
```

**优点**：无需验证码识别，无需 CSRF token，适合自动化
**调用方**：`auto-review`、`pending-approvals` 端点均使用此方式

### 方式二：HTML5 表单登录（备用，含 OCR 验证码）

**函数**：`k3cloud_client.py:165` `k3cloud_login()` + `_k3cloud_login_once()`

```
1. GET 登录页面 → ASP.NET_SessionId
2. POST GetVImageInfo4CookieOnly → 验证码图片 + KDSID
3. ddddocr 识别验证码（最多重试 3 次）
4. POST GetPublicKeyInfo → 建立会话
5. POST ValidateLoginInfo → 明文密码 + 验证码 → kdservice-sessionid
```

**依赖**：`ddddocr` 库（可选，未安装时此方式不可用）
**调用方**：`test-login` 端点使用此方式

---

## 五、一键自动审批完整流程

**端点**：`POST /api/v1/ai-review/auto-review` (`api.py:2003-2128`)

```
┌────────────────────────────────────────────────────┐
│ 1. webapi_login()         登录 K3Cloud             │
│ 2. query_pending_via_webapi()  查询待审批列表      │
│ 3. _match_best_rule()     三级权重匹配审查规则      │
│    权重：流程名(1) > 标题标签(2) > 关键词(3)       │
│ 4. webapi_get_form_detail()  获取表单完整详情       │
│ 5. webapi_download_attachment_full()  下载附件     │
│ 6. services.extract_attachment_content()  提取内容 │
│ 7. PhotoVerifyRecord 照片日期分析                  │
│ 8. services.call_ai()     调用 AI 做审批决策       │
│ 9. webapi_audit_bill()    提交审批通过/拒绝         │
│10. archive.store_attachment()  归档附件（可选）     │
└────────────────────────────────────────────────────┘
```

决策结果：
- `approve` / `reject` → 调用 `webapi_audit_bill()` 提交回 K3Cloud
- `pending` / `error` → 跳过，不提交审批
- `skipped` → 无匹配规则
- `audit_failed` → 提交审批失败

---

## 六、k3cloud_client.py 核心函数清单

| 函数 | 行号 | 类型 | 用途 |
|------|------|------|------|
| `_compress_param()` | 40 | 工具 | gzip+base64 编码（ap0-ap3 参数格式） |
| `_compress_ap()` | 47 | 工具 | URL-encode + gzip+base64（ValidateLoginInfo ap 格式） |
| `_decomp_resp()` | 53 | 工具 | 解码 K3Cloud base64+gzip 响应 |
| `_build_clientinfo()` | 59 | 工具 | 构建客户端信息 blob |
| `_sd()` | 75 | 工具 | 从 URL 提取 sessions-domain |
| `fetch_environments()` | 83 | WebAPI | 获取数据中心列表 |
| `detect_system()` | 115 | WebAPI | 探测系统类型及 WebAPI 支持 |
| `k3cloud_login()` | 165 | HTML5 | 登录入口，含 OCR 重试 |
| `_k3cloud_login_once()` | 197 | HTML5 | 单次登录（5 步流程） |
| `fetch_pending_approvals()` | 334 | HTML5 | 查询待审批（`QueryProgressValue`） |
| `audit_bill()` | 506 | HTML5 | 提交审批决定 |
| `fetch_form_detail()` | 640 | HTML5 | 获取表单详情（模拟审批链） |
| `fetch_form_attachments()` | 784 | HTML5 | 下载附件 ZIP 并解压 |
| `_webapi_call()` | 925 | WebAPI | 构造 WebAPI 请求体 |
| `webapi_login()` | 943 | WebAPI | 登录（`ValidateUser`） |
| `query_pending_via_webapi()` | 983 | WebAPI | 两阶段查询待审批 |
| `webapi_download_attachment()` | 1088 | WebAPI | 分片下载附件 |
| `webapi_download_attachment_full()` | 1118 | WebAPI | 完整附件下载（自动分片拼接） |
| `webapi_audit_bill()` | 1139 | WebAPI | 提交审批（`WorkflowAudit`） |
| `webapi_get_form_detail()` | 1180 | WebAPI | 获取表单完整数据（QueryBusinessInfo + ExecuteBillQuery） |

### 辅助函数

| 函数 | 文件 | 行号 | 用途 |
|------|------|------|------|
| `md5_password()` | services.py | 369 | 密码 MD5 大写哈希（WebAPI 登录用） |
| `encrypt_password()` | models.py | 13 | Django Signer 签名 |
| `decrypt_password()` | models.py | 20 | Django Signer 解签名（兼容旧明文） |

---

## 七、前端集成

### API 层 (`frontend/src/api/index.ts:377-471`)

`aiReviewApi` 对象中的金蝶相关函数：

```typescript
listExternalAccounts()      // GET ai-review/external-accounts
createExternalAccount(data) // POST ai-review/external-accounts
updateExternalAccount(id, data) // PUT ai-review/external-accounts/{id}
deleteExternalAccount(id)   // DELETE ai-review/external-accounts/{id}
fetchEnvironments(id)       // POST ai-review/external-accounts/{id}/fetch-environments
testLogin(id)               // POST ai-review/external-accounts/{id}/test-login
detectSystem(url)           // POST ai-review/detect-system
getPendingApprovals(id, limit, startRow) // POST .../pending-approvals
autoReview(accId?)          // POST ai-review/auto-review
getStatus()                 // GET ai-review/status
```

### 类型定义 (`frontend/src/api/index.ts:251-364`)

- `ExternalAccount` (L251) — 外部账号
- `DetectResult` (L266) — 系统检测结果，含 `system_type: 'k3cloud' | 'unknown'`
- `PendingApproval` (L275) — 待审批项（含 `bill_no`, `bill_type`, `submitter`, `process_name` 等）
- `PendingApprovalsResult` (L287) — 分页待审批结果
- `AIStatus` (L294) — 全局状态，含 `external_account_status`
- `AutoReviewItemResult` (L343) — 单条自动审批结果
- `AutoReviewResult` (L353) — 整次自动审批结果汇总

### UI 组件

| 组件 | 文件 | 说明 |
|------|------|------|
| `ExternalAccountsPanel` | `SettingsTab.tsx:405` | 外部账号管理面板，标题"外部系统账号（金蝶 K3Cloud WebAPI）" |
| `AccountCard` | `SettingsTab.tsx:1007` | 单个账号编辑卡片（手动编辑、自动检测、读取环境、测试登录、查询待审批） |
| `AddAccountForm` | `SettingsTab.tsx:1179` | 添加新账号表单，默认 `system_name="金蝶云星空"` |
| `PendingApprovalsPanel` | `SettingsTab.tsx:1302` | 待审批单据列表，含 match-rule 匹配和"发起审查"按钮 |
| `DetectResultPanel` | `SettingsTab.tsx:1415` | 系统检测结果显示（`system_type=k3cloud` → 显示"金蝶 K3Cloud"） |
| `DashboardTab 外部系统状态` | `DashboardTab.tsx:189` | 仪表盘"外部系统"面板，显示"金蝶 K3Cloud"连接状态 |
| `AutoReviewResultPanel` | `DashboardTab.tsx:240` | 自动审批结果面板 |
| `RuleFormDialog` | `RuleFormDialog.tsx:105` | 规则表单中的 `match_process` 提示："匹配 K3Cloud 流程名，如'文件签发审批'" |

---

## 八、关键文件路径速查

```
# 核心后端
newhtsc/backend/ai_review/k3cloud_client.py       # K3Cloud WebAPI 客户端（1297 行）
newhtsc/backend/ai_review/models.py:80-107         # ExternalAccount 模型
newhtsc/backend/ai_review/models.py:5-28           # 密码加密/解密工具
newhtsc/backend/ai_review/api.py:1868-2174         # 所有金蝶 API 端点
newhtsc/backend/ai_review/services.py:369-371      # md5_password() 工具函数
newhtsc/backend/ai_review/migrations/0001_initial.py:40-62  # ExternalAccount 建表迁移
newhtsc/backend/ai_review/management/commands/migrate_external_passwords.py  # 密码迁移命令

# 前端
newhtsc/frontend/src/api/index.ts:251-364          # 金蝶相关 TypeScript 类型
newhtsc/frontend/src/api/index.ts:377-471          # 金蝶相关 API 函数
newhtsc/frontend/src/features/ai-review/tabs/SettingsTab.tsx    # 外部账号配置 UI
newhtsc/frontend/src/features/ai-review/tabs/DashboardTab.tsx   # 仪表盘状态和自动审批
newhtsc/frontend/src/features/ai-review/dialogs/RuleFormDialog.tsx  # 规则匹配提示

# 文档与规划
k3cloud_pending_api.md                             # K3Cloud 待审批查询 API 规范
金蝶云星空WebAPI接口说明书_V6.0.docx               # 金蝶官方 WebAPI 文档
金蝶 WebAPI 的三种登录方式.docx                    # 登录方式文档
安全审查报告_v2.md                                 # 安全审查（含 C-03 密码风险）
恢复隐藏功能方案.md                                 # 隐藏功能恢复计划
jindie/系统实现计划.md                              # 二代系统规划（FastAPI）
jindie/BOS_HtmlConsole对接排查手册.md               # 移动端对接排查指南
jindie/模型调研报告.md                              # AI 模型选型
```

---

## 九、常见开发任务

### 新增外部系统类型支持
1. 在 `ExternalAccount` 模型中添加新字段（或用 `system_name` 区分）
2. 在 `k3cloud_client.py` 中实现新系统的客户端函数
3. 在 `api.py` 中添加新端点或扩展已有端点
4. 在前端 `SettingsTab.tsx` 中添加系统检测和配置 UI

### 调试登录问题
- 检查 `login_status` 状态：`ExternalAccount.objects.first().login_status`
- 查看错误信息：`ExternalAccount.objects.first().error_message`
- 通过 `test-login` 端点手动测试
- 查看 Django 日志中的 K3Cloud 客户端日志

### 调试自动审批
- 确认 `confirm=true` 参数已传
- 确认账号密码已配置且 `login_status='connected'`
- 确认有启用的 `ReviewType` 且 `match_process` 匹配 K3Cloud 流程名
- 检查 `ReviewLog` 中的 `ai_raw_response` 和 `decision`

### 测试审查规则对 K3Cloud 流程的匹配
```bash
curl -X GET "http://localhost:8000/api/v1/ai-review/match-rule?process_name=文件签发审批"
```

---

## 十、安全注意事项

1. **密码存储**：当前使用 Django Signer（HMAC 签名），不是真正的加密。DB 泄露后攻击者可解出明文。建议升级为 AES-256-GCM。参见 `安全审查报告_v2.md` C-03。

2. **会话数据**：K3Cloud session_id 以明文 JSON 存储于 `session_data` 字段，DB 泄露可被重放。

3. **auto-review 端点**：需 `confirm=true` 参数才执行，但无用户级权限控制。当前通过前端确认弹窗保护。

4. **密码传输**：前端到后端的密码传输依赖 HTTPS 保护，`test-login` 和创建/更新账号时密码以明文传输。
