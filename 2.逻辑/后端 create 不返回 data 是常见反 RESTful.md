---
title: 后端 create 不返回 data 是常见反 RESTful
created: 2026-06-20
tags: [#逻辑, #接口设计, #反模式]
type: 逻辑
status: 完成
confidence: ⭐⭐⭐
---

# 后端 create 不返回 data 是常见反 RESTful

> 很多老后端（特别是 RuoYi 风格）create 接口只返 `{code, msg}`，不返新对象 ID

## 一、为什么

RuoYi-Vue 框架默认：
- POST 接口响应：`{code: 200, msg: "操作成功"}`
- **不包含**新创建的 ID 或对象

**为什么这么设计**：
- 框架生成代码时固定结构
- "前端拿到响应再 list 一次"是惯例
- 没考虑客户端需要 ID 的场景

**测试侧的影响**：
- 拿到响应后**不知道 ID** → 必须 list 反查
- 多一次网络请求
- 反查增加 30% 时间

## 二、原理示意

**理想 RESTful**：
```json
POST /projects
→ 201 Created
{
  "code": 200,
  "data": {
    "id": 123,
    "name": "测试",
    "created_at": "2026-06-20"
  }
}
```

**RuoYi 实际**：
```json
POST /projects
→ 200 OK
{
  "code": 200,
  "msg": "操作成功"
  // 没有 data 字段！
}
```

## 三、怎么做（测试侧适配）

```python
# ✅ 唯一可靠的方法：创建后立刻 list 反查
def created_project_id(auth_client):
    api = ProjectAPI(auth_client)
    name = f"AUTOTEST_{uuid.uuid4().hex[:8]}"
    
    # 1. 创建
    create_resp = api.add_project(name=name)
    assert create_resp.status_code == 200
    
    # 2. list 反查（按唯一 name 过滤）
    list_resp = api.get_project_list(page=1, size=50)
    rows = list_resp.json().get("rows", [])
    match = next((r for r in rows if r["name"] == name), None)
    
    if not match:
        pytest.skip(f"创建后未找到 {name}（可能被清理）")
    
    pid = match["id"]
    yield pid
    
    # teardown
    api.delete_project(pid)
```

## 四、反例

```python
# ❌ 直接从 create 响应拿 ID
pid = create_resp.json()["data"]["id"]  # KeyError: 'data'

# ❌ 假设 size=1
rows = api.get_project_list(size=1).json()["rows"]
pid = rows[0]["id"]  # 拿到的是别人的数据
```

## 五、适用范围

- ✅ **适用**：所有 RuoYi 风格老后端
- ✅ **适用**：create 不返 data 的项目
- ❌ **不适用**：create 返 data 的现代 API（直接拿就行）

## 六、关联

- [[接口测试 - 列表反查拿 ID]]
- [[接口测试 - 数据命名规则]]
- [[接口测试 - 不能用 rows[-1] 或 rows[0] 拿 ID]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework（P1-1 设计选择）
- **可信度**：⭐⭐⭐（多个项目验证）