# Tiphia Comment Mail Push Plugin

评论邮件推送与找回密码插件。插件分为后端和前端两部分，当前仓库只提供插件代码，不会自动集成到 TiphiaPress 主项目。

## 功能

- 新评论邮件通知。
- SMTP 配置面板。
- 登录页找回密码入口。
- 找回密码邮件发送。
- 重置链接过期时间配置。
- 支持 SMTP 无加密、SSL、TLS。
- 支持是否需要 SMTP 服务器认证。

## 目录结构

```text
tiphia-plugin-comment-mail-push/
  backend/       Rust 后端插件 crate
  frontend/      前端插件代码和后台配置面板
  .gitignore
  README.md
```

## 后端插件

后端 crate 位于 `backend/`。

主要文件：

- `src/lib.rs`：插件 manifest、hook、路由注册。
- `src/config.rs`：配置结构和默认值。
- `src/schema.rs`：后台自动表单 schema。
- `src/mailer.rs`：SMTP 发信封装。
- `src/password_reset.rs`：找回密码 token 生成、hash、过期时间和 URL 拼接。
- `src/routes.rs`：公开配置、找回密码、重置密码 API。

### 后端路由

插件注册在 `/api/v1` 下，提供：

```text
GET  /api/v1/comment-mail-push/config
POST /api/v1/comment-mail-push/password/forgot
POST /api/v1/comment-mail-push/password/reset
```

### 评论推送

后端插件监听：

```rust
Hook::AfterCommentCreate
```

当插件已在后台插件列表启用，且 `comment_push_enabled = true`、SMTP 配置完整时，新评论创建后会发送邮件。邮件失败只记录日志，不阻断评论创建流程。

### 找回密码

当插件已在后台插件列表启用，且 `password_reset_enabled = true`、SMTP 配置完整、`password_reset_base_url` 已配置时，前端可以请求找回密码。插件会：

1. 根据用户名或邮箱查找用户。
2. 生成一次性 token。
3. 将 token hash 后存入 `options` 表。
4. 发送重置链接到账号邮箱。
5. 用户提交 token 和新密码后，更新密码 hash。
6. 将 token 记录置空，避免重复使用。

找回密码接口不会暴露账号是否存在，避免账号枚举。

## 配置 JSON 示例

```json
{
  "enabled": true,
  "comment_push_enabled": true,
  "password_reset_enabled": true,
  "reset_token_ttl_minutes": 30,
  "comment_notify_email": "admin@example.com",
  "from_name": "TiphiaPress",
  "from_email": "noreply@example.com",
  "reply_to_email": "support@example.com",
  "password_reset_base_url": "https://blog.example.com/admin/login?reset=1",
  "smtp_host": "smtp.example.com",
  "smtp_port": 587,
  "smtp_username": "noreply@example.com",
  "smtp_password": "replace-with-smtp-password",
  "smtp_auth_required": true,
  "smtp_encryption": "tls"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `enabled` | boolean | 插件总开关。默认 `false`。 |
| `comment_push_enabled` | boolean | 是否启用评论邮件推送。 |
| `password_reset_enabled` | boolean | 是否启用找回密码。启用后前端登录页可显示入口。 |
| `reset_token_ttl_minutes` | number | 找回密码邮件过期时间，单位分钟，建议 10 到 60。 |
| `comment_notify_email` | string | 评论通知收件邮箱。为空时发送到发件邮箱。 |
| `from_name` | string | 发信人名称。 |
| `from_email` | string | 发件邮箱地址。 |
| `reply_to_email` | string | 邮件回复地址，即 Reply-To。为空时不设置。 |
| `password_reset_base_url` | string | 找回密码页面地址，插件会追加 `token` 参数。 |
| `smtp_host` | string | SMTP 服务器地址。 |
| `smtp_port` | number | SMTP 端口。常见：25、465、587。 |
| `smtp_username` | string | SMTP 登录用户。 |
| `smtp_password` | string | SMTP 登录密码，建议使用应用专用密码。 |
| `smtp_auth_required` | boolean | 是否需要服务器验证。 |
| `smtp_encryption` | string | `none`、`ssl`、`tls`。 |

## SMTP 加密模式

| 模式 | 说明 | 常见端口 |
| --- | --- | --- |
| `none` | 无安全加密。仅建议内网或测试使用。 | 25 |
| `ssl` | 隐式 SSL。连接建立即加密。 | 465 |
| `tls` | STARTTLS。先连接再升级加密。 | 587 |

## 前端插件

前端目录位于 `frontend/`。

主要文件：

- `index.tsx`：注册前端插件。
- `CommentMailPushConfigPanel.tsx`：后台配置页面。
- `PasswordRecoveryEntry.tsx`：登录页找回密码入口和重置表单。
- `api.ts`：公开 API 请求。
- `config.ts`：配置默认值与规范化。
- `styles.css`：插件样式。

前端插件注册：

```tsx
registerFrontendPlugin({
  name: "tiphia-comment-mail-push",
  backendNames: ["tiphia-comment-mail-push", "tiphia-plugin-comment-mail-push"],
  adminConfigPanel: CommentMailPushConfigPanel,
  hooks: [
    {
      hook: "admin.auth.form.after",
      order: 80,
      render: (context) => <PasswordRecoveryEntry mode={String(context.mode || "login")} />,
    },
  ],
});
```

## 集成提示

本目录暂时不自动集成到主项目。之后要启用时通常需要：

1. 将 `backend/` 作为后端插件 crate 引入后端 workspace 或复制到 `tiphia/plugins/tiphia-plugin-comment-mail-push`。
2. 在后端主程序中调用插件 `register`。
3. 将 `frontend/` 复制到 `tiphia-frontend/src/plugins/tiphia-comment-mail-push`。
4. 在前端插件入口中导入该插件。
5. 构建后端和前端。
6. 在后台插件页启用插件并保存 SMTP 配置。

## 安全注意事项

- 插件默认禁用，配置完整且启用后才生效。
- 找回密码 token 只存 hash，不存原文。
- 找回密码接口不暴露账号是否存在。
- SMTP 密码属于敏感配置，生产环境应限制数据库和后台访问权限。
- `password_reset_base_url` 必须是可信前端地址，避免把 token 发往错误域名。
- `reply_to_email` 是邮件回复地址，也就是邮件头里的 Reply-To；它不是找回密码跳转地址。
- 生产环境建议使用 `ssl` 或 `tls`，不要使用 `none`。


