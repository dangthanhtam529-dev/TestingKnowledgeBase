---
title: Session fixture 失败用 SKIP 不用 assert
created: 2026-06-20
tags: [#规则, #pytest, #接口测试]
type: 规则
status: 完成
confidence: ⭐⭐⭐
---

# Session fixture 失败用 SKIP 不用 assert

> Session 级 fixture（auth_token 等）失败时用 `pytest.skip()`，不要 `assert`

## 一、为什么

`scope="session"` 的 fixture 用 `assert` 失败会：
- **整个 session 终止**
- 所有依赖该 fixture 的测试全部 ERROR（不是 SKIP）
- 报告里一片红，看不出"登录失败"vs"业务逻辑失败"

## 二、怎么做

```python
# ✅ 正确：失败 SKIP，让不需要登录的测试继续跑
@pytest.fixture(scope="session")
def auth_token(api_client):
    resp = api_client.post("/test/login", json=login_creds)
    if resp.status_code != 200:
        pytest.skip(
            f"登录失败 (status={resp.status_code})，跳过认证测试: "
            f"{resp.text[:200]}"
        )
    return resp.json()["data"]["access_token"]


# ✅ 关键字段缺失也 SKIP（不是 assert）
if "access_token" not in resp.json().get("data", {}):
    pytest.skip("登录响应缺少 access_token 字段")
```

## 三、反例

```python
# ❌ 用 assert 会让 session 终止
@pytest.fixture(scope="session")
def auth_token(api_client):
    resp = api_client.post("/test/login", json=login_creds)
    assert resp.status_code == 200  # 失败 = session 终止
    return resp.json()["data"]["access_token"]
```

## 四、适用范围

- ✅ **适用**：所有 scope="session" / scope="module" 的 fixture
- ✅ **适用**：登录、外部服务连接、配置文件加载
- ❌ **不适用**：scope="function" 的 fixture（这种该 assert 失败）

## 五、关联

- [[鉴权失败必须显式抛错]]
- [[pytest fixture scope 选择]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework（2026-06-02 P0-2 修复）
- **可信度**：⭐⭐⭐（解决过 ERROR 报告问题）