---
title: JMeter - Cookie 缺失时用 JSON Extractor 提取 Token 做身份认证
created: 2026-07-10
tags: [#工具, #JMeter, #性能测试, #鉴权, #Cookie, #Token, #JSON Extractor]
type: 工具
status: 完成
confidence: ⭐⭐
---

# JMeter - Cookie 缺失时用 JSON Extractor 提取 Token 做身份认证

> 响应只有 JSON 没 Set-Cookie 时，HTTP Cookie Manager 帮不上忙，必须用 JSON Extractor + 用户定义变量 + HTTP Header Manager 串联

## 一、为什么

JMeter 的 HTTP Cookie Manager **只处理 HTTP 协议层的 `Set-Cookie` 响应头**。

但现代应用（特别是前后端分离的 API）登录返回的是 JSON：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**症状**：
- 响应里**没有 `Set-Cookie` 头**
- HTTP Cookie Manager 完全不起作用
- 后续请求缺 `Authorization` 头 → **全部 401**
- 排查半天才发现"原来根本没存 Cookie"

## 二、怎么做

**完整链路**：登录请求 → JSON Extractor 提取 → 用户定义变量 → 后续请求 HTTP Header Manager 带 Header

### 步骤 1：登录请求

```
POST /api/login
Body: {"username": "test", "password": "test123"}
```

### 步骤 2：加 JSON Extractor（后置处理器）

在登录请求上右键 → Add → Post Processors → **JSON Extractor**

| 字段 | 值 | 说明 |
|---|---|---|
| **Variable name** | `auth_token` | 后续引用名（自定义） |
| **JSONPath Expression** | `$.data.token` | 按实际响应 JSON 路径调整 |
| **Match Numbers** | `1` | 取第一个匹配 |
| **Default Value** | `NOT_FOUND` | 提取失败时用这个（避免空引用）|
| **Compute concatenation var** | ❌ 不勾 | 单值提取不需要 |

### 步骤 3：HTTP Header Manager（在每个需要鉴权的请求下）

Add → Config Element → **HTTP Header Manager**

| Name | Value |
|---|---|
| `Authorization` | `Bearer ${auth_token}` |
| `Content-Type` | `application/json` |

> 💡 多个请求都要鉴权时，把 HTTP Header Manager 放到 **线程组** 下面，所有请求继承

### 步骤 4：调试（强烈推荐）

在登录请求下加 **Debug PostProcessor**（Add → Post Processors → Debug PostProcessor）

跑一次后看 **View Results Tree** → 选登录请求的 Debug Sampler → Response Body → 找 `auth_token` 字段

- ✅ 看到 `auth_token=eyJhbGciOiJIUzI1NiIs...` → 提取成功
- ❌ 看到 `auth_token=NOT_FOUND` → JSONPath 写错了，回步骤 2 改

## 三、反例（千万别这么干）

### ❌ 反例 1：只配 HTTP Cookie Manager 就完事

- 以为 Cookie Manager 能搞定所有鉴权
- 跑线程组：登录成功 → 后续请求**全部 401**
- 排查半天发现响应里**根本没 `Set-Cookie`**

### ❌ 反例 2：每个请求硬编码 token

- 从登录响应**手动复制 token** 到剪贴板
- 粘到每个请求的 Header 里
- token 过期 → **全部重改**

### ❌ 反例 3：用正则提取器（Regular Expression Extractor）

```regex
token" : "(.+?)"
```

- 响应里如果 token 出现在别的地方（注释、错误消息）→ **误匹配**
- JSON 响应**就应该用 JSON Extractor**，正则留给非结构化文本

### ❌ 反例 4：JSONPath 写错路径还硬跑

- `$.data.token` 写成了 `$.data.accessToken`（大小写不一致）
- 不加 Debug PostProcessor 调试
- 跑 1000 个线程才发现 1000 个 401

## 四、适用范围

- ✅ **适用**：性能测试，登录接口返 JSON 不返 Cookie
- ✅ **适用**：所有"前后端分离"应用
- ✅ **适用**：任何需要 Bearer Token 鉴权的 API
- ❌ **不适用**：传统服务端渲染的 Web 应用（用 Cookie 即可）
- ❌ **不适用**：浏览器 E2E 测试（用 Playwright 的 storage_state 复用）

## 五、关联

- [[真实事故 - Git 历史泄露 Apifox Token]]（Token 安全管理）
- [[JWT + Cookie 双认证机制]]（底层原理）
- [[鉴权失败必须显式抛错]]（应用层配合）
- [[5xx 静默重试可能掩盖 bug]]（token 过期可能被静默重试掩盖）

---

## 元信息

- **创建时间**：2026-07-10
- **来源**：性能测试实操（2026-07-09）
- **可信度**：⭐⭐（单次验证，可推广）