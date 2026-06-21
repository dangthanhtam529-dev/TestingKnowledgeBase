---
title: 接口测试 - 写操作必须用 fixture
created: 2026-06-20
tags: [#规则, #接口测试, #数据隔离]
type: 规则
status: 完成
confidence: ⭐⭐⭐
---

# 接口测试 - 写操作必须用 fixture

> 所有 add / update / delete 测试，必须基于 `created_*_id` fixture

## 一、为什么

直接拿列表数据当操作对象存在 3 个风险：
1. **误删真实业务数据**（不知道列表里那行是啥）
2. **测试间强耦合**（中间跑别的测试可能改列表顺序）
3. **CI 跑挂**（测试顺序变了就拿错对象）

## 二、怎么做

```python
# ✅ 正确：用 fixture 自建数据
@pytest.fixture
def created_project_id(auth_client):
    api = NursingProjectAPI(auth_client)
    name = f"AUTOTEST_{uuid.uuid4().hex[:8]}"
    api.add_project(name=name, price=1.0)
    # 反查拿 ID（参见"列表反查"笔记）
    list_resp = api.get_project_list(page=1, size=20)
    rows = list_resp.json().get("rows", [])
    pid = next(r["id"] for r in rows if r["name"] == name)
    yield pid
    # teardown 自动清理
    api.delete_project(pid)


def test_update_project(created_project_id, auth_client):
    api = NursingProjectAPI(auth_client)
    api.update_project(pid=created_project_id, name="新名字")
    # ...
```

## 三、反例

```python
# ❌ 拿列表最后一行当操作对象
def test_delete_project(auth_client):
    api = NursingProjectAPI(auth_client)
    rows = api.get_project_list().json()["rows"]
    pid = rows[-1]["id"]  # 不知道这是谁的数据！
    api.delete_project(pid)

# ❌ 拿列表第一行
pid = rows[0]["id"]

# ❌ 跳过 fixture 直接创建
def test_add_then_delete(auth_client):
    api = NursingProjectAPI(auth_client)
    resp = api.add_project(name="test")
    pid = resp.json()["data"]["id"]  # 后端不返 data，崩溃
```

## 四、适用范围

- ✅ **适用**：所有写操作（add / update / delete）
- ✅ **适用**：依赖其他测试数据的测试（用 fixture 链）
- ❌ **不适用**：纯查询测试（直接拿真实数据测也行）

## 五、关联

- [[接口测试 - 数据命名规则]]
- [[接口测试 - 列表反查拿 ID]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework（2026-06-02 P1-1 修复）
- **可信度**：⭐⭐⭐（解决过真实事故）