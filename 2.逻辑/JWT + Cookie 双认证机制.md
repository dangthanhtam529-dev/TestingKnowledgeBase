---
title: JWT + Cookie 双认证机制
created: 2026-06-20
tags: [#逻辑, #鉴权, #接口测试]
type: 逻辑
status: 完成
confidence: ⭐⭐⭐
---

# JWT + Cookie 双认证机制

> 现代 Web 应用常同时用 JWT（HTTP Header）和 Cookie（浏览器自动带），测试时要分清

## 一、为什么

不同客户端用不同凭证：

| 客户端 | 凭证类型 | 存储位置 | 传递方式 |
|---|---|---|---|
| **API（requests）** | JWT | HTTP Header | `Authorization: Bearer xxx` |
| **浏览器（Playwright）** | Cookie | 浏览器 Cookie Jar | 自动带，无需手动 |
| **移动端** | JWT | 内存 / Keychain | HTTP Header |

**RuoYi-Vue 同时支持**：
- API 调用用 JWT（Header）
- 前端用 Cookie + localStorage（自动管理）

## 二、原理示意

**API 调用流程**：
```
Client                 Server
  |                       |
  |--POST /login--------->|
  |<--200 {access_token}--|
  |                       |
  |--GET /projects-------|
  |   Authorization:      |
  |   Bearer <token>      |
  |<--200 [projects]------|
```

**浏览器调用流程**：
```
Browser                Server
  |                       |
  |--POST /login--------->|
  |<--200 Set-Cookie: Admin-Token=...|
  |                       |
  |--GET /projects-------|
  |   Cookie: Admin-Token=xxx  (浏览器自动)
  |<--200 [projects]------|
```

## 三、测试侧适配

**接口测试（requests）**：
```python
# BaseClient 内部自动加 Header
self.session.headers["Authorization"] = f"Bearer {token}"
```

**UI 测试（Playwright）**：
```python
# 用 storage_state 复用 Cookie
context = browser.new_context(storage_state=auth_state)
page = context.new_page()
# Cookie 自动带，无需代码处理
```

## 四、为什么两个机制要并存

| 场景 | 用哪个 | 原因 |
|---|---|---|
| 第三方 API 调用 | JWT | 浏览器 Cookie 不可控 |
| 服务器到服务器 | JWT | 无浏览器 |
| 同源 Web | Cookie | 安全（HttpOnly 防 XSS） |
| 单页应用（SPA）| Cookie | 自动管理 |
| 跨域 | 两者都需配 CORS | |

## 五、刷新 token 的差异

| 机制 | 刷新方式 | 风险 |
|---|---|---|
| JWT | 客户端用 refresh_token 调 `/refresh` | refresh_token 泄露 |
| Cookie | 服务端检查 cookie 过期返新 cookie | CSRF 攻击 |

## 六、适用范围

- ✅ **适用**：所有现代 Web 应用
- ✅ **适用**：测试设计鉴权时

## 七、关联

- [[鉴权失败必须显式抛错]]
- [[storage_state 复用机制必须有测试触发才会生成]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：fastapi 项目 + RuoYi 实践
- **可信度**：⭐⭐⭐（多次实测）