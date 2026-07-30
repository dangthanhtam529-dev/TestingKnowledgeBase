---
title: 真实事故 - 用 rows[-1] 误删生产数据
created: 2026-06-20
tags: [#经验, #数据隔离, #事故]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# 真实事故 - 用 rows[-1] 误删生产数据

> `rows[-1]` / `rows[0]` 拿 ID 是定时炸弹——测试通过但可能删了别人的数据，必须用 fixture + 唯一前缀 + 反查拿自己建的 ID

## 一、发生时间
2026-06-02（api-test-framework 审查时发现 + 早前 fastapi 项目类似事故）

## 二、触发场景
跑测试清理数据时，`test_delete_nursing_project` 直接拿 `rows[-1]["id"]` 当删除目标。

## 三、现象
- 测试跑通（删除成功）
- **但不知道删的是哪条数据**——可能是真实业务项目
- 业务侧第二天发现某项目不见了

## 四、根因
```python
# ❌ 致命代码
rows = api.get_project_list().json()["rows"]
pid = rows[-1]["id"]  # 不知道指向谁
api.delete_project(pid)
```

**为什么指向"最后"也危险**：
- 列表默认按 `created_at desc` 排序，但后端可能改排序
- 别的测试加了数据就乱套
- 单独跑某个测试时列表为空 → IndexError

## 五、修复
引入 `created_project_id` fixture（参见 [[接口测试 - 写操作必须用 fixture]]）：
- 自己建数据、自己删数据
- 用 `AUTOTEST_<uuid8>` 唯一名称
- 创建后 list 反查拿 ID

## 六、教训
> **"列表的最后一行"也是真实数据。**
> **测试代码里永远不应该假设"我知道这是谁"。**

### 引申规则
- 任何 `rows[N]` / `rows[-1]` / `rows[0]` 都视为危险
- 写操作必须基于自建数据
- fixture teardown 是最后防线，不能省

## 七、适用范围
- ✅ 所有 API 测试
- ✅ 所有写操作（add / update / delete）

## 八、关联
- [[接口测试 - 不能用 rows[-1] 或 rows[0] 拿 ID]]
- [[接口测试 - 写操作必须用 fixture]]
- [[接口测试 - 数据命名规则]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework P1-1 + fastapi 项目
- **可信度**：⭐⭐⭐（真实事故）