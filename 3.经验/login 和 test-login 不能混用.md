---
title: login 和 test-login 不能混用
created: 2026-06-20
tags: [#经验, #鉴权, #P0bug]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# /login 和 /test/login 不能混用

> 初始化用 `/test/login`（无验证码）但 `_refresh` 用 `/login`（有验证码），token 过期后刷新必失败——同语义接口必须路径一致

## 一、发生时间
2026-06-02（api-test-framework P0-3 修复）

## 二、触发场景
`auth_token` fixture 初始化用 `/test/login`（无验证码），但 `_refresh` 用 `/login`（有验证码）。

## 三、现象
- 初始化登录成功
- token 过期后刷新**永远失败**
- 所有需要刷新的请求都打不通
- 报告里看不到原因（401 状态码）

## 四、根因

```python
# ✅ 初始化用 /test/login（无验证码）
def auth_token():
    resp = api_client.post("/test/login", json=creds)
    return resp.json()["data"]["access_token"]

# ❌ 刷新却用 /login（有验证码）
def _refresh():
    resp = api_client.post("/login", json=creds)  # 必然失败！
    return resp.json()["data"]["access_token"]
```

**为什么不一致**：
- 项目开发时为了测试方便加了 `/test/login`
- 但 `_refresh` 是后来加的，开发者没注意路径
- 两条路径**功能一样但要求不同**

## 五、修复

```python
def _refresh():
    # ✅ 与初始化保持一致，用 /test/login
    resp = api_client.post("/test/login", json=creds)
    # ...
```

## 六、教训

### 教训 1：**相同语义的接口必须路径一致**
"登录"这个动作在不同地方（初始化 / 刷新）应该用同一个接口。

### 教训 2：**测试专用的接口要明显标识**
- `/test/login` / `/login` 路径要明确区分
- 或者用环境变量切：`LOGIN_ENDPOINT`
- 但**不要两个地方用不同路径**

### 教训 3：**测试代码也是代码**
- 也要看调用链一致性
- 也要避免"复制粘贴改了路径忘了改其他地方"

## 七、检测方法

```bash
# 全文搜索
grep -r "login" tests/ api/ utils/
# 看哪些路径被调用，是否一致
```

## 八、关联
- [[鉴权失败必须显式抛错]]
- [[Session fixture 失败用 SKIP 不用 assert]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework 2026-06-02 P0-3
- **可信度**：⭐⭐⭐（真实 P0 bug）