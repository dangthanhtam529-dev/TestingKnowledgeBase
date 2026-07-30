---
title: JMeter - 必须显式设置 Content-Type Header 即便 body 是 JSON
created: 2026-07-10
tags: [#工具, #JMeter, #性能测试, #HTTP, #Content-Type, #JSON]
type: 工具
status: 完成
confidence: ⭐⭐
---

# JMeter - 必须显式设置 Content-Type Header 即便 body 是 JSON

> 请求体是标准 JSON ≠ 服务器知道它是 JSON，必须在 Header 里显式声明 Content-Type: application/json，否则 400

## 一、为什么

**诡异现象**：
- 请求路径 ✓
- 请求体（Body Data 里写的标准 JSON）✓
- 跑起来 → **接口返回 400 Bad Request**
- 后端日志：`JSON parse error` / `Required request body is missing`

**根因**：
- HTTP 是**无状态协议**，请求体里写什么**服务器不知道**
- 服务器靠 `Content-Type` Header 决定**怎么解析请求体**
- 没设 / 设错 → 服务器**不知道怎么解析** → 400

**JMeter 默认行为**（坑在这里）：
- POST/PUT 请求**不会自动**加 `Content-Type: application/json`
- 它默认加的是 `Content-Type: text/plain`（从 Body Data 来的）
- 或者**完全不发送** Content-Type Header

## 二、怎么做

### 步骤 1：每个 POST/PUT 请求下加 HTTP Header Manager

请求上右键 → Add → Config Element → **HTTP Header Manager**

### 步骤 2：加这条 Header

| Name | Value |
|---|---|
| `Content-Type` | `application/json` |
| `Accept` | `application/json`（建议同时加，RESTful 习惯）|

### 步骤 3：验证（用 View Results Tree）

跑一次后看请求的 **Request Headers**（在 Sampler result 里）：
- ✅ 看到 `Content-Type: application/json` → 正确
- ❌ 看到 `Content-Type: text/plain` 或没这条 → 漏配

## 三、反例（千万别这么干）

### ❌ 反例 1：信任 JMeter 默认

- 以为"Body Data 写了 JSON，JMeter 会自动加 Header"
- 跑出来全 400
- 排查 1 小时才发现是 Header 问题

### ❌ 反例 2：只配 Authorization 头不配 Content-Type

- 上一个坑（鉴权）的笔记里只提了 `Authorization`
- 以为鉴权就够了
- **实际**：鉴权 OK，但服务器解析 Body 失败 → 还是 400

### ❌ 反例 3：Header Manager 放错位置

- 把 HTTP Header Manager **放在登录请求下**
- 期望"所有请求继承"
- ❌ **HTTP Header Manager 不会跨 Sampler 继承**
- 必须在**每个需要此 Header 的请求下都加**

> 💡 想"全局继承"？把 HTTP Header Manager 放在**线程组**或**HTTP Request Defaults** 下

### ❌ 反例 4：JSON 写错还怪 Header

```json
{"username":"test", "password":test123}   // ❌ password 没引号
```

- Body JSON 格式错，服务器解析失败 → 400
- **这时候是 Body 的问题，不是 Header 的问题**
- 别误以为"Header 设了怎么还 400"

## 四、常见 Content-Type 对照表

| 数据格式 | Content-Type 值 |
|---|---|
| **JSON**（最常见）| `application/json` |
| 表单（key=value&key=value）| `application/x-www-form-urlencoded` |
| 文件上传 | `multipart/form-data; boundary=----xxx`（JMeter 自动生成）|
| XML | `application/xml` 或 `text/xml` |
| 纯文本 | `text/plain`（一般不推荐）|

## 五、适用范围

- ✅ **适用**：所有 POST / PUT / PATCH 请求（带 Body 的）
- ✅ **适用**：JSON、表单、XML 等所有数据格式
- ❌ **不适用**：GET / DELETE 请求（一般无 Body）
- ❌ **不适用**：文件上传（用 `multipart/form-data`，JMeter 的 Files Upload Tab 会自动配）

## 六、关联

- [[JMeter - Cookie 缺失时用 JSON Extractor 提取 Token 做身份认证]]（同系列，建议一起配）
- [[HTTP Header Manager 作用域问题]]（如果有该笔记）

---

## 元信息

- **创建时间**：2026-07-10
- **来源**：性能测试实操（2026-07-09）
- **可信度**：⭐⭐（单次验证，可推广）