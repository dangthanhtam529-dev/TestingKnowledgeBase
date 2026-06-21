---
title: 接口测试 - 不能用 rows[-1] 或 rows[0] 拿 ID
created: 2026-06-20
tags: [#规则, #接口测试, #反模式]
type: 规则
status: 完成
confidence: ⭐⭐⭐
---

# 接口测试 - 不能用 rows[-1] 或 rows[0] 拿 ID

> 禁止用列表的"第一个"或"最后一个"作为操作对象

## 一、为什么

`rows[-1]` / `rows[0]` 看似简单，**风险极大**：
1. 不知道指向什么数据 → **误删真实业务**
2. 强依赖列表排序稳定性 → 别的测试加了数据就乱套
3. CI 跑顺序变了就挂 → 不可移植
4. 单测时单独跑 `pytest test_x.py` 也可能挂

**真实事故**：fastapi 项目曾因这个误删真实护理项目数据。

## 二、怎么做

```python
# ✅ 正确：用 fixture 自建数据
def test_delete_project(created_project_id, auth_client):
    api = ProjectAPI(auth_client)
    api.delete_project(pid=created_project_id)
    # fixture teardown 自动处理


# ✅ 正确：按唯一字段过滤
list_resp = api.get_project_list(page=1, size=20)
rows = list_resp.json().get("rows", [])
match = next(
    (r for r in rows if r["name"] == f"AUTOTEST_{unique_marker}"),
    None
)
```

## 三、反例

```python
# ❌ 拿最后一个
pid = rows[-1]["id"]  # 不知道这是谁的

# ❌ 拿第一个
pid = rows[0]["id"]    # 不知道为什么是第一个

# ❌ 用 size=1 拿唯一一个
pid = api.get_project_list(size=1).json()["rows"][0]["id"]
# 列表为空时崩溃；非空时拿的是真实数据

# ❌ 用 random.choice
pid = random.choice(rows)["id"]  # 不靠谱
```

## 四、适用范围

- ✅ **适用**：所有 GET 列表 → 拿 ID → 操作的链路
- ❌ **不适用**：纯查询（只看不操作）

## 五、关联

- [[接口测试 - 写操作必须用 fixture]]
- [[接口测试 - 数据命名规则]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework（P1-1 修复）+ fastapi 误删事故
- **可信度**：⭐⭐⭐（真实事故）