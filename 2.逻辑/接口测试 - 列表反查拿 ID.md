---
title: 接口测试 - 列表反查拿 ID
created: 2026-06-20
tags: [#逻辑, #接口测试, #数据隔离]
type: 逻辑
status: 完成
confidence: ⭐⭐⭐
---

# 接口测试 - 列表反查拿 ID

> 后端 create 不返 ID 时，create 后立刻 list + 按唯一字段反查

## 一、为什么

RuoYi 风格后端 create 接口只返 `{code, msg}`：
- 客户端拿不到新对象 ID
- 但又必须知道 ID 才能做后续操作
- **唯一可靠的办法**：list 后按唯一字段过滤

**前提条件**：
- 创建时用了**唯一字段**（如 `name = "AUTOTEST_xxx"`）
- 列表接口能查到
- 业务侧允许短时间内看到这个数据

## 二、原理示意

```
1. POST /projects {name: "AUTOTEST_abc123"}
   ↓
2. 响应: {code: 200, msg: "操作成功"}
   ↓ （没有 ID）
3. GET /projects?page=1&size=50
   ↓
4. rows = [...]
5. next(r for r in rows if r["name"] == "AUTOTEST_abc123")
   ↓
6. 拿到 ID = 42
```

## 三、怎么做

```python
@pytest.fixture
def created_project_id(auth_client):
    api = ProjectAPI(auth_client)
    unique_name = f"AUTOTEST_{uuid.uuid4().hex[:8]}"
    
    # 1. 创建（用唯一标记）
    api.add_project(name=unique_name, price=1.0)
    
    # 2. list 反查（遍历全表）
    list_resp = api.get_project_list(page=1, size=50)
    rows = list_resp.json().get("rows", [])
    match = next(
        (r for r in rows if r.get("name") == unique_name),
        None
    )
    
    # 3. 兜底：找不到就 skip
    if not match:
        pytest.skip(f"未找到创建的项目: {unique_name}")
    
    yield match["id"]
    
    # 4. teardown 自动清理
    api.delete_project(match["id"])
```

## 四、反例

```python
# ❌ size=1 假设
rows = api.get_project_list(size=1).json()["rows"]
pid = rows[0]["id"]  # 拿到的是列表第一行（不是刚创建的）

# ❌ 不按唯一字段过滤
rows = api.get_project_list()
pid = rows[0]["id"]  # 真实业务数据

# ❌ list size 不够
rows = api.get_project_list(page=1, size=10).json()["rows"]
# 如果业务有 20+ 条，可能查不到刚创建的
```

## 五、关键参数

| 参数 | 推荐值 | 原因 |
|---|---|---|
| `page` | 1 | 默认第一页 |
| `size` | 50-100 | 业务一般 < 50 条，足够 |
| 唯一字段 | `name` | 大多数业务有 name 字段 |
| 唯一前缀 | `AUTOTEST_` | 避免与业务冲突 |

## 六、适用范围

- ✅ **适用**：create 不返 data 的后端（RuoYi 风格）
- ✅ **适用**：任何需要"创建后立刻拿 ID"的场景
- ❌ **不适用**：create 返 data 的现代 API（直接拿更简单）

## 七、关联

- [[后端 create 不返回 data 是常见反 RESTful]]
- [[接口测试 - 数据命名规则]]
- [[接口测试 - 不能用 rows[-1] 或 rows[0] 拿 ID]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework（P1-1 设计选择）
- **可信度**：⭐⭐⭐（核心模式）