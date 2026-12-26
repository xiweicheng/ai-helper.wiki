> **🌐 Language / 语言**: [中文](Built-in-Tools) · **English**

# Built-in Tools Reference

AI Helper ships with **48 configurable tools** and can be dynamically extended via the MCP protocol. This page lists all tools by category and their purposes for quick reference.

> ← Back to [Wiki Home](Home-EN) · Related: [Core Features](Core-Features-EN) · [Agent Service](Agent-Service-EN)

---

## Tool Category Overview

| Category | Count | Description |
| --- | --- | --- |
| [Content Extraction](#content-extraction-7) | 7 | Read page content, structured data, and interactive elements |
| [Page Interaction](#page-interaction-5) | 5 | Click, scroll, wait, dialog handling |
| [Forms & Input](#forms--input-4) | 4 | Form filling, keyboard input, file upload, dropdown selection |
| [Tab Management](#tab-management-2) | 2 | Open / switch / close tabs |
| [Bookmarks & History](#bookmarks--history-1) | 1 | Search browser bookmarks and history |
| [Storage Management](#storage-management-2) | 2 | Cookies, localStorage management |
| [Network Requests](#network-requests-2) | 2 | Make HTTP requests, web search |
| [Media & Output](#media--output-5) | 5 | Screenshots, clipboard, QR codes, downloads, notifications |
| [Debugging & Development](#debugging--development-2) | 2 | Page appearance tweaks, CDP debugging |
| [AI Collaboration](#ai-collaboration-10) | 10 | Clarification, task planning, prototypes, retrieval, dispatch, todos and schedules |
| [Agent Service](#agent-service-4-requires-agent) | 4 | Files, recycle bin, commands, search, Skills |
| [Long-Term Memory](#long-term-memory-1-requires-agent) | 1 | Cross-session memory storage and retrieval |
| [Knowledge Base RAG](#knowledge-base-rag-3-requires-agent) | 3 | Knowledge-base retrieval and ingestion |
| [MCP Tools](#mcp-tools-dynamic-extension) | dynamic | Third-party tools extended via the MCP protocol |

---

## Content Extraction (7)

| Tool | Description |
| --- | --- |
| `page_content` | Get page content (text / html formats, cross-tab extraction supported) |
| `extract_data` | Extract structured data (table / links / forms / images / metadata, cross-tab supported) |
| `query_elements` | Extract interactive elements as a tree snapshot (**recommended first**; returns stable ref ids for `interact_element` / `fill_form`; open overlays lifted to the top, paginate with `page` / `hasMore`; re-query after page changes; supports filterByText / countOnly) |
| `search_in_page` | Regex search of page text (highlighting supported) |
| `iframe_content` | Get iframe content (same-origin, nested supported) |
| `scroll_collect` | Scroll and collect long content (deduplicated aggregation) |
| `read_image` | Deep-read a single image and return the vision model's text analysis (one of three sources: an image extracted from a document attachment via `file` + `image`, an image file in the Agent working directory via `path`, or an image pasted straight into the chat via `file="chat-images"` + index; pasted images ship only once, so re-read them here) |

---

## Page Interaction (5)

| Tool | Description |
| --- | --- |
| `interact_element` | Page element interaction (click / hover / type input; ref / text / selector locating, **ref preferred**) |
| `scroll_to` | Scroll to a position / element / text (alignment options supported) |
| `wait_element` | Wait for an element to appear / disappear (strict visibility detection) |
| `wait_navigation` | Wait for page navigation (load / domcontentloaded / networkidle supported) |
| `handle_dialog` | Handle page dialogs (alert / confirm / prompt); preset accept / dismiss before the triggering action |

---

## Forms & Input (4)

| Tool | Description |
| --- | --- |
| `fill_form` | Batch form filling (fields accept ref / selector locating; rich-text editors / contenteditable supported) |
| `keyboard_input` | Keyboard input (bypasses React controlled components) |
| `file_upload` | File upload (DataTransfer injection) |
| `select_dropdown` | Dropdown selection (native select + custom components, ref locating supported) |

---

## Tab Management (2)

| Tool | Description |
| --- | --- |
| `manage_tab` | Tab management (open / switch / close / back-forward / reload) |
| `list_tabs` | Get the list of all tabs |

---

## Bookmarks & History (1)

| Tool | Description |
| --- | --- |
| `search_browser_data` | Search browser bookmarks and history |

---

## Storage Management (2)

| Tool | Description |
| --- | --- |
| `manage_cookies` | Cookie management (CRUD + bulk clear by domain, **requires confirmation**) |
| `manage_storage` | localStorage / sessionStorage management (clear **requires confirmation**) |

---

## Network Requests (2)

| Tool | Description |
| --- | --- |
| `fetch_url` | HTTP requests (timeout, retry, exponential backoff, AbortSignal cancellation propagation) |
| `web_search` | Web search (requires a configured provider: Tavily / Brave / Serper / SerpAPI / Bocha / Zhipu / DeepSeek / SearXNG / custom endpoint; returns title, URL and snippet, treated as untrusted external content) |

---

## Media & Output (5)

| Tool | Description |
| --- | --- |
| `capture_page` | Page screenshots (download / visual analysis / download + analysis modes; viewport-only capture) |
| `clipboard` | Clipboard operations (copy / paste / get selected page text) |
| `qrcode` | Generate QR codes (QRCode library + Canvas fallback) |
| `download_file` | File downloads and download management (start / list / status / cancel; start **requires confirmation**) |
| `notify` | Desktop notifications |

---

## Debugging & Development (2)

| Tool | Description |
| --- | --- |
| `inject_css` | Modify page appearance (inject stylesheet / inline style / highlight text) |
| `debug_page` | Advanced page debugging via the Chrome DevTools Protocol (attach → operate → detach); supports native input events, XHR/fetch capture, console recording (including uncaught exceptions), page-context evaluation, full-page screenshots, device emulation, etc. |

---

## AI Collaboration (10)

| Tool | Description |
| --- | --- |
| `clarify_question` | Show a clarification dialog (recommended options, countdown, audio alert; concurrent requests are queued and shown one at a time) |
| `plan_task` | Complex task decomposition planning (parallel / sequential / conditional execution) |
| `preview_ui` | UI prototype preview and management (preview / get actions) |
| `search_chats` | Search conversation memory (current session / all historical sessions) |
| `dispatch_task` | Dispatch subtasks to sub-Agents (parallel dispatch supported) |
| `manage_agent` | Manage paired Agents (query status, switch Agents) |
| `exec_log` | Extract historical execution logs to analyze success paths and failure lessons |
| `take_note` | Keep a short private working note (decision / finding / constraint / blocker) that survives context compaction via an anchor message |
| `manage_todo` | Todo list management (add / update / complete / delete / query with priority, due date, note and link) |
| `manage_schedule` | Scheduled-task management (one-shot / interval / Cron; create, enable, run now, view history) |

---

## Agent Service (4, requires Agent)

| Tool | Description |
| --- | --- |
| `agent_file` | File operations (read / write / list / delete / download / trash_list / trash_restore, path sandbox) |
| `agent_exec` | Run terminal commands (black / gray / white-list three-tier security, force / timeout supported) |
| `agent_search` | Search files (by file name or content, fd / ripgrep accelerated) |
| `agent_skill` | Skill loading and execution (load / run actions) |

---

## Long-Term Memory (1, requires Agent)

| Tool | Description |
| --- | --- |
| `agent_memory` | Unified memory management. `store` for add/update/delete, `recall` for keyword search, `manage` for review/cleanup, distinguished by the action parameter |

---

## Knowledge Base RAG (3, requires Agent)

> Registered dynamically only when RAG is enabled in the options page and the Agent-side RAG dependencies are available.

| Tool | Description |
| --- | --- |
| `knowledge_search` | Search relevant content in the knowledge base (specify a collectionId, or search across libraries) |
| `knowledge_ingest` | Ingest text / local files / URLs into the knowledge base (metadata supported) |
| `knowledge_list` | List available knowledge bases and their document counts |

---

## MCP Tools (dynamic extension)

After connecting a third-party tool server via the MCP protocol, its tools are **auto-registered** into the system; the count depends on the connected MCP Servers. The latest MCP tool list is pulled from the Agent and injected before each reasoning round. See **[Agent Service → MCP Protocol Extension](Agent-Service-EN#mcp-protocol-extension)**.

---

## Sensitive-Tool Safety Confirmation

The following tools show a confirmation dialog before operating (**5-minute timeout auto-rejects**, gated by the `reactConfig.toolConfirmationEnabled` master switch; when off, sensitive operations run without asking):

- `manage_tab` (close action), `download_file`, `manage_cookies`, `manage_storage` (clear action)
- `agent_file` (delete action), `agent_exec`

> 💡 **Queuing & when the clock starts**: parallel subtasks can raise several confirmations / clarifications at once. Both dialog kinds share a **single-modal gate** and are displayed **one at a time in FIFO order** (the visible dialog tells you "+N other waiting"), so nothing can cover another dialog's buttons. The timeout countdown only starts once an item is **actually displayed** — queued requests burn no time, so you can never be denied without ever seeing the dialog. If the side panel is closed or the dialog cannot be delivered, the operation fails **closed** immediately instead of waiting out the 5 minutes.
>
> 💡 **What happens when a clarification times out**: confirmations fail closed (no approval, no execution), but **clarification is the opposite**. When the countdown really expires with no answer, the pre-selected **recommended option** is applied (`recommendedOption`, or the first option when unset); the model is told "continued with the recommended option \"X\"; do not ask the same question again", and the panel shows "Timed out — continued with the recommended option \"X\"". No more "wait 5 minutes, then get an empty answer". With zero options there is nothing to default to and it still settles as unanswered.

> 💡 **Approval scope lives only as long as what it was granted for**: "Allow Once" approves that single command; "Allow for This Task" remembers the approval only inside the current task run — it is revoked both when the run finishes and when the next task starts, so it never carries over to later tasks. Parallel commands are settled one by one per `toolCallId`, so clicking "Allow Once" on one never approves the others.

### Agent Command Execution Three-Tier Security

1. **Blacklist** (always blocked): `rm -rf /`, `mkfs.*`, fork bombs, curl-to-shell pipes, etc.
2. **Graylist** (requires confirmation): `sudo` / `doas`, `npm install -g`, `chmod -R 777`, `git push --force`, `rm -rf <relative path>`, etc.
3. **Whitelist** (allowed directly): regular commands

> The lists are evaluated **segment by segment**: chained commands, environment-variable prefixes, wrappers such as `nohup` / `env`, interpreter payloads (`bash -c`, `cmd /c`, `powershell -Command`) and the inside of `$()` are each checked separately, so `cd /tmp && sudo ...` requires confirmation too. See **[Agent Service → Tiered command control](Agent-Service-EN#tiered-command-control)**.

---

## Tool Configuration

In the side panel's **tool selection panel** (shortcut `Ctrl+T` / `Cmd+T`), you can filter by category, search, and enable / disable tools. Each assistant (Agent) can also have its own toolset. The tool panel listens in real time for MCP tool registration and unregistration.
