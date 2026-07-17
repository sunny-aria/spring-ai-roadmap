# Spring AI 14 天学习路线图

面向 Java / Spring Boot 工程师的 **Spring AI** 系统学习路线。把学习拆成 14 天任务，每天配套：

- 📚 1–2 篇图文资料（官方文档 / 中文教程 / 社区示例）
- 📺 1–2 个 B站视频（已标注**具体分P**，点开直接看对应集）

基于 **Spring AI 1.0 GA**（2025-05-20 发布，稳定版）。

## 怎么用

- 直接打开本仓库的 **`index.html`**（纯静态单文件）：可勾选每日完成进度，进度存在浏览器本地，关掉不丢。
- 想在线看？开启 GitHub Pages 后直接当网页访问（把 `index.html` 当作站点入口）。

## 学习主线：Augmented LLM（增强型大模型）

```
ChatClient（统一对话入口）
   └─> Prompt 模板 / Advisors 拦截链 / Chat Memory 记忆
       / Tool Calling 工具 / VectorStore + RAG 检索 / Observability 可观测
```

> "Spring AI 之于大模型 ≈ Spring Integration 之于远程服务"——把 LLM 当一种特殊的远程服务来声明式调用。

## 14 天大纲

| 天 | 主题 | 核心产出 |
|----|------|----------|
| 1 | 概览与环境搭建 | 跑通 Hello World |
| 2 | ChatClient 核心 API 与对话 | 同步/流式对话、角色预设 |
| 3 | Prompt 与 PromptTemplate | 参数化模板、防注入 |
| 4 | 多模型接入（OpenAI / Ollama / 国产） | DeepSeek / 通义 / 本地 Ollama |
| 5 | 结构化输出 Structured Output | LLM → POJO 映射 |
| 6 | 流式输出与多模态 | SSE 推流、图文输入 |
| 7 | 函数调用 / 工具 Tool Calling | @Tool 暴露外部能力 |
| 8 | Advisors 机制（1.0 核心） | 日志 / 重试 / 自定义拦截 |
| 9 | 对话记忆 Chat Memory | 多轮会话 |
| 10 | RAG 基础：文档加载与切片（ETL） | 读取 / 分块 |
| 11 | VectorStore 向量库接入 | PgVector / Redis / Milvus |
| 12 | 完整 RAG 检索问答实现 | 检索问答全链路 |
| 13 | MCP 模型上下文协议 | @McpTool Server / Client |
| 14 | 可观测性 / 评估 / 综合实战 | Micrometer + 项目实战 |

## 资料来源

- 官方文档（稳定版）：<https://docs.spring.io/spring-ai/reference/1.0/>
- MCP 指南（2.0 快照）：<https://docs.spring.io/spring-ai/reference/2.0-SNAPSHOT/guides/getting-started-mcp.html>
- 官方示例仓库：<https://github.com/spring-projects/spring-ai-examples>
- 社区示例大全：<https://github.com/spring-ai-community/awesome-spring-ai>
- 每日对应的 B站视频与分P，见 `index.html` 内推荐。

## 说明

- 本仓库为学习用途整理；所引用的文档 / 视频版权归原作者所有。
- 路线图内容会随 Spring AI 版本演进更新，建议以官方文档为权威信源。
