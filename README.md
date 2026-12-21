# 🤖 AI 工具全景导航

> 面向开发者与技术探索者的 AI 工具精选合集，覆盖本地 Agent 部署、工作流自动化、大模型服务接入与 AI 辅助编程四大方向。

---

## 📦 目录

- [🧠 本地 AI Agent](#-本地-ai-agent)
- [⚙️ 工作流自动化](#️-工作流自动化)
- [🌐 大模型服务与接入](#-大模型服务与接入)
- [💻 AI 辅助开发](#-ai-辅助开发)
- [🗺️ 如何选择适合你的工具](#️-如何选择适合你的工具)
- [🤝 贡献指南](#-贡献指南)

---

## 🧠 本地 AI Agent

在本地运行 AI Agent，保护数据隐私，无需依赖云端服务。

| 工具       | 简介                                   | 适用场景               |
|----------------|--------------------------------------------|------------------------|
| OpenClaw       | 本地化 AI Agent 框架，支持工具调用与多步推理 | 构建自定义本地 Agent   |
| Nanobot        | 轻量级 Agent 运行时，资源占用极低           | 边缘设备、低资源环境   |
| CoPaw（阿里云）| 阿里云出品的 Agent 开发框架，生态完善       | 企业级 Agent 开发      |

**扩展阅读：**
- [AutoGen](https://github.com/microsoft/autogen) — 微软出品，多 Agent 协作框架
- [CrewAI](https://github.com/joaomdmoura/crewai) — 面向角色扮演的多 Agent 编排
- [Ollama](https://ollama.com) — 一键本地运行主流大模型（Llama、Mistral 等）
- [ReMynd](https://remyndai.com) — macOS 桌面应用，为你和你的 AI Agent 提供本地照相记忆。捕获当前窗口并在 Mac 本地进行语音转录，默认保存在你的电脑上。

---

## ⚙️ 工作流自动化

通过可视化流程编排，将 AI 能力无缝嵌入你的业务流程，无需大量编码。

| 工具 | 简介 | 适合场景 |
|------|------|----------|
| [n8n](https://n8n.io) | 开源、可自托管的工作流自动化平台，支持 400+ 集成 | 开发者自建自动化流水线 |
| [扣子（Coze）](https://www.coze.cn) | 字节跳动出品的 AI Bot 与工作流搭建平台 | 快速搭建对话机器人与自动化 |
| [Dify](https://dify.ai) | 开源 LLM 应用开发平台，内置 RAG、工作流与 API 发布 | 构建企业级 AI 应用 |

**扩展阅读：**
- [Zapier](https://zapier.com) — SaaS 自动化老牌工具，生态庞大
- [Make（原 Integromat）](https://www.make.com) — 可视化数据流编排
- [Activepieces](https://github.com/activepieces/activepieces) — 开源 Zapier 替代品

---

## 🌐 大模型服务与接入

通过 API 或 SDK 快速接入顶级大模型能力，构建你的 AI 应用。

| 服务 | 提供方 | 特点 |
|------|--------|------|
| [Gemini](https://ai.google.dev) | Google | 多模态能力强，长上下文窗口（1M token） |
| [Claude](https://docs.anthropic.com) | Anthropic | 强推理、长文本处理、安全对齐优秀 |

**扩展接入：**
- [OpenAI API](https://platform.openai.com) — GPT-4o 系列，生态最成熟
- [DeepSeek API](https://platform.deepseek.com) — 国产高性价比模型
- [硅基流动（SiliconFlow）](https://siliconflow.cn) — 国内多模型聚合 API 平台
- [LiteLLM](https://github.com/BerriAI/litellm) — 统一调用接口，兼容 100+ 模型

---

## 💻 AI 辅助开发

让 AI 成为你的结对编程伙伴，提升开发效率。

| 工具 | 简介 | 适合场景 |
|------|------|----------|
| [OpenCode](https://github.com/...) | 开源 AI 编程助手，可本地化部署 | 隐私敏感的企业代码环境 |
| [Cursor](https://cursor.sh) | 基于 VSCode 的 AI 原生 IDE，深度集成 GPT/Claude | 日常 AI 辅助编程主力工具 |
| [Trae](https://trae.ai) | 字节跳动出品的 AI IDE，国内访问流畅 | 国内开发者首选 |
| [GitHub Copilot](https://github.com/features/copilot) | GitHub 官方 AI 编程助手，集成广泛 | GitHub 生态用户 |
| [Windsurf](https://codeium.com/windsurf) | Codeium 出品，Agent 级别的 AI IDE | 需要 AI 自主完成复杂任务 |

**扩展工具：**
- [Aider](https://github.com/paul-gauthier/aider) — 命令行 AI 编程工具，与 Git 深度集成
- [Continue](https://github.com/continuedev/continue) — 开源 Copilot 替代，支持本地模型

---

## 🗺️ 如何选择适合你的工具
```
你的需求
├── 数据不能出本地？        → Ollama + OpenClaw / Nanobot
├── 想搭自动化流水线？      → n8n（自托管）或 Dify
├── 快速做个 AI 应用？      → Dify / 扣子
├── 接入最强大模型？        → Claude API / Gemini API
└── 提升编码效率？
    ├── 预算充足            → Cursor + Claude
    ├── 国内网络优先        → Trae
    └── 完全开源            → Continue + Ollama
```

---

## 🤝 贡献指南

欢迎提交 PR 补充工具或修正信息！请遵循以下格式：

1. 在对应分类下添加工具行
2. 注明：工具名、官网/仓库链接、一句话简介、适合场景
3. 如有中文教程资源，请一并附上

---

⭐ 如果这个项目对你有帮助，欢迎 Star！
