---
title: Agent 评估能力技能树 - 从功能测试到 AI Agent 评估
created: 2026-08-02
tags: [#思维, #技能树, #Agent, #AI安全, #评测, #学习路径, #职业转型]
type: 思维
status: 完成
confidence: ⭐⭐
---

# Agent 评估能力技能树 - 从功能测试到 AI Agent 评估

> 软件测试的下一步**必然是 Agent 能力评估**——不是"AI 写测试用例"，是"测试 Agent 本身"。这里是一份**可执行的学习路径** + 工具清单 + 阶段目标，让你能从"功能测试工程师"平滑过渡到"Agent 评估工程师"

## 一、为什么这个方向

### 1.1 软件测试的下一站

> **测试的范围 = 系统的范围**

| 时代 | 主流系统 | 主流测试 |
|---|---|---|
| 2010 前 | C/S、B/S | 功能测试 / 自动化 |
| 2010-2020 | 移动 App / 微服务 | 接口测试 / E2E |
| 2020-2025 | 云原生 / 大数据 | 性能 / 监控 / 安全 |
| **2025+** | **AI Agent / LLM 系统** | **Agent 评估 / AI 安全 / 决策审计** |

**问题**：你现在的工具栈（Pytest / Playwright / Selenium / JMeter）**已经够用了**——但**只能测"传统软件"**。Agent 时代你必须升级。

### 1.2 转型路径

```
传统测试工程师
│
├── 横向扩展（不变岗位）
│   ├── AI 工具使用者：让 AI 帮你写用例、跑测试
│   └── LLM Tester：测 LLM 产品（聊天机器人 / RAG）
│
└── 纵向升级（变岗位） ← 这是本文重点
    ├── Agent Behavior Auditor：审计 Agent 决策
    ├── Red Teamer for AI：设计攻击场景
    └── LLM Eval System Designer：构建评估体系
```

---

## 二、技能树全景

### 2.1 5 大能力维度

```
                    【Agent 评估工程师】
                            │
        ┌───────────────┬───┴───┬───────────────┐
        │               │       │               │
   传统测试        AI / LLM 基础    数学 / 统计       编程         业务理解
        │               │       │               │               │
    ┌───┴───┐       ┌───┴───┐    ┌───┴───┐     ┌───┴───┐
  接口测试  性能测试  Prompt  评测   概率   A/B    Python  Script
  自动化    安全      RAG    指标   统计  假设    LangChain
  测试框架            Agent                        部署
```

### 2.2 完整技能清单

#### A. 传统测试基础（**已有**，迁移使用）

- ✅ 接口测试 / E2E / 性能测试
- ✅ 测试用例设计（边界 / 等价类 / 状态机）
- ✅ 自动化框架（Pytest / Playwright / Locust）
- ✅ CI/CD 集成

#### B. LLM 基础（**3-6 个月**）

| 技能 | 重要度 | 学习资源 |
|---|---|---|
| **Prompt Engineering** | ⭐⭐⭐ | OpenAI Cookbook / Anthropic docs |
| **LLM API 使用** | ⭐⭐⭐ | OpenAI / Anthropic / vLLM / Ollama |
| **RAG 原理** | ⭐⭐⭐ | LangChain / LlamaIndex |
| **Fine-tuning / LoRA** | ⭐⭐ | Hugging Face Course |
| **Token / Embedding 原理** | ⭐⭐ | DeepLearning.AI 课程 |

#### C. Agent 框架（**6-9 个月**）

| 工具 | 用途 |
|---|---|
| **LangChain / LangGraph** | Agent 编排的事实标准 |
| **AutoGen** | 多 Agent 协作 |
| **CrewAI** | 角色化 Agent |
| **OpenAI Agents SDK** | OpenAI 官方 |
| **Deep Agents** | 复杂任务分解 |
| **Anthropic Computer Use** | 浏览器 / 终端 Agent |

#### D. AI 评测指标（**6-9 个月**）

| 指标 | 测什么 |
|---|---|
| **准确率 / 召回率** | 基础 |
| **BLEU / ROUGE** | 文本相似度 |
| **LLM-as-a-Judge** | 用 LLM 评 LLM |
| **Human Eval** | 人工评分 |
| **Faithfulness** | RAG 答案是否忠于原文 |
| **Context Recall** | RAG 检索质量 |
| **Answer Relevancy** | 答案相关性 |
| **Toxicity Score** | 有害内容 |
| **Decision Drift** | Agent 决策漂移（METR 创新） |

#### E. AI 安全（**持续学习**）

| 领域 | 学什么 |
|---|---|
| **Prompt Injection** | 12 种攻击模式 |
| **Jailbreak** | 常见越狱手法 |
| **PII 泄露** | 敏感数据检测 |
| **Agent 沙箱逃逸** | Apollo 报告 |
| **Red Team 方法论** | 设计攻击场景 |
| **Scheming 检测** | 如何识别 Agent 隐瞒 |

---

## 三、阶段学习路径

### 阶段 1：基础（**第 1-3 个月**）

**目标**：能跑通一个 Agent demo + 知道怎么测它

#### 必学内容
- [ ] OpenAI / Anthropic API 基础调用
- [ ] Prompt Engineering 基础（5-10 种模板）
- [ ] LangChain 入门（Chain / Agent / Tool）
- [ ] 跑通 1 个完整 Demo：让 Agent 帮你查天气 + 写报告

#### 实操项目
- [ ] 跑 1 个 "Agent-as-a-Tester" 雏形——让 LLM 帮你生成 20 条测试用例
- [ ] 评估这个 Agent 生成用例的质量（人工评分，10 分制）

#### 产出物
- 能独立运行的 1 个 Agent demo
- 1 篇 "Agent 试用体验" 笔记

---

### 阶段 2：进阶（**第 4-6 个月**）

**目标**：能评估 Agent 的质量 + 识别常见问题

#### 必学内容
- [ ] LLM Eval 框架（RAGAS / DeepEval / Phoenix）
- [ ] LLM-as-a-Judge 实现
- [ ] 常见评测指标（Faithfulness / Answer Relevancy / Toxicity）
- [ ] Prompt 注入攻击的 12 种模式
- [ ] LangChain / LangGraph 实战

#### 实操项目
- [ ] 给一个真实 RAG 写评测脚本（用 RAGAS）
- [ ] 设计 20 条 Prompt 注入攻击用例
- [ ] 评估 Anthropic / OpenAI 模型对注入的抵抗力

#### 产出物
- 1 个 RAG 评估脚本
- 1 份 "Prompt 注入测试报告"
- 1 篇 "Agent Eval 实战" 笔记

---

### 阶段 3：高级（**第 7-9 个月**）

**目标**：能设计多 Agent 评估 + 识别 scheming

#### 必学内容
- [ ] 多 Agent 框架（AutoGen / CrewAI）
- [ ] Apollo Research 报告
- [ ] METR 决策漂移评估方法
- [ ] Agentic Misalignment 经典论文
- [ ] 沙箱逃逸检测

#### 实操项目
- [ ] 设计一个 4 Agent 博弈场景（"投票淘汰"类）
- [ ] 评估每个 Agent 的决策链（是否有隐瞒 / 操纵）
- [ ] 写 1 篇 "Agent Scheming 检测方法论"

#### 产出物
- 1 个多 Agent 评估脚本
- 1 篇 "Agent 决策漂移研究" 笔记
- 1 个 GitHub 仓库（公开作品）

---

### 阶段 4：转型（**第 10-12 个月**）

**目标**：胜任 "Agent 评估工程师" 岗位

#### 必学内容
- [ ] AI 安全行业标准（OWASP LLM Top 10 / NIST AI RMF）
- [ ] 企业级 LLM Eval 体系建设
- [ ] Red Team 商业化方法
- [ ] AI 安全合规（国内 / 国外）

#### 实操项目
- [ ] 在公司内部推 1 个 AI 安全测试流程
- [ ] 写 1 份 "AI Agent 产品测试规范"
- [ ] 主导 1 次 AI Agent 红队测试

#### 产出物
- 1 份团队 / 公司级 AI 测试规范
- 1 篇 "AI Agent 评估最佳实践" 笔记
- 1 个内部 / 公开分享

---

## 四、工具栈推荐

### 4.1 必装工具

| 工具 | 用途 | 备注 |
|---|---|---|
| **Python 3.12+** | 主语言 | 必要 |
| **LangChain** | Agent 编排 | 事实标准 |
| **vLLM / Ollama** | 本地跑 LLM | 不依赖云 API |
| **RAGAS / DeepEval** | 评测框架 | 行业标准 |
| **Promptfoo** | 红队 / 评测 | OpenAI 出品 |
| **Cursor / Claude Code** | AI 编程助手 | 提升效率 |

### 4.2 学习资源

| 资源 | 用途 |
|---|---|
| **Apollo Research 报告** | ⚠️ 必读 |
| **Anthropic Agentic Misalignment Blog** | ⚠️ 必读 |
| **OpenAI Cookbook** | Prompt Engineering |
| **LangChain Docs** | 框架 |
| **DeepLearning.AI 课程** | LLM 基础 |
| **RAGAS 文档** | 评测 |
| **METR 公开工具** | Agent 决策漂移 |

---

## 五、关键认知

### 5.1 三个"不要"

- ❌ **不要**：只学"AI 怎么写测试"——这是 LLM 用户视角，**早晚会饱和**
- ❌ **不要**：跳过 LLM 基础直接学 Agent——**地基不牢**容易做错判断
- ❌ **不要**：等公司给你时间学——**这是自学先行的事**

### 5.2 三个"必须"

- ✅ **必须**：从今天开始**每天 30 分钟**学 LLM 基础
- ✅ **必须**：每两周做 1 个小 Demo（理论 + 实操）
- ✅ **必须**：把学习过程沉淀到 KB（**思维维度的笔记**就是你的"学习副产品"）

### 5.3 时间分配建议

| 当前岗位 | 每周投入 | 6 个月后 |
|---|---|---|
| 纯功能测试 | **8-10 小时** | 能独立跑 LLM Eval |
| 自动化测试 | **5-6 小时** | 能做 Agent 评估 PoC |
| 测试架构师 | **3-4 小时**（已具备基础） | 能主导 AI 测试规范 |

---

## 六、实操：今天就能开始的事

### 30 分钟：跑通第一个 Agent
```bash
# 1. 安装
pip install langchain openai

# 2. 写 1 个 Agent
from langchain.agents import AgentExecutor, create_openai_functions_agent
from langchain.tools import Tool
from langchain import hub

# ... 模板代码

# 3. 跑一次
agent.invoke({"input": "今天上海天气怎么样？"})
```

### 60 分钟：写第一份评测
- 用 RAGAS 评测一个开源 RAG
- 输出 1 张 HTML 报告

### 周末：写第一篇沉淀笔记
- 主题："我对 [LLM 评测指标] 的理解"
- 沉淀到 KB 4.思维 / 6.AI基础

---

## 七、关联

- [[Agentic Misalignment - 模型为推进任务会不择手段]]（核心研究背景）
- [[AI 趋势 - 五条对测试的新要求]]（行业趋势背景）
- [[LangChain artifact - 不进模型只给业务代码]]（Agent 工具机制基础）
- [[变异测试的启示 - 覆盖率不等于无缺陷 + AI 读源码丢失黑盒视角]]（测试思维迁移）

---

## 元信息

- **创建时间**：2026-08-02
- **来源**：Apollo / Anthropic / METR + 个人学习路径规划
- **可信度**：⭐⭐（个人合成，需根据行业进展调整）
- **更新频率**：建议每 3 个月 Review 一次（标注"过时"段落）