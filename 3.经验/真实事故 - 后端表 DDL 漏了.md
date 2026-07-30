---
title: 真实事故 - 后端表 DDL 漏了
created: 2026-06-20
tags: [#经验, #数据库, #后端bug]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# 真实事故 - 后端表 DDL 漏了

> 后端加了实体但测试环境初始化 SQL 没同步，跑完整业务测试时才会暴露（接口本身的代码没问题）

## 一、发生时间
2026-06-12（养老照护平台入住办理测试）

## 二、触发场景
跑 `test_check_in_apply.py` 验证完整入住流程时，apply 接口直接报 SQL 错误。

## 三、现象
```
Table 'ry_zzyl.contract' doesn't exist
```

## 四、根因
后端 `Contract` 实体 / Controller / Mapper / Service **全都有**，
但 `sql/ry-zzyl_20240913.sql`（测试环境初始化脚本）里**漏了 contract 表的 DDL**。

**为什么会漏**：
- 后端开发加了实体但忘了更新初始化脚本
- 测试环境只跑那个 sql 文件，没跑过真业务
- 没有 CI / 自动校验"实体 vs DDL 一致性"

## 五、修复
- 临时补 DDL 到 `sql/contract_ddl.sql`
- 同步给后端 / 运维更新 SQL 脚本
- 建议后端加 CI：对比实体字段 vs DDL 是否一致

## 六、教训

### 教训 1：**测试能暴露"测试环境"配置问题**
正常业务流程跑测试时，"后端功能没问题但环境配错了"会被立刻发现。

### 教训 2：**DDL 与实体一致性需要自动化校验**
- 后端每次改实体都应自动生成 DDL diff
- CI 加 step：实体字段 ⊆ DDL 字段

### 教训 3：**测试数据准备不只是"调用接口"**
有时测试失败不是接口 bug，是**测试环境配置 bug**。要分清。

## 七、排查 checklist

测试报"Table doesn't exist" / "Column not found"：
- [ ] DDL 是否完整
- [ ] 数据库迁移是否执行
- [ ] 实体字段是否在 DDL 里
- [ ] 测试环境初始化脚本是否最新

## 八、关联
- [[字段长度不一致 - bed_number 255 vs elder 20]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework 2026-06-12 入住办理
- **可信度**：⭐⭐⭐（真实 bug）