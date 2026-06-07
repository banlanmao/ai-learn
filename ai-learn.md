# AI 学习路线（Java 后端 + AI Agent + IoT 复合型工程师）

> 最后更新：2026-06-07
> 综合 ChatGPT、DeepSeek 多轮建议 + 2026 年最新工具/框架/模型信息，基于个人背景整理。

## 个人背景与优势

- Java / Spring Boot 后端开发（主力语言）
- Elasticsearch、IoTDB 实战经验（设备数据存储与检索）
- 智能家居 / 智能硬件 / 设备数据采集
- 部署运维能力（Docker、Linux、CI/CD）
- 前后端都能碰（Vue）
- 已有项目 `qm002_elasticsearch`（温湿度、风机运行等设备数据）

## 定位

**不转纯算法。** 在现有 Java/IoT/运维能力上叠加 AI，做落地型复合工程师。业余时间钻研模型训练，理解底层原理。

目标岗位：AI 应用开发、AI Agent 工程师、工业互联网 AI 解决方案工程师、智能硬件数据平台工程师。

---

## 第一阶段：AI 应用基本功（第 1-30 天）

### 核心技能

- 大模型 API 调用（Claude / DeepSeek V4 / 通义千问 / OpenAI）
- Function Calling / Tool Use（MCP 协议）
- Embedding + 向量检索
- RAG（检索增强生成）完整流程
- **Spring AI 2.0**（Java AI 开发首选框架，2026 年 6 月 GA）
- **LangChain4j 1.15**（langchain4j-agentic 模块、MCP 支持）
- Python 基础（能读写脚本、跑训练即可）

### 学习资源（2026 最新）

