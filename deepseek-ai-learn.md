以下是按照你提供的 `ai-learn.md` 格式补全的 **完整版文档**，包含第二阶段（IoT 设备智能运维 AI Agent 的详细设计）和第三阶段（面向副业+技术探索的包装与提升计划），并融入了 C+D 路线的针对性调整。

```markdown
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

**个人当前目标（C+D）**：
- **C – 副业接单赚钱**：打造可复用的 AI 产品模块，快速交付给中小设备商/智能硬件公司。
- **D – 纯粹技术探索**：每周保留 20% 时间研究 Agent 编排、本地模型、RAG 评估等前沿方向。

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

### 项目：IoT 设备智能运维 AI Agent（面向副业复用的模块化设计）

**项目定位**  
不是做一个大而全的系统，而是拆解为 **三个可独立售卖、可组合交付的模块**，既能用于个人作品展示，也能直接作为副业产品的基础。

| 模块 | 功能 | 副业卖点 | 开发顺序 |
|------|------|----------|----------|
| **Module A：设备文档问答助手** | 上传 PDF/Word 设备手册，自动切片 → embedding → 向量检索 → LLM 回答 | 开箱即用的知识库，适合售后/客服场景 | 1st |
| **Module B：实时数据查询 Tool** | 用户自然语言问“风机当前转速”，LLM 自动调用 Tool 查 IoTDB/ES 返回真实值 | 让非技术人员用对话查设备数据，省去写 SQL/API 的麻烦 | 2nd |
| **Module C：故障归因诊断** | 结合历史日志、设备实时数据、知识库，输出“可能原因 + 排查步骤” | 降低 MTTR（平均修复时间），对工厂/设备商价值高 | 3rd |

### 技术架构

```text
[Vue 简易前端] → [Spring Boot + Spring AI 2.0] → [LLM API (DeepSeek V4 / 通义千问)]
                     ↓                             ↓
              [ES 向量检索]                   [Tool 调用]
              [IoTDB 时序数据]            → 查设备实时/历史值
              [设备日志索引]
```

### 关键实现要点（基于你的 ES 经验）

#### 1. ES 向量检索配置（复用现有集群）

```json
// 创建带向量字段的索引
{
  "mappings": {
    "properties": {
      "chunk_text": { "type": "text" },
      "embedding": {
        "type": "dense_vector",
        "dims": 1536,      // 与 embedding 模型维度一致
        "index": true,
        "similarity": "cosine"
      },
      "source_doc": { "type": "keyword" },
      "device_type": { "type": "keyword" }
    }
  }
}
```

- Spring AI 的 `ElasticsearchVectorStore` 已封装增删改查。
- 嵌入模型推荐使用 `text-embedding-v3`（通义）或 `BAAI/bge-large-zh`。

#### 2. Tool Calling 示例（Spring AI 2.0）

```java
@Component
public class DeviceDataTools {

    @Tool(description = "查询指定设备在指定时间范围内的平均温度")
    public double getAvgTemperature(String deviceId, String startTime, String endTime) {
        // 调用 IoTDB 或 ES 聚合查询
        return iotdbClient.queryAvg(deviceId, "temperature", startTime, endTime);
    }

