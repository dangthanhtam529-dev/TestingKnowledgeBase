---
title: RuoYi 后端 PUT 不带路径 ID
created: 2026-06-20
tags: [#逻辑, #RuoYi, #接口契约]
type: 逻辑
status: 完成
confidence: ⭐⭐⭐
---

# RuoYi 后端 PUT 不带路径 ID

> RuoYi 的 PUT 请求不带 `/{id}` 路径参数，ID 放在请求 body 里

## 一、为什么

RuoYi 是国内用得最多的快速开发框架之一。它的"惯例"：

| 操作 | HTTP | 路径 | ID 位置 |
|------|------|------|---------|
| 列表分页 | GET | `/list` | query string |
| 详情 | GET | `/{id}` | 路径参数 |
| 新增 | POST | `/` | body |
| **更新** | **PUT** | **`/`** | **body（不在路径）** |
| **删除** | **DELETE** | **`/{ids}`** | **路径参数（批量）** |
| **导出** | **POST** | **`/export`** | query string |

## 二、原理示意

**标准 RESTful**：
```http
PUT /projects/123
{ "name": "新名字" }
```

**RuoYi 实际**：
```http
PUT /projects/
{
  "id": 123,
  "name": "新名字"
}
```

## 三、怎么做（测试侧适配）

```python
# ✅ 正确：RuoYi 风格
def test_update_project(api):
    api.update_project(
        project_id=123,   # body 里
        name="新名字"
    )
    # 实际请求: PUT /projects/  body={"id": 123, "name": "新名字"}


# ❌ 错误：RESTful 风格（会 404）
def test_update_project(api):
    requests.put(f"/projects/{123}", json={"name": "新名字"})
    # RuoYi 不识别 PUT /projects/123
```

## 四、DELETE 批量删除

```http
# RuoYi：删除多个 ID 用逗号分隔
DELETE /projects/1,2,3

# 测试代码
api.delete_projects([1, 2, 3])
```

不是 `DELETE /projects/1` 也不是 `DELETE /projects?id=1,2,3`。

## 五、其他 RuoYi 特征

- 响应格式：`{code, msg, data}`
- HTTP 总是 200，错误信息在 msg
- 列表响应：`{code, msg, rows, total}`
- POST 新增**不返 data**（已记录在 [[后端 create 不返回 data 是常见反 RESTful]] 笔记）

## 六、适用范围

- ✅ **适用**：所有 RuoYi 风格后端（养老、医疗、政府类项目常见）
- ❌ **不适用**：标准 RESTful API（FastAPI 现代项目、Spring 规范项目）

## 七、关联

- [[后端 create 不返回 data 是常见反 RESTful]]
- [[接口测试 - 列表反查拿 ID]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework（CLAUDE.md + 多个模块验证）
- **可信度**：⭐⭐⭐（已踩坑）