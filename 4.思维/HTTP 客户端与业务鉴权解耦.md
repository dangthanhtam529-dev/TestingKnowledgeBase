---
title: HTTP 客户端与业务鉴权解耦
created: 2026-07-13
tags: [#思维, #接口测试, #Http客户端, #依赖倒置, #鉴权, #conftest, #Session级Fixture]
type: 思维
status: 完成
confidence: ⭐⭐
---

# HTTP 客户端与业务鉴权解耦

> 一句话总结：**通用 HTTP 客户端只暴露"设置 token"和"注册登录回调"两个窄接口，"怎么登录"的具体协议留给调用方（一般是 conftest 的 session 级 fixture）实现——本质是依赖倒置（DIP）的应用。**

## 一、为什么

写测试框架时第一反应是：客户端应该自带登录——毕竟每个项目都要登录。顺手就写成：

```python
class BaseClient:
    def login(self, username, password):
        resp = self.post("/test/login", json={"u": username, "p": password})
        self.set_auth_token(resp.json()["token"])
```

问题在于：
- **绑死了登录协议**：今天用 `/test/login` JSON，明天换 OAuth2 / SSO / mTLS 都要改客户端
- **绑死了登录路径**：今天客户端是测试专用接口，明天项目要切正式接口又要改
- **绑死了错误处理**：登录失败要怎么抛？抛错还是静默？谁决定？

本质错误：**让"通用工具层"依赖"业务知识"**。

依赖方向反了。HTTP 客户端不该懂"项目怎么登录"。

## 二、怎么做

正解是把鉴权拆成两层：

### 第 1 层：BaseClient 暴露窄接口

```python
class BaseClient:
    def set_auth_token(self, token: str):
        """把 token 塞进 session.headers['Authorization']"""
        self.session.headers.update({"Authorization": f"Bearer {token}"})

    def set_login_handler(self, handler):
        """只存一个回调引用，不执行登录"""
        self._login_handler = handler

    def _request(self, method, endpoint, **kwargs):
        # 收到 401 时：调 self._login_handler() 拿新 token → 重试
        if response.status_code == 401 and self._login_handler:
            new_token = self._login_handler()
            if new_token:
                self.set_auth_token(new_token)
                # continue 重试
```

核心：**客户端不知道登录协议是什么**。它只知道"给我个能拿 token 的东西就行"。

### 第 2 层：具体登录协议放进 conftest 的 fixture

```python
@pytest.fixture(scope="session")
def auth_token(api_client, login_credentials):
    """获取 token —— 登录协议在这里实现"""
    resp = api_client.post("/test/login", json=login_credentials)
    if resp.status_code != 200:
        pytest.skip(...)
    return resp.json()["token"]


@pytest.fixture(scope="session")
def auth_client(api_client, auth_token, login_credentials):
    api_client.set_auth_token(auth_token)

    def _refresh():
        """token 过期时的刷新逻辑 —— 失败语义在这里定义"""
        resp = api_client.post("/test/login", json=login_credentials)
        if resp.status_code != 200:
            raise APIError(f"刷新 token 失败(status={resp.status_code}): {resp.text[:200]}")
        # ... 解析 token ...
        return token

    api_client.set_login_handler(_refresh)
    return api_client
```

`auth_client` 同时做三件事：
1. **Scope 匹配**：登录是 session 级共享状态，用 pytest fixture 管理天然贴合
2. **协议替换**：换一个登录协议只改这一处，BaseClient 不动
3. **失败语义自定义**：刷新失败怎么报、报什么信息，全都业务化（错误带 status_code 和响应体前 200 字符）

## 三、反例（千万别这么干）

### ❌ 反例 1：客户端写死登录

```python
class BaseClient:
    def login_with_credentials(self, username, password):
        return self.post("/test/login", json={"u": username, "p": password})

class BaseClient:
    def refresh_token(self):
        # 写死走某条刷新路径
        ...
```

**为什么错**：客户端变成了"只服务于这一个项目的特定测试环境"的工具。换个项目要重写。

### ❌ 反例 2：用全局单例管理 token

```python
class TokenManager:
    _instance = None
    token = None

    def get_token(self):
        if not self.token:
            self.token = self._login()
        return self.token
```

**为什么错**：
- pytest-xdist 多个 worker 进程没法共享内存（每个 worker 独立导入 conftest、独立状态），全局单例要么失效、要么出并发问题
- fixture 作用域天然处理了"按 session / function 复用"的语义，**不需要再造一个单例层**

### ❌ 反例 3：客户端把"登录失败重试"和"登录失败报错"都做

```python
class BaseClient:
    def set_login_handler(self, handler):
        self._login_handler = handler

    def _request(self, ...):
        if response.status_code == 401 and self._login_handler:
            new_token = self._login_handler()
            if not new_token:
                raise APIError("刷新失败")  # ← 客户端决定"抛错"
```

**为什么错**：业务方可能想要"失败时静默 + 重试一次 + 二次失败再返 401"，也可能想要"失败时直接返 401"。**失败语义是业务决策，不是协议决策**。客户端应该只负责"调回调"，不负责"调回调之后怎么处理"。

正例里，把"失败抛 APIError"放在 `_refresh` 闭包里——业务方自己决定。

## 四、适用范围

- ✅ **适用**：
  - 写通用 HTTP 客户端基类 / SDK / 工具库（不只是 BaseClient）
  - 任何"通用层 + 业务协议"分层的设计场景
  - 当客户端可能被多个项目 / 多个场景复用
  - 当登录协议可能演进（JSON→OAuth2→SSO）

- ❌ **不适用**：
  - 单项目单场景的脚本（一次性的就别分两层了）
  - 登录协议**永远不会变**且**永远不会换项目**的工具（强行解耦反而拖慢开发）
  - 框架作者想让用户**完全不用关心鉴权**的场景（比如 Playwright 的 storage state——已经帮你做了全套，不暴露底层接口）

## 五、关联

- [[反查 vs 直连数据库 - 测试验证的权衡]]（同样是"工具层 vs 业务层"的取舍）
- [[鉴权失败必须显式抛错]]（1.规则，本设计在错误处理上的具体落地）
- [[Session fixture 失败用 SKIP 不用 assert]]（session 级 fixture 的失败语义）
- [[接口测试 - 写操作必须用 fixture]]（fixture 设计原则的姊妹篇）

---

## 元信息
- **创建时间**：2026-07-13
- **来源**：G:\software_test\api-test-framework 项目设计讨论（auth_client fixture 与 BaseClient 的分层）
- **可信度**：⭐⭐（已验证一轮；属于"清晰的设计原则但需更多项目印证"）
