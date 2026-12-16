# LLM2Agent Learning

从大模型基础到 Agent 工程实践的中文学习知识库。六篇教程覆盖 Transformer、Agent 架构、LangChain、LangGraph、RAG 和 AI Harness，配有原文图解与代码示例。

## 知识库目录

| 主题 | 你可以学到什么 |
| --- | --- |
| [01 · Transformer 架构](docs/01-transformer/README.md) | 从神经网络和激活函数起步，理解编码器与解码器、自注意力、QKV、多头注意力和位置编码。 |
| [02 · AI Agent 基础与实战](docs/02-ai-agent/README.md) | 理解模型、规划、记忆和工具如何协作，学习 ReAct、意图识别、多 Agent 协同和效果评估。 |
| [03 · LangChain 实战](docs/03-langchain/README.md) | 编写提示词模板、定义工具并接入模型，搭建支持记忆和流式输出的智能助手。 |
| [04 · LangGraph 实战](docs/04-langgraph/README.md) | 用 State、Node 和 Edge 编排工作流，练习条件路由、循环、持久化和人工介入。 |
| [05 · RAG 原理与实践](docs/05-rag/README.md) | 搭建索引、检索和生成链路，进一步学习查询改写、重排及检索与回答质量评估。 |
| [06 · AI Harness 入门与实践](docs/06-ai-harness/README.md) | 为 Agent 配置任务规格、上下文、工具权限和验证流程，用最小示例了解如何记录过程并判断任务完成。 |

## 推荐学习路线

- **建立基础。** 先读 Transformer，看懂模型如何处理上下文，再读 AI Agent，理解模型如何借助规划、记忆和工具完成任务。
- **动手开发 Agent。** 从 LangChain 的工具调用开始，再用 LangGraph 把任务拆成带状态、分支与循环的工作流。
- **实现文档问答。** 可以从 RAG 的索引、检索和生成三步开始，跑通基础流程后再读查询改写、重排与评估。
- **提高执行可靠性。** 阅读 AI Harness，把任务约束、权限、测试和完成条件接入已有的 Agent。

## 阅读与运行示例

每个主题在 `docs/` 下有独立目录，打开该目录即可阅读教程。图片放在文章旁的 `图片和附件/` 中，代码示例在正文里。运行示例时按对应章节准备依赖和模型配置。