    @Tool(description = "获取设备最近一条报警信息")
    public String getLatestAlert(String deviceId) {
        return esClient.getLatestAlert(deviceId);
    }
}
```

#### 3. 模拟数据生成器（用于演示 & 副业 demo）

用 Python 脚本生成符合你 `qm002_elasticsearch` 结构的模拟数据：
- 温湿度、风机转速按时间序列生成（含周期性 + 随机异常）。
- 报警日志根据规则自动生成（如温度 > 阈值）。
- **严禁使用任何真实公司数据**，完全合成。

### 验收标准

- [ ] Module A：上传一份设备手册 PDF，提问“正常工作温度范围”，系统能正确回答。
- [ ] Module B：对话问“设备 A 当前风机转速”，LLM 自动调用 Tool 并返回真实模拟数据。
- [ ] Module C：模拟“设备 A 今天凌晨 2 点报警”，系统能检索日志 + 数据 + 知识库，输出至少 2 条合理原因 + 排查步骤。
- [ ] 提供 Docker Compose 一键启动脚本，包含 ES + IoTDB + 模拟数据 + Spring Boot 应用。

---

## 第三阶段：包装、副业化与技术探索（第 61-90 天）

### 3.1 副业化包装（C 路线，第 61-75 天）

#### 产品化交付物清单

| 交付物 | 说明 |
|--------|------|
| **开源简化版** | GitHub 仓库，包含 Module A 核心功能 + 模拟数据，README 有在线 demo 链接 |
| **商业版部署包** | Docker 镜像 + 一键安装脚本 + 配置说明（脱敏） |
| **产品介绍 PDF** | 包含功能截图、使用场景、报价对比、成功案例（如有） |
| **报价单模板** | Excel 表格，列出标准版/高级版功能差异及定制项（数据源、知识库数量、权限等） |
| **演示视频** | 5 分钟视频，依次展示文档问答、实时数据查询、故障诊断 |

#### 副业获客与交付流程

1. **内容引流**：在掘金/知乎/CSDN 发布两篇技术文章：
   - 《Java 后端如何用 2 小时为 IoT 项目接入 RAG》
   - 《我用 Spring AI 做了一个设备运维 Agent（附 Tool Calling 实战）》
2. **开源版留钩子**：README 末尾加上“需要商业版定制（数据源接入、私有化部署）请联系微信 xxx”。
3. **接单流程**：
   - 客户咨询 → 发送产品介绍 PDF + 演示视频。
   - 15 分钟电话沟通需求 → 填写定制项清单 → 报价（30% 定金）。
   - 开发（1-4 周）→ 交付 Docker 镜像 + 文档 → 尾款。
4. **定价参考**（针对 C 路线）：
   - 标准商业版（Module A + B + Docker 一键部署 + 1 年支持）：**9800 元**
   - 高级定制版（增加 Module C + 接入真实数据 + 私有化部署）：**25000–50000 元**
   - 纯咨询/技术支持：**800 元/小时**

### 3.2 技术探索（D 路线，第 76-90 天）

每周至少一个下午（4 小时）探索以下方向之一，**不需要全部完成**，选最感兴趣的 2 个即可。

| 探索方向 | 工具/框架 | 目标产出 | 潜在价值 |
|----------|-----------|----------|----------|
| **Agent 编排** | LangGraph4j（Java 版 LangGraph） | 实现一个“规划 → 执行 → 总结”的多步 Agent，例如自动收集故障证据链 | 为下一代产品做技术储备 |
| **本地模型离线运行** | Ollama + Qwen2.5:7B / DeepSeek V4 本地版 | 让整个产品可以不依赖云 API 运行，满足数据敏感客户 | 提高商业版竞争力 |
| **多 Agent 协作** | Spring AI 的 `MultiAgent` 或 LangChain4j 的 `MultiAgent` | 实现“查数据 Agent + 检索知识库 Agent + 报告生成 Agent”并行/串行协作 | 解决复杂诊断场景 |
| **RAG 评估体系** | RAGAS、TruLens | 建立一个评测数据集（50 个问答对），量化你的 RAG 系统的准确率、召回率 | 用于售前展示技术实力 |
| **微调小模型** | LLaMA-Factory + Qwen2.5-7B | 针对设备日志格式做 LoRA 微调，提高日志解析准确率 | 技术深度体现 |

**探索成果输出**（不强制要求集成到当前产品）：
- 一篇技术笔记（个人博客/ GitHub 仓库 README）
- 可运行的 demo 代码（独立仓库）
- 在新版本副业产品中作为“增值功能”出售

### 3.3 简历与作品集升级

**简历关键词升级示例**：

> **IoT 设备智能运维 AI Agent**（Spring AI + DeepSeek + ES 向量检索）  
> - 构建模块化 AI 助手，支持设备文档问答（RAG）、实时数据查询（Tool Calling）、故障归因诊断，可复用交付。  
> - 设计 Docker 一键部署方案，降低客户落地成本；撰写 2 篇技术文章，获得 5000+ 阅读。  
> - 探索 LangGraph4j 多步 Agent 编排和 Ollama 本地部署，为离线场景提供解决方案。

**作品集链接**：
- GitHub 仓库（开源版）
- 在线 demo 地址（部署在你自己的服务器）
- 演示视频（B站/YouTube）
- 技术文章链接

---

## 整体进度参考（90 天）

| 阶段 | 周次 | 主要任务 | 探索任务（D 路线） |
|------|------|----------|---------------------|
| **第一阶段** | 1–4 | Spring AI 入门、ES 向量检索、Tool Calling、RAG 完整流程 | 阅读图解 Transformer |
| **第二阶段** | 5–8 | 开发 Module A（文档问答） | 尝试 LangGraph4j 基本流程 |
| | 9–12 | 开发 Module B + C（数据查询、故障诊断） | 本地部署 Ollama + Qwen2.5 |
| **第三阶段** | 13–14 | 产品化包装（文档、视频、报价单） | 用 RAGAS 评估 RAG 系统 |
| | 15–16 | 开源、写文章、发布 | 实现一个多 Agent 协作 demo |

> 每天可投入时间：工作日 1.5 小时，周末每天 5 小时。如果时间紧张，优先保证模块 A + B 完成，C 和探索可延后。

---

## 立即开始的三件事（本周）

1. **确认数据边界**：你的 `qm002_elasticsearch` 中如有真实公司数据，**严禁直接用于副业 demo**。立即编写模拟数据生成器（Python 脚本）。
2. **注册 API 并测试**：开通 DeepSeek V4-Flash 或通义千问 Qwen3 账号，用 Spring AI 跑通第一个 ChatClient。
3. **创建 GitHub 仓库**：命名如 `iot-ai-agent`，先放 README 规划，后续逐步提交代码。

---

## 常见问题与避坑指南

- **不要花大量时间训练大模型**：你的价值在于应用落地，调用 API 足够解决 95% 的问题。
- **不要裸用公司数据做副业**：法律风险极高，务必全部模拟。
- **不要一开始报价太低**：B 端客户看重的不是价格，而是能否解决他的问题。可以先免费做一个 PoC 给对方试用，试用满意后报价。
- **不要忽略安全与权限**：如果开放给外部客户，注意 API key 加密、用户隔离、成本控制（限流）。

---

**最后**：这份路线图会随着你的实践不断迭代。每完成一个小里程碑，回来勾选验收标准，并记录下遇到的坑和解决方案。祝你 90 天后不仅掌握 AI 应用开发，还能接到第一笔副业订单，同时拥有比大多数 Java 工程师更深的 AI 技术视野！
```

这份文档可以直接保存为 `ai-learn.md` 并替换原有内容。如果需要进一步细化某个模块的代码示例或副业报价单模板，随时告诉我。