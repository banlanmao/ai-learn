# AI 学习路线与自查手册

> 更新时间：2026-06-07  
> 适用背景：Java / Spring Boot 后端，具备 Elasticsearch、IoTDB、智能家居 / IoT 设备数据、Docker 运维和 CI/CD 经验。  
> 核心定位：不转纯算法，在现有 Java + IoT + 运维能力上叠加 AI，成为 AI 应用开发 / AI Agent / 工业互联网 AI 解决方案方向的复合型工程师。业余时间研究模型训练，用来理解底层原理和模型边界。

---

## 0. 使用方式

这份文档不是收藏夹，而是学习执行手册。

建议你每周做三件事：

1. 按当前阶段完成本周任务。
2. 用“自查清单”打勾，不会的补文档或补课。
3. 把学到的东西落到 `qm002_elasticsearch` 或新的 IoT AI Agent 项目里。

学习优先级：

```text
项目交付 > 官方文档 > 精选课程 > 论文 / 理论 > 泛泛刷课
```

时间分配建议：

| 阶段 | 看课 | 写代码 | 文档 / 复盘 |
|------|------|--------|-------------|
| Day 1-30 | 50% | 40% | 10% |
| Day 31-60 | 25% | 65% | 10% |
| Day 61-90 | 30% | 50% | 20% |
| Day 91-180 | 20% | 60% | 20% |

---

## 1. 个人优势与目标

### 你的已有优势

- Java / Spring Boot 是主力技术栈，适合做企业级 AI 应用集成。
- 熟悉 Elasticsearch，天然适合做 RAG、混合检索、日志诊断、设备数据检索。
- 熟悉 IoTDB / 智能家居 / 设备数据，项目场景比普通知识库更有辨识度。
- 有 Docker、Linux、CI/CD 经验，能把 AI 应用做成可部署系统。
- 有 `qm002_elasticsearch` 项目，可以直接升级成 IoT AI Agent 作品。

### 目标岗位

- AI 应用开发工程师
- AI Agent 工程师
- Java AI 工程师
- 工业互联网 AI 解决方案工程师
- 智能硬件数据平台工程师

### 不做什么

- 前 90 天不转纯算法岗。
- 前 90 天不从零训练大模型。
- 不完整刷多套 Java 零基础就业班。
- 不为追新框架频繁重构项目。

---

## 2. 180 天总路线

| 时间 | 主线目标 | 交付物 |
|------|----------|--------|
| Day 1-30 | AI 应用基本功 | Spring AI + DeepSeek / Qwen + ES 的最小 RAG 问答系统 |
| Day 31-60 | 强作品落地 | IoT 设备智能运维 AI Agent |
| Day 61-90 | Agent 进阶 | 多 Tool / MCP Server / 多 Agent / 评测体系 |
| Day 91-180 | 行业深化 | 工业互联网 AI 方案、开源框架、私有化部署或模型微调 |

核心路线图：

```text
LLM API
  -> Embedding
  -> RAG
  -> Tool Calling
  -> IoT Agent
  -> MCP Server
  -> 多 Agent / 评测 / 可观测
  -> 工业互联网 AI 方案
```

---

## 3. 技术栈选型

### 主技术栈

| 模块 | 首选 | 说明 |
|------|------|------|
| 后端 | Java + Spring Boot | 复用你的主力能力 |
| AI 框架 | Spring AI | Spring 项目优先，重点学 ChatClient、Tool Calling、Advisors、VectorStore、MCP |
| Agent 辅助框架 | LangChain4j | 重点学 AI Services、Tools、RAG、agentic、MCP |
| 模型 API | DeepSeek / Qwen 优先，OpenAI / Claude 对比 | 国内可用和成本优先，具体模型名以官方 API 当前列表为准 |
| 向量检索 | Elasticsearch 起步 | 你已有 ES 经验，先用 `dense_vector` + kNN + BM25 混合检索 |
| 前端 | Vue 3 + TypeScript | 用于演示设备面板、诊断聊天、报告输出 |
| 部署 | Docker Compose | 先做到一键启动，再考虑 K8s |
| 数据处理 | Python 辅助 | 只要求能写数据清洗、评测、微调脚本 |