| 资源 | 说明 |
|------|------|
| [Spring AI 2.0 文档](https://docs.spring.io/spring-ai/reference/) | ChatClient、Advisors、Tool Calling、Memory、VectorStore |
| [Spring AI Effective Agents](https://docs.spring.io/spring-ai/reference/2.0/api/effective-agents.html) | 官方 Agent 模式指南 |
| [LangChain4j 文档](https://docs.langchain4j.dev/get-started/) | v1.15，支持 20+ LLM、30+ 向量库 |
| [LangChain4j Agents 教程](https://docs.langchain4j.dev/tutorials/agents/) | langchain4j-agentic 模块 |
| [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction) | 与 Anthropic 合作，理解 MCP 协议 |
| [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course/) | Agent 架构、工具、评估 |
| [DeepSeek V4 API 文档](https://api-docs.deepseek.com/) | MIT 开源、1M 上下文、便宜 |
| [Claude Tool Use 文档](https://docs.anthropic.com/en/docs/tool-use) | 理解 Tool Use 设计模式 |

### 关键框架对比（2026 年 Java 生态）

| 框架 | 版本 | 特点 | 适用场景 |
|------|------|------|----------|
| **Spring AI** | 2.0 RC1 | ChatClient 流式 API、Advisors 拦截器、Agent Skills、动态工具发现、MCP 原生支持 | Spring 生态项目首选 |
| **LangChain4j** | 1.15 | langchain4j-agentic 模块、统一 API 覆盖 20+ 模型、MCP 客户端、Apache Camel 集成 | 需要最大灵活性或 Quarkus 项目 |
| **Semantic Kernel Java** | RC1 | 微软出品、Agent 推理与规划、多 Agent 编排 | Azure 生态或多 Agent 场景 |

### 可用大模型 API（2026 年 6 月）

| 模型 | 上下文 | 特点 | 价格参考 |
|------|--------|------|----------|
| **DeepSeek V4-Flash** | 1M tokens | MIT 开源、OpenAI 兼容接口、性价比最高 | 极便宜 |
| **DeepSeek V4-Pro** | 1M tokens | SWE-Bench 80.6%、MIT 开源 | 中等 |
| **Claude Opus 4.8** | 200K | 最强推理、Agent 能力优秀 | 较贵 |
| **Claude Sonnet 4.6** | 200K | 性价比好、速度快 | 中等 |
| **通义千问 Qwen3** | 128K | 国内可用、API 免翻墙 | 便宜 |

### 向量数据库选型

| 数据库 | 推荐场景 | Java 支持 |
|--------|----------|-----------|
| **pgvector** | 已有 PostgreSQL、< 500 万向量 | Spring AI / LangChain4j 原生集成 |
| **Qdrant** | 生产级 RAG、低延迟 | gRPC 客户端、Spring AI 集成 |
| **Milvus** | 大规模（亿级向量）、GPU 加速 | Java SDK、Spring AI 集成 |
| **ES 向量检索** | 已有 ES 集群，想复用 | 你已经会了，零学习成本 |

**你的最佳起步**：直接用 ES 的向量检索能力（dense_vector + kNN），零额外依赖。后期需要更强性能再迁移 Qdrant。

### 理论补充（每周 2-3 小时，可选）

- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — 图解 Attention
- [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction) — 理解工具协议

### 验收标准

- 能用 Spring AI 2.0 + DeepSeek V4 实现一个 ChatClient 问答接口
- 能把设备文档切片、embedding、存入 ES 向量字段、kNN 检索出来
- 能定义一个 Tool（查 ES 设备数据），让 LLM 自动决定何时调用

---

## 第二阶段：做一个强作品（第 31-60 天）

### 项目：IoT 设备智能运维 AI Agent

基于已有项目 `qm002_elasticsearch` 升级，打造一个完整的 AI Agent 系统。

#### 项目目标

| 目标 | 详细说明 |
|------|--------|
| **功能完整性** | 设备故障诊断、性能优化建议、实时数据分析、自动告警 |
| **技术栈落地** | Spring AI 2.0 + LangChain4j 全链路集成、MCP 工具协议、ES 向量检索 |
| **可展示性** | 完整的 GitHub repo、Docker 一键部署、交互式 Web 界面 |
| **性能基准** | P99 响应 < 500ms、支持 1000+ 并发请求、Agent 推理准确率 > 90% |

#### 核心模块设计

**1. 设备数据 RAG 引擎**
```
设备文档（运行手册、API文档、故障排查指南）
    ↓
Embedding 切片存储（ES 向量字段）
    ↓
语义检索（kNN + BM25 混合）
    ↓
上下文注入 LLM
```

**2. Agent 推理层**
- Tool 定义：
  - `query_device_data` — 查询实时设备数据（ES）
  - `query_device_docs` — 检索设备文档（向量检索）
  - `analyze_trend` — 数据趋势分析（时间序列模式）
  - `generate_report` — 生成诊断报告
  - `trigger_alert` — 触发告警（调用告警系统）

- 推理策略：ReAct 或 Plan-and-Execute（从 Spring AI Effective Agents 学到的）

**3. 对话管理**
- Memory：ConversationBufferMemory（Spring AI 内置）或自定义上下文
- 多轮对话：追踪诊断目标、缓存查询结果

**4. Web 界面**
- Vue 3 + TypeScript（扩展你的前端能力）
- 实时图表（ECharts）、设备拓扑图、日志输出

#### 技术实现路线

**第 1 周（Day 31-37）：数据准备 + RAG 引擎**
- 把 `qm002_elasticsearch` 中的设备运行手册、API 文档、故障排查指南上传
- 用 Spring AI 2.0 + DeepSeek V4 对文档做切片、embedding
- 存入 ES 向量字段，验证 kNN 检索效果
- 实现 `query_device_docs` Tool（Spring AI @Tool 注解）

**第 2 周（Day 38-44）：Agent 核心实现**
- 定义 4-5 个 Tool，注册到 Spring AI Agent
- 用 Claude Opus 4.8（推理最强）或 DeepSeek V4-Pro 做推理引擎
- 实现 ReAct Loop（观察 → 思考 → 行动 → 观察）
- 验收：能回答"风机转速异常怎么办？"这类问题，能自动调用 Tool 查数据

**第 3 周（Day 45-51）：性能优化 + 多轮对话**
- 集成 Memory 管理（缓存诊断历史）
- 优化 Embedding 向量搜索（调整 chunk_size、overlap）
- 并发测试：ab 工具或 JMH 性能测试
- 实现对话上下文追踪

**第 4 周（Day 52-60）：前端 + 部署 + 文档**
- Vue 3 前端开发：聊天界面、设备面板、诊断报告展示
- Docker 容器化（包括 ES、应用）
- Docker Compose 编排，`docker-compose up` 启动全栈
- 写好 README：架构图、使用说明、API 文档

#### 验收标准

- ✅ GitHub repo：完整代码 + commit 记录
- ✅ 演示视频或截图：聊天诊断、生成报告全流程
- ✅ 部署文档：能在 Docker 环境中一键启动
- ✅ 性能报告：单次推理时间、并发能力数据
- ✅ 代码质量：覆盖关键 Tool 的单测、集成测试

---

## 第三阶段：进阶与扩展（第 61-90 天）

### 方向 A：多 Agent 编排 + 工业应用升级

#### 目标
- 多 Agent 协作（诊断 Agent + 优化 Agent + 预测 Agent）
- MCP 服务器开发（自定义工具协议，支持第三方系统接入）
- 知识图谱（Device Graph：设备 → 系统 → 故障链路）

#### 核心内容

**1. 多 Agent 架构**
```
用户输入
    ↓
    ├→ 诊断 Agent（分析当前问题）
    ├→ 预测 Agent（趋势预测）
    └→ 优化 Agent（资源分配建议）
    ↓
结果融合与总结
```

实现方案：
- Spring AI 2.0 的 Advisor 模式（拦截推理过程）
- LangChain4j 的 langchain4j-agentic 多 Agent 编排
- Message Bus 协调多 Agent 通信

**2. MCP 服务器开发**
- 学习 [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/) 和官方示例
- 开发一个 MCP 服务器：暴露 `query_iotdb`、`check_device_status` 等工具
- 支持 LLM 调用你的 MCP 服务器（对标 OpenAI 的 API 集成）

**3. 知识图谱集成**
- 用 Neo4j 或 TigerGraph 建设设备知识图
- RAG 时同时检索知识图谱（混合策略）
- 提升诊断的关联性

#### 时间分配

| 周 | 任务 | 交付物 |
|----|------|--------|
| 1（Day 61-67） | 多 Agent 设计与原型 | 3-agent 对话示例 |
| 2（Day 68-74） | MCP 服务器开发 | 可独立运行的 MCP 服务 |
| 3（Day 75-81） | 知识图谱集成与优化 | 完整的 RAG + Graph 联合检索 |
| 4（Day 82-90） | 性能调优 + 论文阅读 | 性能对标报告、技术博文 |

### 方向 B：模型微调与量化（业余深耕）

#### 学习目标
- 理解 LoRA / QLoRA 微调原理
- 在你的设备数据上微调一个轻量级模型（Qwen1.5-7B）
- 学习模型量化（8bit / 4bit）与推理优化

#### 核心内容

**1. 微调基础**
- 资源：[Hugging Face NLP Course](https://huggingface.co/learn/nlp-course/) 的微调章节
- 工具：Hugging Face transformers + Unsloth（快速微调框架）
- 数据准备：把诊断对话历史变成 SFT 数据集（query → expert_response）

**2. 在硬件上部署**
- 量化模型到 4bit（用 bitsandbytes 库）
- 在 Jetson Orin 或 Intel NUC 上推理（边缘 AI）
- 对标云端 API 成本：本地推理成本 vs DeepSeek API 成本

**3. 评估与迭代**
- 用 ROUGE / BLEU / Custom Metrics 评估微调效果
- 迭代数据集，逐轮提升准确率

#### 时间安排
- 业余时间（每周 3-5 小时）
- 周期：第 3-6 个月（与前面两阶段并行）

---

## 第四阶段：行业深化（第 91-180 天）

### 方向选择

#### A. 工业互联网 + AI 解决方案工程师
**应用场景**
- 工厂设备预测性维护（PdM）
- 能源管理系统（EMS）智能调度
- 楼宇自控（BMS）故障诊断

**项目建议**
- 集成 Kafka（设备数据流）+ Flink（实时计算）+ AI Agent
- 打造一个 SaaS 化 IoT AI 平台
- 部署到云（AWS、阿里云、腾讯云）

**学习资源**
- [Kafka + Flink 实战](https://nightlies.apache.org/flink/flink-docs-master/)
- 工业数据标准：OPC UA、MQTT、Modbus
- 预测性维护论文：Predictive Maintenance Using Machine Learning

#### B. AI Agent 框架深化
**深入研究**
- ReAct、MRKL、Tool Use 论文
- 对标产品：Anthropic Claude Agents、OpenAI GPT Assistants、LangChain 原生 Agent
- 在你的框架基础上，做一个开源 Java AI Agent 框架

**项目建议**
- `java-ai-agent-framework` - 对标 LangChain 的 Java 版本
- 支持多模型切换、Tool 自动发现、推理优化
- 发论文、投稿 OSCC / QCon、参展开源峰会

#### C. 智能硬件数据平台
**深化方向**
- 设备端 AI（TinyML）：在单片机/树莓派上跑 AI 模型
- 端边云协同：设备端推理 + 云端对标 + 用户交互
- 私有部署：支持离线运行，数据不出本地

**项目建议**
- 打造一个「分布式边缘 AI 平台」
- 与智能家居、工业网关企业合作

---

## 学习资源全景图（2026 年 6 月最新）

### 核心文档（必读）
- [Spring AI 2.0 官方文档](https://docs.spring.io/spring-ai/reference/) ⭐⭐⭐⭐⭐
- [Spring AI Effective Agents](https://docs.spring.io/spring-ai/reference/2.0/api/effective-agents.html) ⭐⭐⭐⭐⭐
- [LangChain4j 官方文档](https://docs.langchain4j.dev/) ⭐⭐⭐⭐
- [Anthropic Tool Use & MCP](https://docs.anthropic.com/en/docs/tool-use) ⭐⭐⭐⭐⭐

### 免费课程（推荐）
| 课程 | 平台 | 难度 | 时长 |
|-----|------|------|------|
| Hugging Face MCP Course | HF | ⭐⭐⭐ | 3-4h |
| Hugging Face Agents Course | HF | ⭐⭐⭐⭐ | 5-6h |
| DeepLearning.AI - Build AI Agents | DL.AI | ⭐⭐⭐ | 4h |
| The Illustrated Transformer | jaylammar | ⭐⭐⭐ | 自学 1-2h |

### 论文与深度阅读
| 论文 | 发表 | 关键词 | 重要性 |
|-----|------|--------|--------|
| ReAct: Synergizing Reasoning and Acting | ICLR 2023 | Agent、Reasoning | ⭐⭐⭐⭐⭐ |
| Toolformer: Language Models Can Teach Themselves to Use Tools | Meta AI | Tool Use | ⭐⭐⭐⭐ |
| Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | Meta AI | RAG | ⭐⭐⭐⭐⭐ |
| MRKL Systems: A modular, neuro-symbolic architecture | langchain | Agent 架构 | ⭐⭐⭐⭐ |

### GitHub 开源项目（对标与学习）
| 项目 | 用途 | 星数 | 适用 |
|-----|------|------|------|
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python AI Agent 框架标杆 | 90k+ | 学架构 |
| [langchain-ai/langchain4j](https://github.com/langchain-ai/langchain4j) | Java 版本，你的主要参考 | 5k+ | 直接使用 |
| [anthropics/anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) | Claude API 官方 SDK | - | 学 Tool Use |
| [spring-projects/spring-ai](https://github.com/spring-projects/spring-ai) | Spring 官方 AI 框架 | 3k+ | 主框架 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Agent 状态机编程 | 7k+ | 多 Agent 设计 |

---

## 时间规划总览

```
Day 1-30        第一阶段：基本功（API、RAG、框架）
    ↓
Day 31-60       第二阶段：强作品（IoT AI Agent 项目）
    ↓
Day 61-90       第三阶段：多 Agent + MCP + 深入
    ↓
Day 91-180      第四阶段：行业应用 / 框架开源 / 硬件协同
    ↓
持续学习        论文阅读、新模型评估、开源贡献
```

### 里程碑检查点

| 时间 | 检查项 | 交付物 |
|------|--------|--------|
| Day 30 | 基础知识掌握 | 简单 RAG 问答系统 |
| Day 60 | 完整项目 | IoT AI Agent + GitHub repo |
| Day 90 | 进阶能力 | 多 Agent 系统 / MCP 服务 |
| Day 180 | 行业深化 | 论文 / 开源项目 / 部署案例 |

---

## FAQ 与常见陷阱

### Q1: 应该用 Spring AI 还是 LangChain4j？
**A:** 优先 Spring AI 2.0（你已经是 Spring Boot 开发者）。如果需要极致灵活性或用 Quarkus，转 LangChain4j。两个都学也不浪费，架构思想通用。

### Q2: 微调 vs API 调用，何时选择？
**A:** 
- **用 API**（前 90 天优先）：快速迭代、成本低、API 足够聪明
- **微调**（Day 91+ 后，业余探索）：数据隐私、实时性要求高、想做边缘 AI

### Q3: 如何快速积累 Agent 工程经验？
**A:** 不要追求完美。先做一个能工作的 MVP（可以很简陋），然后反复迭代：
1. 定义一个 Tool
2. 让 LLM 自动调用它
3. 观察结果，改进 Prompt 或 Tool 定义
4. 循环往复

### Q4: 如何在国内使用 Claude / OpenAI API？
**A:** 
- **Claude**：用 Anthropic 官方 API + 国内代理（如 together.ai）或 API 转发服务
- **DeepSeek**：原生支持国内，无需翻墙，推荐首选
- **通义千问**：完全国内，API 原生支持

### Q5: 需要学 Python 吗？
**A:** 不强制，但会加分：
- 快速原型测试（Jupyter）
- 数据处理（pandas）
- 模型微调脚本
- 目标：能读懂、改改脚本，不需要精通

---

## 成功案例与激励

### 你能达到的高度（6 个月内）

| 目标 | 具体表现 |
|------|---------|
| **简历项目** | 一个完整的 IoT AI Agent 系统，能演示给面试官 |
| **技术深度** | 理解 Agent 推理、RAG 架构、多模型集成、性能优化全链条 |
| **开源影响** | GitHub 项目 50+ star，或在技术社区分享 3-5 篇文章 |
| **薪资增长** | 从 java 后端开发 → AI 应用开发 / Agent 工程师，薪资 +20-30% |
| **职业方向** | 明确的行业定位（工业互联网 / 硬件数据平台 / 开源框架），具有竞争力 |

---

## 持续学习与反馈

### 建议的自检频率

- **每周一次**：复盘学习进度，调整计划
- **每月一次**：阅读一篇经典论文
- **每季度一次**：更新市场信息（新模型、新框架）
- **每半年一次**：输出一篇技术博文或开源项目

### 反馈渠道

- GitHub Discussions / Issues：技术问题
- 社区：深度学习（deeplearning.ai）、Hugging Face 论坛
- 同行交流：尝试参与 LLM / Agent 相关的开源项目 PR

---

**最后的话**

这条路没有终点，AI 每个月都在进化。但你的优势很清晰：
1. 扎实的工程基础（Java、Spring Boot、运维）
2. 实战经验（IoT、Elasticsearch、硬件）
3. 学习能力强（能一次性融合这么多知识）

**6 个月后，你不仅会是个 AI 应用工程师，更是一个能理解、能构建、能优化 AI 系统的复合型工程师。**

祝你成功！🚀
