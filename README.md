# LLM2Agent Learning

从大模型基础到 Agent 工程实践的中文学习知识库。这里有六篇基础教程、五份项目实战资料和三份面试资料。

本仓库收录并整理第三方学习资料。原作者、原文入口和站外阅读资料见 [资料来源与搬运说明](docs/SOURCES.md)。

## 基础教程

| 主题 | 你可以学到什么 |
| --- | --- |
| [01 · Transformer 架构](docs/01-transformer/README.md) | 从神经网络和激活函数起步，理解编码器与解码器、自注意力、QKV、多头注意力和位置编码。 |
| [02 · AI Agent 基础与实战](docs/02-ai-agent/README.md) | 从 Agent Loop、工具调用和记忆学起，进阶到 MCP、多 Agent 协作、评估和生产部署，附 30 天训练路线。 |
| [03 · LangChain 实战](docs/03-langchain/README.md) | 编写提示词模板、定义工具并接入模型，搭建支持记忆和流式输出的智能助手。 |
| [04 · LangGraph 实战](docs/04-langgraph/README.md) | 用 State、Node 和 Edge 编排工作流，练习条件路由、循环、持久化和人工介入。 |
| [05 · RAG 原理与实践](docs/05-rag/README.md) | 搭建索引、检索和生成链路，进一步学习查询改写、重排及检索与回答质量评估。 |
| [06 · AI Harness 入门与实践](docs/06-ai-harness/README.md) | 为 Agent 配置任务规格、上下文、工具权限和验证流程，用最小示例了解如何记录过程并判断任务完成。 |

## 项目实战

| 项目 | 主要内容 |
| --- | --- |
| [LangChain 知识库助手](docs/projects/langchain-rag-assistant/README.md) | 用 LangChain、Milvus 和 DashScope 搭建文档上传、向量检索和问答服务。 |
| [LangGraph + MCP 智能出行助手](docs/projects/langgraph-mcp-travel/README.md) | 用 LangGraph 编排 Agent，接入天气、地图等 MCP 工具。 |
| [Vibe Coding 全栈开发指南](docs/projects/vibe-coding/README.md) | 用 Qoder 开发和调试 Spring Boot + Vue 3 项目，实践 Repo Wiki 和 MCP 配置。 |
| [AI 客服助手](docs/projects/ai-customer-service/README.md) | 阅读多 Agent 智能问诊客服的工作流、记忆与会话隔离设计。 |
| [AI 办公助手](docs/projects/ai-office-assistant/README.md) | 阅读多 Agent 协作的办公审核系统设计。 |

## 面试准备

| 资料 | 主要内容 |
| --- | --- |
| [Java 后端高频面试题](docs/interview/java-backend/README.md) | 原始 PDF，覆盖 Java 基础和常见后端面试主题。 |
| [大模型面试题 · 基础篇](docs/interview/llm/README.md) | 大模型应用开发、高频基础题和参考答案。 |
| [AI / Agent 应用开发面试题](docs/interview/ai-agent-development/README.md) | Agent、RAG 与后端相关面试题，附题目解析和参考答案。 |

## 推荐学习路线

- **建立基础。** 先读 Transformer，看懂模型如何处理上下文，再读 AI Agent，理解模型如何借助规划、记忆和工具完成任务。
- **动手开发 Agent。** 从 LangChain 的工具调用开始，再用 LangGraph 把任务拆成带状态、分支与循环的工作流。
- **实现文档问答。** 可以从 RAG 的索引、检索和生成三步开始，跑通基础流程后再读查询改写、重排与评估。
- **提高执行可靠性。** 阅读 AI Harness，把任务约束、权限、测试和完成条件接入已有的 Agent。

## 阅读与运行示例

每份资料在 `docs/` 下有独立目录，图片和 PDF 与对应文章一同保存。代码示例在正文里，运行时按对应章节准备依赖和模型配置。项目和面试资料页提供飞书原文入口，可从那里查看需要在飞书中打开的嵌入内容。
