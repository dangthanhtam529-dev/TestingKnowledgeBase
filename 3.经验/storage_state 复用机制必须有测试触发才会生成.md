---
title: storage_state 复用机制必须有测试触发才会生成
created: 2026-06-23
tags: [#经验, #Playwright, #fixture, #鉴权]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# storage_state 复用机制必须有测试触发才会生成

> auth_state fixture 是 session 级的，只有被 logged_in_page 依赖时才会触发登录和保存

## 一、为什么

Playwright 的 `storage_state` 复用架构写好了代码，但 `reports/auth_state.json` 始终不存在。

**原因**：fixture 依赖链没有被任何测试触发：
```
fresh_login_page → page（不触发 auth_state）
page（不触发 auth_state）
logged_in_page → auth_state（才会触发登录 + 保存）
```

现有测试全用 `fresh_login_page` 或 `page`，`auth_state` 从未被调用。

## 二、怎么做

必须有一个测试使用 `logged_in_page` fixture：

```python
def test_login_via_storage_state(self, logged_in_page):
    """触发 auth_state 生成"""
    page = logged_in_page
    dashboard = DashboardPage(page)
    assert dashboard.is_logged_in()
```

**复用机制**：
1. 首次运行：`auth_state` → `_do_login_and_save()` → 保存到 `reports/auth_state.json`
2. 后续运行：直接读取缓存文件，跳过登录
3. 缓存失效：`logged_in_page` 检测到 URL 仍为 `/login` → 自动重新登录

## 三、反例（千万别这么干）

```python
# ❌ 所有测试都用 fresh_login_page（每次都完整登录，慢）
def test_xxx(self, fresh_login_page): ...

# ❌ 所有测试都用 page（未登录，无法测业务）
def test_xxx(self, page): ...

# ❌ 以为代码写了就会自动执行（fixture 必须被依赖才触发）
# auth_state fixture 存在 ≠ 会被调用
```

## 四、适用范围

- ✅ Playwright fixture 体系下的登录态复用
- ✅ 任何 session 级缓存机制
- ❌ token-based 鉴权（不需要 storage_state）

## 五、关联

- [[Vue 3 RuoYi 移除了 .user-name 用 .user-avatar 判断登录]]

---

## 元信息

- **创建时间**：2026-06-23
- **来源**：ui-test-framework storage_state 不生成问题
- **可信度**：⭐⭐⭐（已验证通过）
