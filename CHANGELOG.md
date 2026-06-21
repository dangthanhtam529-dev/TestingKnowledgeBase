# CHANGELOG - 测试规则手册

所有笔记的变更记录在这里，按时间倒序。

---

## [2026-06-20] 第一批笔记：从两个项目提炼

**问题类型**：新建（首次填充）
**改动原因**：仓库只有骨架，需要真实内容才有价值
**改动范围**：从 `api-test-framework` 和 `full-stack-fastapi-template-master` 提炼 27 篇笔记

**改动清单**：

### 1.规则（8 篇新增）

| 笔记 | 来源 | 类型 |
|---|---|---|
| 接口测试 - 数据命名规则 | api-test-framework | P1 |
| 接口测试 - 写操作必须用 fixture | api-test-framework | P1 |
| 接口测试 - 不能用 rows[-1] 或 rows[0] 拿 ID | api-test-framework + fastapi | P1 |
| 接口测试 - 业务结果断言优于业务码 | api-test-framework | P2 |
| 接口测试 - 异常场景断言业务结果 | api-test-framework | P2 |
| 鉴权失败必须显式抛错 | api-test-framework | P0 |
| Session fixture 失败用 SKIP 不用 assert | api-test-framework | P0 |
| 配置文件含敏感信息必须加 .gitignore | fastapi | 安全 |

### 2.逻辑（6 篇新增）

| 笔记 | 来源 |
|---|---|
| FastAPI 路由按注册顺序匹配 | fastapi |
| 后端 create 不返回 data 是常见反 RESTful | api-test-framework |
| 接口测试 - 列表反查拿 ID | api-test-framework |
| RuoYi 后端 PUT 不带路径 ID | api-test-framework |
| 前后端字段不一致的根因 | fastapi |
| JWT + Cookie 双认证机制 | api-test-framework + fastapi |

### 3.经验（8 篇新增）

| 笔记 | 严重度 |
|---|---|
| 🔥 真实事故 - 用 rows[-1] 误删生产数据 | P1 事故 |
| 🔥 真实事故 - 后端表 DDL 漏了 | P1 |
| 🔥 真实事故 - Git 历史泄露 Apifox Token | 安全 |
| 🔥 字段长度不一致 - bed_number 255 vs elder 20 | P1 |
| assert_json_has 用 None 判断存在性的 bug | P2 |
| /login 和 /test/login 不能混用 | P0 |
| 多 worker 写同一日志文件行交错 | P0 |
| 5xx 静默重试可能掩盖 bug | 待评估 |

### 4.思维（5 篇新增）

| 笔记 | 核心观点 |
|---|---|
| 反查 vs 直连数据库 - 测试验证的权衡 | 反查是妥协方案，不是最优 |
| 评估后不改的纪律 | 决策 + 文档化 = 责任 |
| 业务假设不成立就不写测试 | 主动评估业务前提 |
| 死代码保留 vs 删除的判断标准 | 不删不是懒，删不是负责 |
| 测试覆盖率的价值 vs 维护成本 | ROI 计算 |

### 5.工具（4 篇新增）

| 笔记 | 适用 |
|---|---|
| pytest-xdist 并行 - 导出文件加 worker_id 后缀 | 并行跑测试 |
| FastAPI 路由冲突调试技巧 | 调试 404 错误 |
| requests 默认连接池够用原则 | 不要预先优化 |
| responses 库固定版本防兼容问题 | mock 库稳定性 |

### 元信息更新

| 文件 | 改动 |
|---|---|
| `README.md` | 加 5 维度速览 + 快捷入口 + 来源说明 |
| `1.规则/README.md` ~ `5.工具/README.md` | 加全部笔记链接 |
| `CHANGELOG.md` | 本文件 |

**统计**：
- 总笔记数：31 篇
- 5 维度全覆盖
- 来源：2 个项目
- 平均每篇 5-10 分钟可读完

**下一步**：
- 每周踩坑持续补充
- 月底整体扫一遍
- 季度大整理

---

## [2026-06-20] 仓库初始化

**问题类型**：新建
**改动原因**：测试经验缺乏统一沉淀，散落在各项目 / 文档 / 记忆中
**改动范围**：仓库骨架

**改动清单**：

| 文件 | 改动 |
|------|------|
| `README.md` | **新增**：仓库入口 + 5 维度速览 + 快捷入口 |
| `CLAUDE.md` | **新增**：AI 协作说明 |
| `CHANGELOG.md` | **新增**：本文件 |
| `0.元信息/笔记模板.md` | **新增**：统一笔记模板（4 必填 + 三段式） |
| `0.元信息/命名规范.md` | **新增**：文件 / 标签命名规则 |
| `0.元信息/README.md` | **新增**：元信息目录说明 |
| `1.规则/README.md` ~ `5.工具/README.md` | **新增**：5 个维度目录的索引页 |

**设计决策**：

| 决策 | 选择 | 原因 |
|---|---|---|
| 仓库位置 | `G:\agent_eaplore\TestingKnowledgeBase\` | 个人知识库，与 Copaw / 项目代码分离 |
| 维度划分 | 5 个（规则 / 逻辑 / 经验 / 思维 / 工具） | 覆盖完整，不过细 |
| 模板结构 | 4 必填 + 三段式 | 强制 enough 信息，但不繁琐 |
| 标签体系 | 三级（维度 + 场景 + 关键词） | 检索精度高 |
| 运营节奏 | 踩坑当天写 + 每周 review | 轻量，可持续 |

---

> 📅 起始日期：2026-06-20
> 🎯 仓库目标：6 个月 50+ 篇，1 年个人测试知识资产