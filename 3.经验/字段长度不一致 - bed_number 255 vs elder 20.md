---
title: 字段长度不一致 - bed_number 255 vs elder 20
created: 2026-06-20
tags: [#经验, #数据库, #后端bug]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# 字段长度不一致 - bed_number 255 vs elder 20

> 同一业务字段在两张表里长度不一致（255 vs 20），用 UUID 前缀测试数据时直接撞墙

## 一、发生时间
2026-06-12（养老照护平台入住办理测试）

## 二、触发场景
跑入住 apply 接口，6 张表联动时直接报 SQL 错误。

## 三、现象
```
Data too long for column 'bed_number' at row 1
```

## 四、根因

| 表 | 字段 | 类型 | 长度 |
|---|---|---|---|
| `bed` | `bed_number` | varchar | **255** |
| `elder` | `bed_number` | varchar | **20** |

apply 时直接把 `bed.bedNumber` 写入 `elder.bed_number`：
- bedNumber 超过 20 字符 → 必失败

**为什么会这样**：
- `bed_number` 是同一个业务字段，但被两张表分别定义
- 没人保证两边长度一致
- 测试数据第一次比较短，没暴露；改成 `ATB_<uuid8>` 后超过 20

## 五、修复
**临时方案**：测试数据用 `ATB_` 前缀（避开 20 字符限制）

```python
# conftest.py
@pytest.fixture
def created_bed_id(auth_client):
    bed_number = f"ATB_{uuid.uuid4().hex[:8]}"  # 短前缀避开 elder 字段限制
    # ...
```

**根本方案（待后端做）**：
- 统一 bed_number 字段长度（建议 64）
- 或用外键引用而非字符串复制

## 六、教训

### 教训 1：**同样的"业务字段"在多张表里的 schema 必须一致**
`bed_number` 在 `bed` 和 `elder` 两表都出现，应该长度一致。

### 教训 2：**测试数据的"长度"也是边界条件**
- 用 `AUTOTEST_<uuid8>`（20+ 字符）时要意识到字段长度限制
- `ATB_<uuid8>`（12 字符）更安全
- 或者测试数据用更短的前缀

### 教训 3：**DDL 缺陷会被真实测试暴露**
不是接口本身的 bug，是 schema 设计的隐性不一致。**写完整业务测试能抓到**。

## 七、检测方法

```sql
-- 找同名字段在不同表的长度
SELECT TABLE_NAME, COLUMN_NAME, COLUMN_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE COLUMN_NAME = 'bed_number';
```

## 八、关联
- [[真实事故 - 后端表 DDL 漏了]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework 2026-06-12 入住办理
- **可信度**：⭐⭐⭐（真实 bug）