---
title: assert_json_has 用 None 判断存在性的 bug
created: 2026-06-20
tags: [#经验, #断言工具, #边界条件]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# assert_json_has 用 None 判断存在性的 bug

> 断言工具不能用"值是否为 None"判断"字段是否存在"——`{"data": None}` 时字段存在但工具会误判不存在

## 一、发生时间
2026-06-02（api-test-framework 审查时发现）

## 二、触发场景
断言工具 `assert_json_has` 用"值是否为 None"判断字段存在性。

## 三、现象
```python
# 字段存在但值为 None 时被误判为"不存在"
response = {"data": None}
assert_json_has(response, "data")  # ❌ 报错！
```

## 四、根因

```python
# ❌ 错误实现
def assert_json_has(response, key_path):
    value = _get_json_value(response, key_path)
    if value is None:
        raise AssertionError(f"字段 {key_path} 不存在")
    # 但 value is None 也可能是字段存在但值为 None
```

## 五、修复

**新增强函数**：`assert_json_field_exists`

```python
def assert_json_field_exists(response, key_path):
    """严格按"路径完整性"判断存在性，与值无关"""
    if not _path_exists(response, key_path):
        raise AssertionError(f"字段 {key_path} 不存在")
```

**配套**：`assert_json_missing` 同步修复（之前 JSON 解析失败时静默通过）。

## 六、教训

### 教训 1：**断言工具的边界条件要严格测试**
- `{"data": None}` 测 `data` 存在
- `{"data": {"list": null}}` 测 `data.list` 存在
- `{}` 测 `data` 不存在
- 响应非合法 JSON

### 教训 2：**"宽松判断"和"严格判断"是两个工具**
- `assert_json_has`：宽松（值非 None 即视为存在）—— 业务断言
- `assert_json_field_exists`：严格（只看路径完整性）—— 结构断言
- 不能用同一个函数做两件事

### 教训 3：**静默通过（return None）是大忌**
断言失败应该**报错**，不能"宽容地返回"。否则测试不报错 = 没有测试。

## 七、行为对比表

| 场景 | assert_json_has | assert_json_field_exists |
|---|---|---|
| `{"data": null}` 验 data | ❌ 误判不存在 | ✅ 通过 |
| `{"data": {...}}` 验 data | ✅ 通过 | ✅ 通过 |
| `{"data": {"list": null}}` 验 `data.list` | ❌ 误判 | ✅ 通过 |
| `{}` 验 data | ❌ 报错 | ❌ 报错 |
| `{"count": 0}` 验 count | ✅ 通过 | ✅ 通过 |

## 八、关联
- [[接口测试 - 业务结果断言优于业务码]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework P2-4 / P2-5
- **可信度**：⭐⭐⭐（实测边界问题）