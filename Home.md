<div align="center">

# AI Helper · 中文 Wiki

### 让大模型亲手操作网页的开源浏览器插件

不只是聊天 —— 真的会点击、填表、拖拽、上传文件、跑终端命令，还能通过 MCP 动态扩展工具。

</div>

---

## 👋 欢迎来到 AI Helper Wiki

**AI Helper** 是一个开源的 Chrome / Edge 浏览器扩展（MIT 协议），配合可选的本地 **Agent 服务**，把大语言模型真正接入到网页操作中：读网页、填表单、传文件、跑命令，一句话搞定。

本 Wiki 是项目的中文文档中心，涵盖从安装上手的每一步到架构原理的深入解析。

## 📚 Wiki 目录

| 页面 | 内容简介 |
| --- | --- |
| **[快速上手](Quick-Start)** | 安装扩展、配置 API Key、打开侧边栏，30 秒跑通第一个任务 |
| **[核心功能](Core-Features)** | 自动填表、一键总结、定时任务、知识库问答等 30 项能力详解 |
| **[内置工具](Built-in-Tools)** | 40+ 内置工具分类说明：页面操作、文件读写、终端命令、MCP 扩展 |
| **[Agent 服务](Agent-Service)** | 本地 Agent 的安装、配对、安全机制（三级安全 + 回收站）与知识库 RAG |
| **[架构与原理](Architecture)** | ReAct 推理循环、三级反思、工具预选、Token 预算与断点续接 |
| **[常见问题](FAQ)** | 安装、配置、使用中的高频问题排查 |

## ✨ 为什么选择 AI Helper

- **真的会操作网页** —— Shadow DOM 与 React 受控组件都能穿透，自己找字段、填内容、点提交。
- **本地文件 + 终端命令** —— 可选本地 Agent，命令三级安全策略 + 7 天回收站兜底。
- **内置知识库（RAG）** —— 导入自有文档，向量 + 关键词混合检索，回答附带可点击的引用来源。
- **任意厂商，两下切换** —— 保存多套 OpenAI 兼容配置，侧边栏先选厂商再选模型，随切随用。
- **质量有保障** —— 三级反思 + 7 维度评分，未达标自动修订或重跑。
- **数据自主可控** —— 开源 MIT，索引与配置均可保存在本机。

## 🔗 相关链接

- **项目主页**：<https://github.com/xiweicheng/ai-helper>
- **完整技术文档**：<https://xiweicheng.github.io/ai-helper/>
- **讨论组**：<https://github.com/xiweicheng/ai-helper/discussions>
- **问题反馈**：<https://github.com/xiweicheng/ai-helper/issues>
- **Microsoft Edge 扩展商店**：<https://microsoftedge.microsoft.com/addons/detail/kabhmgfbkhpbfhhnokaafhkdbckeipcl>

## 📄 许可协议

MIT License · Copyright (c) 2026 AI Helper

---

> 需要 Chrome / Edge / Chromium 114+ 版本（Side Panel API）。
