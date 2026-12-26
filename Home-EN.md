> **🌐 Language / 语言**: [中文](Home) · **English**

<div align="center">

# AI Helper · English Wiki

### An open-source browser extension that lets LLMs operate web pages directly

Not just chat — it really clicks, fills forms, drags, uploads files, runs terminal commands, and can dynamically extend its tools via MCP.

[![Microsoft Edge](https://img.shields.io/badge/Microsoft_Edge-Addon_Store-0078D7?logo=microsoftedge&logoColor=white)](https://microsoftedge.microsoft.com/addons/detail/ai-helper-%E7%BD%91%E9%A1%B5%E6%99%BA%E8%83%BD%E5%8A%A9%E6%89%8B/kabhmgfbkhpbfhhnokaafhkdbckeipcl)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/xiweicheng/ai-helper/blob/main/LICENSE)
[![Version](https://img.shields.io/badge/Version-2.11.18-blue.svg)](https://github.com/xiweicheng/ai-helper/releases)

</div>

---

## 👋 Welcome to the AI Helper Wiki

**AI Helper** is an open-source Chrome / Edge browser extension (MIT licensed) that, together with an optional local **Agent service**, connects large language models to real web operations: reading pages, filling forms, uploading files, running commands — all with a single sentence.

This Wiki is the project's English documentation center, covering everything from installation and getting started to deep dives into the architecture. Whether you are a regular user who wants to get going quickly or an engineer preparing to do secondary development or contribute code, you will find what you need here.

## 📚 Wiki Contents

| Page | Description |
| --- | --- |
| **[Installation & Quick Start](Quick-Start-EN)** | Three installation methods, opening the side panel, configuring the API Key, and running your first task in 30 seconds |
| **[Core Features](Core-Features-EN)** | Detailed guide to 49 capabilities: auto form-filling, one-click summarization, scheduled tasks, knowledge-base Q&A, a sidebar todo list, goal mode, Git source control, a session recycle bin, a sidebar terminal, external tasks, and more |
| **[Voice Input (Local STT)](Voice-Input-Local-STT-EN)** | Speak instead of typing: three-part enablement, model packs, `Alt+V` and draft rules, privacy and resource usage |
| **[Built-in Tools Reference](Built-in-Tools-EN)** | Quick reference for 48 built-in tools by category: page operations, form input, file read/write, terminal commands, web search, MCP extensions |
| **[Agent Service](Agent-Service-EN)** | Installing and pairing the local Agent, security mechanisms (three-tier security + recycle bin), knowledge-base RAG, and the API |
| **[Configuration](Configuration-EN)** | All configuration items: basic settings, image recognition, ReAct, reflection, chat, and keyboard shortcuts |
| **[Architecture Overview](Architecture-EN)** | Five-layer architecture, core data flow, project structure, tech stack, and state-management design |
| **[FAQ](FAQ-EN)** | Troubleshooting for common issues in installation, configuration, usage, and Agent connection |

## ✨ Why Choose AI Helper

- **Really operates web pages** — Penetrates Shadow DOM and React controlled components; the AI finds fields, fills content, and clicks submit by itself.
- **Local files + terminal commands** — Optional local Agent with a three-tier command security policy plus a 7-day recycle bin as a safety net.
- **Voice input that never leaves the machine** — Local ONNX recognition writes a draft as you speak and adds punctuation in a high-accuracy final pass; audio is never uploaded and never auto-sent.
- **Built-in knowledge base (RAG)** — Import your own documents; hybrid vector + keyword retrieval with clickable citation sources in answers.
- **Any provider, switch in two clicks** — Save multiple OpenAI-compatible profiles; pick the provider then the model in the side panel and switch instantly.
- **Quality guaranteed** — Three-tier reflection + 7-dimension scoring; auto-revise or re-run when below threshold.
- **Fewer tokens** — Tool result caching plus token-budget management keep the 48 tools from bloating every request (tool pre-selection ships disabled and can be enabled on demand).
- **A real terminal in the sidebar** — An interactive shell on a real PTY with tabs, context menu and auto-reconnect.
- **Tasks can come from outside** — An open API plus a task inbox: CI, scripts or other systems submit tasks, the extension runs them and writes results back, with desktop notifications and retries.
- **Projects stay separate** — A `.ai-helper` project asset directory holds that project's skills, commands, rules and commit-message rules, loaded per session working directory.
- **Search the web when needed** — Built-in `web_search` with several providers or a custom endpoint, results treated as untrusted external content.
- **Selection Q&A that keeps going** — Multi-turn history, image editing and per-turn token usage in the overlay; answers can be saved to a collection, and the whole feature can be turned off.
- **Answers you can listen to** — Voice reading with play / pause / resume, plus clickable follow-up suggestions with a shuffle action.
- **Multi-assistant collaboration** — Each assistant has its own system prompt and toolset, with subtask dispatch for parallel execution.
- **Never miss an unfinished task** — desktop notifications when a task completes or fails, when a scheduled task finishes, and when the AI is waiting for your confirmation or clarification; one click jumps back to the side panel.
- **Full data autonomy** — Open-source MIT; indexes and configuration can all be stored locally.

## 🚀 30-Second Quick Experience

1. **Install** — One-click install from the [Chrome Web Store](https://chromewebstore.google.com/detail/ai-helper-%E7%BD%91%E9%A1%B5%E6%99%BA%E8%83%BD%E5%8A%A9%E6%89%8B/fnolhphogjkdcmnecpeckhjoeofldiac) or the [Microsoft Edge Add-ons Store](https://microsoftedge.microsoft.com/addons/detail/ai-helper-%E7%BD%91%E9%A1%B5%E6%99%BA%E8%83%BD%E5%8A%A9%E6%89%8B/kabhmgfbkhpbfhhnokaafhkdbckeipcl), or download the package from [GitHub Releases](https://github.com/xiweicheng/ai-helper/releases/latest) and load it in developer mode.
2. **Open the side panel** — Press `Ctrl+Shift+Y` / `Cmd+Shift+Y`, or click the extension icon.
3. **Enter your API Key** — In the options page "Basic Settings"; any OpenAI-compatible endpoint works, with a DeepSeek preset built in by default.
4. **(Optional) Unlock local capabilities** — Run `npm install -g ai-helper-agent && aha start -b`, then enter the pairing code in the "Agent" tab of the options page.

> For detailed steps, see **[Installation & Quick Start](Quick-Start-EN)**.

## 🎯 Typical Use Cases

| Scenario | One-line example |
| --- | --- |
| **Auto fill forms + upload attachments** | Attach an Excel file and let the AI open the form page, read rows one by one, fill each field, and submit |
| **Summarize the current tab and export** | Type `@` to select a web page → ask for a summary → export to Word / PDF / image |
| **Scheduled web monitoring** | Re-run the same prompt against a URL every day at 9 AM and write results into a designated session |
| **Ask your own documents** | Import PDF / Word / Excel into the knowledge base and get answers with citations |
| **Local files and terminal** | Let the AI read a project directory, run test commands, and inspect logs |

## 🔗 Related Links

- **Project home**: <https://github.com/xiweicheng/ai-helper>
- **Full technical documentation (web)**: <https://xiweicheng.github.io/ai-helper/>
- **Discussions**: <https://github.com/xiweicheng/ai-helper/discussions>
- **Issue tracker**: <https://github.com/xiweicheng/ai-helper/issues>
- **Chrome Web Store**: <https://chromewebstore.google.com/detail/fnolhphogjkdcmnecpeckhjoeofldiac>
- **Microsoft Edge Add-ons Store**: <https://microsoftedge.microsoft.com/addons/detail/kabhmgfbkhpbfhhnokaafhkdbckeipcl>
- **Agent service (NPM)**: `npm install -g ai-helper-agent`

## 📄 License

MIT License · Copyright (c) 2026 AI Helper

---

> Requires Chrome / Edge / Chromium **114+** (Side Panel API).