### 向量数据库策略

| 选择 | 使用时机 |
|------|----------|
| Elasticsearch | 当前首选，适合你已有设备数据和日志检索场景 |
| pgvector | 如果后续系统强依赖 PostgreSQL |
| Qdrant | 如果需要更专注的生产级向量库和低延迟检索 |
| Milvus | 如果进入亿级向量、大规模集群场景 |

你的当前策略：先用 Elasticsearch 做出作品，不要一开始迁移到新向量库。

### 2026 年需要跟进的官方资料

- [Spring AI Reference](https://docs.spring.io/spring-ai/reference/)
- [Spring AI Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
- [Spring AI Advisors API](https://docs.spring.io/spring-ai/reference/api/advisors.html)
- [LangChain4j Docs](https://docs.langchain4j.dev/)
- [LangChain4j Agents](https://docs.langchain4j.dev/tutorials/agents/)
- [Model Context Protocol Docs](https://modelcontextprotocol.io/docs/learn/server-concepts)
- [Elasticsearch kNN Search](https://www.elastic.co/guide/en/elasticsearch/reference/master/knn-search.html/)
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/)
- [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction)

---

## 4. 课程优先级

### 总原则

你不缺 Java 基础，缺的是 AI 应用闭环和 Agent 工程经验。所以课程不要完整全刷，按模块抽取。

优先级判断：

```text
能直接支撑 IoT AI Agent 的内容：必学
重复 Java / 前端 / 就业班基础内容：跳过
只讲概念不落地：倍速看或暂缓
能补 MCP、评测、可观测、部署：优先补
```

### Day 1-30：基础闭环

目标：做出最小 RAG 问答系统。

必学：

| 课程 / 资料 | 学法 |
|-------------|------|
| 856. 黑马Java+AI V17 | 主课，只看 AI 应用、Spring AI、RAG、项目部分 |
| 852. 2025AI大模型爆火agent | 只看 Agent、RAG、Tool Calling、提示词工程 |
| Spring AI 官方文档 | 跟着写 ChatClient、Tool Calling、VectorStore |
| LangChain4j 官方文档 | 看 Get Started、AI Services、Tools |

辅助：

| 课程 / 资料 | 学法 |
|-------------|------|
| 黑马 DeepSeek+Cursor+Devbox | 1-2 天快速过，用来提升开发效率 |
| Python 基础 | 每周 2-3 小时，能写脚本即可 |
| 0568. AI版Java全栈开发V15 | 只查漏，不完整刷 |

Day 30 验收：

- 能用 Spring AI 调用 DeepSeek / Qwen。
- 能把设备文档切片、生成 embedding、写入 ES。
- 能用 ES 做 kNN + BM25 混合检索。
- 能完成一个 `/chat` 接口，让用户基于文档问答。
- 能定义至少 1 个 Tool，让模型查询 ES 中的设备数据。

### Day 31-60：项目交付

目标：完成 IoT 设备智能运维 AI Agent。

必学：

| 课程 / 资料 | 学法 |
|-------------|------|
| AI Agent全栈开发工程师 | 主课，重点看多 Tool、Agent 架构、前后端联调、部署 |
| Spring AI / LangChain4j 文档 | 遇到 API 细节直接查官方 |

辅助：

| 课程 / 资料 | 学法 |
|-------------|------|
| 720. Java+AI新版V16 | 只看与你项目相关的新内容 |
| 850. 路飞AI大模型就业班 | 选看 RAG、向量库、Python 工具链、评估 |

Day 60 验收：

- 有可运行的 IoT AI Agent 后端。
- 至少有 4 个 Tool：查设备数据、查设备文档、趋势分析、生成诊断报告。
- 有一个简单 Web 页面：聊天、设备状态、诊断报告。
- 有 Docker Compose 一键启动。
- 有 README、架构图、演示截图或视频。

### Day 61-90：Agent 进阶

目标：把项目从“能用”升级到“像工程作品”。

必学：

| 课程 / 资料 | 学法 |
|-------------|------|
| 全"薪"AI大模型全栈工程师【2.0】 | 看 2026 新内容：Agent、多模态、部署、评测 |
| 877. 极客时间AI2 | 补系统性认知和工程判断 |
| MCP 官方规范 | 必须实操一个 MCP Server |
| Hugging Face MCP Course | 理解 Tools、Resources、Prompts、Sampling、Elicitation |

辅助：

| 课程 / 资料 | 学法 |
|-------------|------|
| 843. AI运维云计算 AI全程赋能 | 只看 AIOps、日志诊断、云上部署、监控 |

Day 90 验收：

- 写出一个 MCP Server，暴露 `query_iotdb`、`query_elasticsearch`、`check_device_status` 等工具。
- Agent 支持多 Tool 调用链路日志。
- 建立 30-50 条设备故障测试集。
- 统计 RAG 命中率、工具调用成功率、答案准确率、幻觉率。
- 至少写 1 篇技术文章复盘架构和踩坑。

### Day 91-180：行业深化

按方向选择，不要全都做。

方向 A：工业互联网 AI 解决方案

- 学 Kafka / Flink / MQTT / OPC UA / Modbus。
- 做设备预测性维护、能源管理、楼宇自控诊断。
- 把项目包装成 SaaS 原型或私有化交付方案。

方向 B：AI Agent 框架深化

- 研究 ReAct、MRKL、Toolformer、RAG 论文。
- 做一个轻量级 `java-ai-agent-framework`。
- 支持多模型、工具注册、MCP 接入、评测、日志追踪。

方向 C：模型微调和私有化部署

- 学 Hugging Face Transformers、TRL、Unsloth、vLLM、llama.cpp。
- 用 IoT 故障问答数据做 LoRA / QLoRA。
- 对比微调模型、RAG、API 调用的效果和成本。

---

## 5. IoT AI Agent 项目设计

### 项目名称

`iot-ai-ops-agent`

### 一句话介绍

基于 Spring AI、Elasticsearch 和 IoT 设备数据的智能运维 Agent，支持设备故障诊断、文档检索、实时数据查询、趋势分析和诊断报告生成。

### 核心功能

| 功能 | 说明 |
|------|------|
| 文档问答 | 设备手册、接口文档、故障排查指南 RAG |
| 设备数据查询 | 查询 ES / IoTDB 中的实时或历史数据 |
| 故障诊断 | 根据文档、日志、指标综合判断原因 |
| 趋势分析 | 对温湿度、风机转速、告警频率做趋势判断 |
| 诊断报告 | 输出原因、证据、排查步骤、风险等级 |
| 多轮对话 | 追踪同一个设备或同一次故障上下文 |

### Tool 设计

| Tool | 输入 | 输出 |
|------|------|------|
| `query_device_data` | `deviceId`, `metric`, `timeRange` | 设备指标数据 |
| `query_device_docs` | `query`, `deviceType` | 相关文档片段 |
| `query_device_logs` | `deviceId`, `timeRange`, `level` | 日志列表 |
| `analyze_trend` | `metricSeries` | 趋势结论和异常点 |
| `generate_diagnosis_report` | `context`, `evidence` | Markdown 诊断报告 |
| `create_alert` | `deviceId`, `level`, `summary` | 告警记录 |

### RAG 流程

```text
用户问题
  -> 意图识别
  -> 检索设备文档
  -> 查询设备数据 / 日志
  -> 组合上下文
  -> LLM 生成诊断
  -> 输出证据、结论、排查步骤
```

### 文档切片建议

| 文档类型 | chunk 建议 |
|----------|------------|
| 设备手册 | 500-800 中文字，保留章节标题 |
| API 文档 | 按接口切片，保留请求参数和响应示例 |
| 故障手册 | 按故障类型切片，保留现象、原因、处理步骤 |
| 日志样例 | 按错误码 / 告警码聚合 |

### MVP 边界

第一版只要求：

- 3-5 个设备类型。
- 20-50 篇设备文档或模拟文档。
- 3-5 个核心 Tool。
- 10 个典型故障问题。
- 单用户演示稳定。

不要一开始追求高并发、大规模、多租户。先把诊断链路跑通。

---

## 6. 自学自查清单

### Day 1-30 自查

| 能力 | 自查问题 | 状态 |
|------|----------|------|
| API 调用 | 我能否独立调用 DeepSeek / Qwen 并处理异常？ | 未开始 |
| ChatClient | 我能否用 Spring AI 写一个流式问答接口？ | 未开始 |
| Embedding | 我是否理解 embedding 是什么、怎么生成、怎么存储？ | 未开始 |
| ES 向量检索 | 我能否写出 `dense_vector` mapping 和 kNN 查询？ | 未开始 |
| RAG | 我能否解释 chunk、召回、重排、上下文注入？ | 未开始 |
| Tool Calling | 我能否定义一个查询设备数据的 Tool？ | 未开始 |
| Python | 我能否写简单数据清洗脚本？ | 未开始 |

### Day 31-60 自查

| 能力 | 自查问题 | 状态 |
|------|----------|------|
| 多 Tool | Agent 是否能按问题选择不同 Tool？ | 未开始 |
| 诊断链路 | 回答是否包含证据、结论、排查步骤？ | 未开始 |
| 前后端联调 | Web 页面是否能完整展示诊断过程？ | 未开始 |
| 部署 | Docker Compose 是否能一键启动？ | 未开始 |
| 测试 | Tool 是否有单测或集成测试？ | 未开始 |
| README | 面试官是否能按 README 跑起来？ | 未开始 |

### Day 61-90 自查

| 能力 | 自查问题 | 状态 |
|------|----------|------|
| MCP | 我是否能写出一个可运行的 MCP Server？ | 未开始 |
| 多 Agent | 我是否能解释什么时候需要多 Agent，什么时候不需要？ | 未开始 |
| 评测 | 我是否有固定测试集和指标？ | 未开始 |
| 可观测 | 是否记录 token、耗时、Tool 调用、失败原因？ | 未开始 |
| 安全 | Tool 是否限制权限和参数范围？ | 未开始 |
| 成本 | 我是否知道每次诊断大概花多少钱？ | 未开始 |

---

## 7. 每周执行模板

每周开始时写：

```text
本周目标：
- 

本周要看的课：
- 

本周要写的代码：
- 

本周交付物：
- 
```

每周结束时复盘：

```text
完成了什么：
- 

卡在哪里：
- 

下周要调整什么：
- 

本周新增到项目里的功能：
- 
```

---

## 8. 评测体系

### 为什么要做评测

RAG 和 Agent 最容易出现“演示看起来可以，真实场景不稳定”。评测能让你知道问题出在检索、工具调用、上下文、模型还是提示词。

### 最小评测集

准备 30-50 条问题：

| 类型 | 数量 | 示例 |
|------|------|------|
| 文档问答 | 10 | “风机报警码 F03 是什么意思？” |
| 数据查询 | 10 | “设备 A 昨晚温度是否异常？” |
| 故障诊断 | 10 | “风机转速波动大可能是什么原因？” |
| 多轮追问 | 5 | “那应该先检查哪一步？” |
| 边界问题 | 5 | “查询不存在的设备编号” |

### 指标

| 指标 | 说明 |
|------|------|
| 文档召回率 | 是否检索到正确文档片段 |
| Tool 调用成功率 | 是否调用了正确工具且参数正确 |
| 答案准确率 | 结论是否符合人工标准答案 |
| 幻觉率 | 是否编造不存在的数据、设备、文档 |
| 平均响应时间 | 端到端耗时 |
| 平均成本 | 每次请求 token 成本 |

---

## 9. 模型训练与微调副线

这条线是业余深耕，不抢前 90 天主线。

### 目标

不是复现 GPT / Claude 级别模型，而是理解：

- Tokenizer 怎么工作。
- Transformer 为什么能建模上下文。
- SFT / LoRA / DPO 在做什么。
- 量化和推理加速如何影响部署成本。
- 微调和 RAG 分别适合什么场景。

### 推荐路线

| 阶段 | 内容 | 交付物 |
|------|------|--------|
| B1 | 看 Karpathy nanoGPT、3Blue1Brown 神经网络 | 能解释 Transformer 主干 |
| B2 | 跑通 nanoGPT 小数据训练 | 一个小 GPT 训练日志 |
| B3 | 学 Hugging Face Transformers / Datasets | 能加载和推理开源模型 |
| B4 | 用 IoT 问答数据做 LoRA / QLoRA | 一个领域微调模型 |
| B5 | 用 llama.cpp / vLLM 做推理部署 | 本地推理 demo |

### 微调前的判断

优先 RAG：

- 知识经常变化。
- 需要引用文档证据。
- 数据量不大。
- 需要快速上线。

考虑微调：

- 回答风格固定。
- 任务格式稳定。
- 有足够高质量样本。
- 需要降低长期 API 成本或私有化部署。

---

## 10. 避坑清单

| 坑 | 正确做法 |
|----|----------|
| 多套课程从头刷 | 一门主课 + 官方文档 + 项目驱动 |
| 一上来换新向量库 | 先用 ES 做出作品 |
| 只会 Prompt | 必须会 RAG、Tool、权限、评测、部署 |
| Agent 过度复杂 | MVP 先用单 Agent + 多 Tool |
| 没有评测 | 从 Day 31 开始维护测试集 |
| Tool 无权限限制 | 限制设备、租户、时间范围、危险操作 |
| 模型版本写死 | 代码和文档都以官方当前 API 为准 |
| 业余训练模型抢主线 | 训练模型只作为副线，每周固定少量时间 |
| 用真实公司敏感数据 | 用脱敏数据、模拟数据或公开数据 |

---

## 11. 简历与作品包装

### 简历关键词

```text
Java / Spring Boot / Spring AI / LangChain4j / RAG / Tool Calling / MCP
Elasticsearch / kNN / BM25 / Hybrid Search / IoTDB
AI Agent / Multi-Agent / Docker / CI/CD / Observability
IoT / 智能硬件 / 设备故障诊断 / 工业互联网
```

### 项目描述模板

```text
基于 Spring Boot、Spring AI、Elasticsearch 和 IoT 设备数据，设计并实现 IoT 设备智能运维 AI Agent。
系统支持设备文档 RAG、实时数据查询、日志检索、趋势分析和诊断报告生成。
通过 Tool Calling 将 LLM 接入 ES / IoTDB 查询能力，并构建设备故障评测集，对文档召回率、工具调用成功率、答案准确率和响应耗时进行评估。
项目支持 Docker Compose 一键部署，并提供 Web 演示界面。
```

### 建议输出

- GitHub 仓库：代码、README、架构图、启动说明。
- 3 分钟演示视频：从问题输入到诊断报告输出。
- 技术文章 1：《Java 后端如何用 Spring AI 做 RAG 知识库》
- 技术文章 2：《基于 Elasticsearch 和大模型的 IoT 设备故障诊断 Agent》
- 技术文章 3：《MCP Server 在 Java AI Agent 项目中的落地实践》

---

## 12. 当前最小行动清单

如果今天就开始，先做这 7 件事：

1. 建一个新仓库或分支：`iot-ai-ops-agent`。
2. 用 Spring Boot 建一个 `/api/chat` 接口。
3. 接入 DeepSeek / Qwen 任一 API。
4. 准备 5 篇设备文档或模拟故障文档。
5. 做文档切片和 embedding。
6. 把向量写入 Elasticsearch。
7. 实现第一个 Tool：按 `deviceId` 查询设备数据。

完成这 7 件事，你就从“学习 AI”进入“构建 AI 系统”了。
