> **🌐 Language / 语言**: [中文](Core-Features) · **English**

# Core Features

AI Helper provides **49 core capabilities** covering input, reasoning, collaboration, management, terminal, and external integration. This page introduces them grouped by topic so you can quickly understand what the extension can do.

> ← Back to [Wiki Home](Home-EN) · Related: [Built-in Tools Reference](Built-in-Tools-EN) · [Architecture Overview](Architecture-EN)

---

## 1. Multimodal Input

### 1.1 Image Recognition Input

Attach images to a conversation and use a Vision API (OpenAI-compatible) for multimodal understanding and Q&A:

- **Image compression**: large images are automatically compressed (longest edge 1024px + JPEG 65%) to reduce token consumption
- **Independent API config**: a separate API Base / API Key / model can be configured for image recognition
- **Global switch**: image input can be enabled / disabled at any time
- **Multiple images**: attach several images at once for comparative analysis

### 1.2 File Upload Q&A

Upload files directly in the browser and extract their content — **no Agent service required**:

| Format | Extraction engine | Notes |
| --- | --- | --- |
| PDF | PDF.js (pdfjs-dist) | Full text extraction, multi-page support |
| Word (.docx) | mammoth.js | Rich text to plain text |
| Excel (.xlsx/.xls) | SheetJS (xlsx) | Multi-sheet CSV export |
| Plain text | FileReader API | Auto-detects 50+ extensions |

- **Agent-first upload**: when connected to an Agent, files are uploaded to the working directory so the LLM can operate on the original files directly
- **Browser fallback**: automatically falls back to browser-side extraction when the Agent is unavailable
- **File preview bar**: shows file name, size, extraction status, and supports deletion

### 1.3 Image Annotation Editor

A complete built-in image annotation capability — edit images in the preview before sending:

- **6 annotation tools**: brush (B), rectangle (R), ellipse (E), arrow (A), line (L), eraser
- Adjustable **color / thickness / opacity**
- **Undo support** (up to 20 steps, `Ctrl+Z`)
- **Keyboard shortcuts**: `Enter` to confirm, `Esc` to cancel
- **Auto-update after editing**: annotations immediately update the attachment list

---

## 2. Reasoning & Quality

### 2.1 ReAct Reasoning Loop

The project uses the **ReAct (Reasoning + Acting)** pattern as its core reasoning engine:

1. **Dynamic MCP tool injection**: pulls the latest MCP tool list from the Agent before each reasoning round
2. **Tool pre-selection** (off by default): before calling the main model, a lightweight API call decides which tools are needed, narrowing the 48 built-in tools down to 5–10 relevant ones and cutting token consumption (simple questions can skip the loop and answer directly). The switch has been removed from the settings page and ships disabled — enable it by importing `enableToolPreselect: true`; it only kicks in once more than 10 tools are registered
3. **Reasoning loop**: LLM thinks → decides to call a tool → executes the tool → feeds back the result → continues reasoning
4. **Token budget management**: dynamically computes the available budget (80%) from the model's context window, truncates by token count, and preserves `tool_calls` / `tool` message pairing integrity
5. **Context pressure monitoring**: three-level monitoring (safe / warning / critical) that automatically triggers summary compression
6. **Smart context compression**: auto-generates summaries of long quoted content so it doesn't permanently occupy the context
7. **Tool result caching**: parallel tool results are cached automatically (up to 30 entries)
8. **Parallel tool execution**: tools marked as parallel in the same round run concurrently via `Promise.all`
9. **Task decomposition**: `plan_task` supports sequential, parallel, and conditional execution strategies; failed subtasks support retry / rollback / continue
10. **Subtask dispatch**: `dispatch_task` delegates subtasks to other Agents for parallel execution
11. **Streaming responses**: OpenAI streaming (SSE) and DeepSeek thinking supported; replies render word by word in real time
12. **Clarification mechanism**: shows a clarification dialog when information is incomplete, auto-pauses the loop timer, and supports recommended options
13. **Multi-level timeouts**: API timeout / tool timeout / overall loop timeout are all independently configurable
14. **Cancellation control**: the user can cancel the reasoning loop at any time, isolated per session
15. **SW restart recovery**: a Keepalive port monitors Service Worker silent restarts and automatically notifies the Side Panel to recover
16. **Checkpoint**: auto-saved after each reasoning round, supporting resume after interruption

### 2.2 Reflection System (Multi-level Quality Assurance)

| Level | Description | Trigger condition |
| --- | --- | --- |
| **Tool observation hint** (replaces tool-level reflection) | Appends one zero-cost inline hint after a tool call, with no extra LLM call | Tool returns error / empty result / oversized result (>50000 chars) / 3 consecutive failures |
| **Subtask reflection** | Evaluates subtask result completeness and relevance | Only for subtasks marked as complex (configurable) |
| **Post reflection** | 7-dimension quality scoring of the final answer | Runs automatically after each reasoning round |

Post-reflection scoring dimensions: **completeness, accuracy, relevance, tool usage, clarity, safety, efficiency**.
Based on the score threshold it automatically decides: pass (≥7), revise (5–7), or re-run (<5).

### 2.3 Context Compression & Token Budget Management

- **Context usage indicator**: shows the live usage percentage below the input box (ring progress + safe / warning / danger color tiers); click to see the four-way breakdown (system prompt, tool definitions, history messages, current input)
- **Manual context compaction**: one click compacts history messages into an AI-structured summary with four fixed sections (task goal / completed & key conclusions / key identifiers / open questions & next steps); the instruction language follows the UI locale (persisted per session, undoable until a new message is sent; re-compacting merges the old summary with new messages)
- **Semi-automatic threshold compaction** (off by default): once enabled in the memory dropdown, a silent compaction runs before sending when context usage reaches the threshold (85% by default) and at least 4 messages have accumulated since the last compaction; two consecutive failures back off, and **no failure ever blocks sending**
- **Summary sedimentation into long-term memory** (on by default): a successful compaction stores the summary as cross-session long-term memory (`type: summary`, tags `compaction` + `session:<id>`); re-compacting the same session updates the same `memoryId` instead of piling up entries; when the Agent is not connected this is skipped silently and the summary stays usable in the current session
- **Adaptive token estimation**: Chinese ~1.5 chars/token, English ~4 chars/token
- **Automatic context window detection**: inferred from the model name (custom mapping supported; 256K default)
- **Message budget = context window − system prompt − tool definitions − output reserve**
- **Three-level context pressure monitoring**: safe / warning / critical
- **Message summarization**: auto-summarizes early messages when pressure reaches critical
- **Citation compression**: long quotes / selected content auto-compressed into summaries
- **Token-level truncation**: 70% head + 30% tail + truncation marker

### 2.4 Incremental Context Summarization

When the conversation context exceeds the budget, old tool-call rounds are automatically summarized:

- **Round extraction**: auto-detects complete tool-call rounds (assistant tool_calls + all tool results)
- **LLM summary generation**: calls a lightweight API to condense each tool-call round into a one-sentence summary
- **Fallback strategy**: if the summary request fails, falls back to deleting old messages directly
- **Batch processing**: multiple rounds can be processed in one token-overrun cycle

### 2.5 Quality Assessment Display

Visualization of post-reflection results:

- **Overall score**: 0–10, color-coded (green / yellow / red) + emoji
- **7-dimension radar**: an individual progress bar per dimension
- **Issues found**: specific problems and improvement suggestions
- **Evaluation process**: rounds, decisions, and reasoning details

---

### 2.6 Goal Mode: drive a task to completion unattended

An ordinary task is ask-once / answer-once. Light the 🎯 chip to the right of the Tools toggle and that round becomes a session-level **goal** the engine keeps pushing forward on its own.

- **Visible state** — the goal bar shows active / paused / achieved / unmet / budget-limited / cleared, plus "tried N times" (with "N left" once five or fewer remain), the attachments it depends on and any added constraints, with Edit / Pause / Resume / Clear
- **Independent evaluation, no second model** — after each self-declared completion one short standalone call (temperature 0, no tools) returns a single JSON verdict: unmet continues with an explicit correction, met stops, impossible is reported honestly as unmet
- **Four gates** — 20 finalize attempts (Resume after the cap grants another 20), time bounded by the overall loop timeout, a pause after three consecutive unmet verdicts with no successful tool call, and the existing loop detector; an evaluator failure does not burn the turn budget and two consecutive failures pause outright
- **Approval boundary for unattended runs** — starting a goal pre-grants task-level approval, shown as a "🔓 sensitive actions auto-approved" badge that can be revoked in one click; agent-side denylisted commands are refused regardless of any switch, and `clarify_question` is dropped for that run because a dialog nobody answers only stalls
- **Approval only comes from the panel switch** — goals created by intent detection never auto-approve sensitive actions; pausing, clearing or revoking approval withdraws the grant immediately
- **Attachments are remembered** — the goal keeps a dependency list (images / files / pages / knowledge bases, at most 12, names only) and the anchor explains why each decays; images pasted into the chat stay re-readable from round 2 via `read_image`
- **Only two switches** — the master switch and intent detection (a zero-token regex that recognizes "run in goal mode until done" and turns the goal on with a revocable toast). Turn / time budgets, stall threshold, evaluator failure cap and objective verification are fixed internal defaults
- **Close button** — the goal bar carries a direct "Close" action to end goal mode without going through the Clear confirmation

## 3. Multi-Assistant & Collaboration

### 3.1 Multi-Assistant Management (Agent System)

Create and manage multiple custom AI assistants, each with its own system prompt and tool permissions:

- **Built-in templates**: default assistant, code review expert, web automation assistant, data analyst, document writer
- **Custom Agents**: create dedicated assistants with icon, name, system prompt, model, temperature, and tool permissions
- **Agent selector**: quick switch at the top of the side panel, plus `@AgentName` quick switching
- **Tool filtering**: each assistant can have its own toolset to avoid context bloat
- **Subtask dispatch**: `dispatch_task` supports parallel dispatch; sub-Agents execute independently and return results
- **Agent persistence**: based on `chrome.storage.local`, survives restarts
- **AI create / edit assistant wizard**: describe the need in natural language to let AI generate a custom assistant; an existing assistant can also be handed to AI for rewriting / tuning

### 3.2 Skill System

Two types of skills cover both deterministic automation and AI-driven invocation:

- **Workflow Skill**: deterministic workflows defined in JSON/YAML, with parameter validation and execution-result display
- **Agent Skill**: AI capability extensions based on `SKILL.md`, invoked autonomously by the AI in conversation
- **Built-in skill**: the `skill-creator` meta-skill can create new skills from a conversation
- **Quick selector**: a "Skills" tab in the input dropdown for fast search and selection
- **Import methods**: JSON files, direct Markdown authoring, Zip packages (with resources), and URL downloads
- **Skill editor**: visual editing of `SKILL.md` content with description, version, and resource management
- **Global switch**: enable / disable all Skills with one click in the options page toolbox

### 3.3 MCP Protocol Extension

Supports the **Model Context Protocol (MCP)** to dynamically extend third-party tool capabilities:

- **Dynamic MCP tool injection**: pulls the latest MCP tool list from the Agent before each reasoning round and injects it
- **MCP Client**: JSON-RPC 2.0 communication over stdio transport
- **MCP Server management**: visually configure, connect, and disconnect in the options page "Toolbox"
- **Environment variable support**: each MCP Server can have its own env vars, with password inputs for sensitive values
- **Multiple Server support**: connect several MCP Servers at once; tools merge automatically and are grouped by Server
- **Global switch**: enable / disable all MCP services with one click
- **Quick selector**: an "MCP" tab in the input dropdown to quickly pick a specific MCP service

### 3.4 Long-Term Memory System

AI Helper has long-term memory that stores and retrieves user information across sessions:

- **Memory storage**: the AI auto-detects important information in conversation (preferences, knowledge, decisions) and proactively calls `agent_memory` to store it
- **Memory types**: fact memories and conversation summaries
- **Smart retrieval**: search historical memories by keyword, tag, and type (CJK text split into bigrams, zero external dependencies)
- **Semantic vector recall** (off by default): configure an embedding in the options page **Memory** tab and a vector channel joins the keyword pass, the two fused by rank; when disabled or unusable recall silently falls back to keywords. Derived vectors are cached in `memory-vectors.json` beside the memory file — droppable and rebuildable, and a config change requires pressing **Rebuild vector index**
- **Three injection tiers**: memories with importance >= 8 stay resident in the system prompt; the rest are injected by value within a 1500-character / 12-item budget; whatever is left surfaces only as tag index lines for the model to recall on demand
- **Memory management**: `review` scores entries and lists candidates by value; `compact` prunes low-value ones (value = importance x access frequency x time decay)
- **Visual management**: the bottom of the options page Memory tab lets you browse, search, sort, edit and delete entries, and compact low-value candidates in one click; the list reads the read-only `review`, so it never inflates recall statistics
- **Tag categories**: preferences, knowledge, decisions, custom
- **Importance scoring**: 1–10, helping the memory system prioritize
- **Storage location**: the memory file and all processing logic live inside the local Agent process (`~/.ai-helper-agent/memory/global-memory.json`), so long-term memory requires a connected Agent
- **Capacity warning**: max 50 facts and 20 summaries; writing past 80% returns a reminder, and **nothing is auto-deleted** — cleanup needs an explicit `compact`

---

## 4. Sessions & Panels

### 4.1 Multi-Session Management

- **Tab switching**: horizontal tab bar that auto-restores message history, model, tools, and temperature config
- **Session creation**: one-click create with auto-generated title (from the first user message)
- **Rename / delete**: via the right-click menu
- **Archive / restore (legacy snapshot channel)**: "Clear current conversation" writes to the separate `archivedSessions` store — up to 20, visible only to RAG retrieval. This is *not* the archive area below
- **Session archive area (removes from view, never deletes)**: archiving only sets `session.archivedAt`; messages, workspace binding and ReAct checkpoints stay intact. Archived sessions disappear from the tab bar, the "All sessions" dropdown and global message search alike. The entry point is `Archive area (N)` at the bottom of the "All sessions" panel, opening a full-screen panel grouped by archive time and searchable — clicking a row restores and switches in, hovering reveals Restore / Delete permanently. **Archiving is refused while a session is running or has queued work**; archiving the active session switches to the most recently updated one, and a scheduled task whose host session was archived rebuilds a dedicated session so results never land in an invisible session
- **Running-session dock** (`src/side_panel/session-dock.js`): chips stack along the left edge for every *other* session in three states — running (breathing halo + rotating arc + node/sub-task progress), queued (amber + count badge), done (green ✓ + `HH:mm`); the current session is never listed. It creates no run state of its own, only consuming the authoritative `QUERY_SESSION_RUNNING` reply and existing events, so it can never claim "running" after the background already stopped
- **Dock tooltip and click**: the primary line is that round's **user question** (queued prompt text → last user message in the session → title only as a fallback, read from IndexedDB because the in-memory snapshot can lag a round). Clicking a chip does more than open the session — it scrolls that question to the top and flashes the existing `bookmark-highlight` for 2 seconds (no fake location when the queued prompt is not stored yet or the entry fell back to a title)
- **Dock edge cases**: at most 8 slots, beyond that 7 entries plus a `+N` chip opening a 220px scrollable overlay; a wedged status is flagged by `isEntryStale` (running only + background no longer recognises it + 90s without updates), greys out and exposes the `×`; the `×` appears only for done and stale entries (an `×` on a running chip reads as "cancel this task") and persists; calibration pauses while the panel is hidden, rendering is debounced at 250ms, and `prefers-reduced-motion` drops the breathing, rotation and pulse
- **Cross-session message delivery**: background tasks append results to the original session when done
- **Persistent storage**: based on IndexedDB, auto-migrated from legacy `chrome.storage.local`
- **Export / import**: batch-select sessions and export as `.aihelper.json`
- **Session favorites**: pin frequently used sessions to a dedicated favorites list
- **Session switcher (`Alt+W`)**: an Alt+Tab-style overlay; hold the shortcut to cycle through sessions, and create a new one when there is none. Shortcuts are now `Alt+W` to switch and `Alt+Q` to close
- **In-session find (`Alt+Shift+F`)**: full-text search inside the current session with match highlighting, a hit counter and up/down navigation
- **Group collapsing**: the session list groups by today / yesterday / earlier, remembers the collapsed state, and group headers support bulk close
- **Session artifacts drawer**: collects the files a session produced (`src/side_panel/session-artifacts-panel.js`) with sorting, filtering, refresh and hover counts

### 4.2 Session Export / Import

- **Batch export**: select multiple sessions in a dialog, with select-all / invert / current-only options
- **Export format**: `.aihelper.json`, including full message history, execution logs, reflection scores, HTML content, and Agent config
- **Import compatibility**: supports the new `.aihelper.json` format and the legacy message-array format
- **Smart file names**: single sessions use the session name; multiple sessions use count + timestamp
- **Long-content export** (`chat-export.js`): exports now use an isolated document render plus chunked rendering instead of deep-cloning the whole session DOM, so long sessions (images, pseudo-elements, Mermaid) no longer stall or get truncated

### 4.3 Side Panel Chat Panel

- **Natural-language chat**: OpenAI-compatible API, DeepSeek V4 Pro by default
- **Model switching**: built-in DeepSeek series, with custom model add/remove and context-window mapping
- **Temperature control**: 4 presets (0.2 / 0.45 / 0.65 / 0.9) plus continuous fine-tuning
- **Memory limit**: configurable number of history messages sent to the LLM
- **Isolated chat**: a "don't reference prior context" mode
- **Text-selection Q&A**: selecting text inside the side panel pops up a quick menu
- **Prompt system**: custom prompt CRUD, `/` quick selection, drag-to-reorder
- **Input history**: up/down arrows to re-fill, with automatic deduplication
- **System prompt**: auto-injects environment info (Chrome extension, OS, Agent platform) and appends task-planning rules
- **Question list navigation**: hover the bottom message hot zone, expand the "question list" on the right, click to jump to past questions

### 4.4 Message TOC

Hovering an assistant message generates a floating navigation menu:

- Auto-extracts H1–H6 headings
- Floating panel with smooth scrolling to the target
- 1.5s highlight flash effect
- **Question-density dots**: the message-jump navigator renders density markers by question count, merging dense clusters and highlighting the current item; locating and scroll restoration are adapted to `content-visibility` layouts

### 4.5 Message Search

Full-text message search built into the side panel for quickly locating past conversations:

- **Dual-mode search**: global search (loads all sessions from IndexedDB) and current-session search (fast in-memory query)
- **Incremental loading**: searches the current session first for instant results, then searches other sessions one by one, updating as it goes
- **Advanced syntax**: `&` (AND) and `|` (OR) combined search, with `&` taking precedence over `|`
- **Navigation**: clicking a result switches to the target session, scrolls to position, with a 2-second highlight animation
- **Search history**: up/down keys navigate history (up to 20 entries)
- **Term highlighting**: matched words highlighted with 30 chars of context before and after

### 4.6 Message Bookmarks

One-click bookmarking of important AI answers:

- **One-click bookmark**: click the bookmark icon in the message action bar
- **Pin support**: important bookmarks can be pinned
- **Search & filter**: AND/OR advanced search syntax
- **Grouped display**: grouped by current session and other sessions, with matched-term highlighting
- **Quick locate**: click a bookmark to jump to it
- **Auto-cleanup**: orphaned bookmarks are removed when the message or session no longer exists

### 4.7 Message Actions

| Action | Description |
| --- | --- |
| Copy message | Copies the raw Markdown content |
| Edit & resend | Fills the message back into the input box |
| Quote & follow-up | Sets the assistant message as quoted context (auto-compressed summary) |
| Export Word | Markdown converted to a standard `.docx` download (OOXML format) |
| Export PDF | Exported via the browser print window |
| Export image | Message rendered to an image download |
| Export JSON | Full conversation history (including execution logs) as JSON download |

### 4.8 Markdown & Mermaid Rendering

- **Full Markdown support**: code blocks (with line numbers, copy button, language label), tables (exportable to Excel / copy as Markdown), quotes, lists
- **Three-phase placeholder strategy**: Mermaid → code blocks → tables are extracted as placeholders in order, then restored after rendering
- **Mermaid diagrams**: flowcharts, sequence diagrams, Gantt charts, etc., with zoom (`Ctrl+wheel`), drag-pan, PNG download, copy to clipboard, and source view
- **Rendering stability**: on failure the source is auto-repaired and retried; `.mermaid` elements render one by one (not in a batch) to avoid a batch DOM-reference invalidation after session switches; failures only log a debug line
- **Inline Markdown in table cells**: bold, italic, code, strikethrough

### 4.9 UI Prototype Preview System

- **Inline preview**: iframe `srcdoc` rendering with auto-detection of full documents vs fragments
- **Zoom control**: 0.25x–2.0x, `Ctrl+wheel` / `Ctrl+0` to reset
- **Prototype library**: saved to IndexedDB with open / edit / delete support
- **Export**: download as an `.html` file or open in a new tab
- **Continue optimizing**: one click fills the optimization instruction into the input box

### 4.10 Execution Log Panel

- **Live mode**: updates in real time during reasoning with a pulse animation indicating execution status
- **Static mode**: shows the full execution timeline after completion
- **Task-group visualization**: complex tasks grouped by task group, collapsible / expandable
- **Node details**: tool name, status, duration, input params, output content, API request details
- **Summary stats**: total nodes, success / failure counts, subtask progress
- **Status filter**: filter by success / failure / subtask

---

### 4.11 Sidebar Todo List

Things that come up mid-conversation no longer need a window switch: the sixth entry on the right rail is a todo list, and its badge shows the number of unfinished items even while the panel is closed.

- **Two tabs + three states** — todo / done render one at a time with their own counts; clicking the status circle cycles pending → in progress → done, and the row menu spells out the same actions in words
- **Complete fields** — priority bar (high / medium / low, 3px on the left), note, due date (overdue shown with a warning color and ⏰), and an external link (http/https only, rendered as a domain chip)
- **Inline editing never loses text** — title / note / due date / link are edited in place, and a full re-render restores the draft, focus and caret; while a row is being edited the hover action bar is not rendered at all so it cannot cover the input
- **Shortcuts** — `Alt+T` toggles the panel, `Alt+A` focuses the add box, `↑`/`↓` move between rows, `Alt+B` / `Alt+L` / `Alt+D` / `Alt+P` for note / link / done / priority
- **One import and one export entry** — the header menu holds only "stats / export… / import…". Export picks a range (all / todo / done) and a format (JSON for re-import, Markdown for reading); import parses the file first and then offers merge or replace, with a clear warning and the original data restored if the write fails
- **Stats view** — completion rate, the four counts, a 7-day completion bar chart, today's added / completed, the streak, and unfinished high-priority items
- **Turn one item into a prompt** — fill the input box or copy the composed text; a row can also be dragged straight into the chat input
- **Durable storage** — IndexedDB `todos` plus a 90-day completion log; optimistic updates with serialized writes, and a failure rolls back only that one item with a toast instead of failing silently
- **Due reminders** — a periodic alarm scans overdue unfinished items and fires a desktop notification, so nothing is missed just because the panel is closed
- **Views and batch work** — filter by state, sort by priority / due date, search by keyword, batch complete or delete, and hand one todo to the AI to split into sub-steps
- **Pin and copy note** — important items can be pinned; notes can be copied in one click, and new items can be configured to land at the top
- **AI prompt hints** — the panel shows how to create or edit todos with a single sentence

### 4.12 Session Archive & Running-Session Dock

Running several tasks at once fills the tab strip, and "not looking right now" is not the same as "safe to delete":

- **Archiving only removes it from view** — `session.archivedAt` keeps messages, the workspace binding and the ReAct checkpoint intact while the tab bar, session list and global search hide it; restore or delete permanently at any time
- **The entry takes no permanent space** — "Archived (N)" at the bottom of the all-sessions panel opens a full-screen panel grouped by archive date and searchable; one click restores
- **Running-session dock** — a rail of chips on the left edge shows other sessions as running / queued / done; the tooltip leads with the question you asked, and one click jumps there and highlights it
- **Edge cases** — a running or queued session refuses to be archived; a long list collapses into `+N`; a wedged status (background no longer knows it and 90s without updates) greys out and becomes removable

### 4.13 Session Recycle Bin (soft delete + 30-day expiry)

Deleting a session is no longer permanent — it is a soft delete into a recycle bin, guarding against accidental deletion. Semantically distinct from the archive area (which keeps sessions forever):

- **Soft delete** — deletion writes `deletedAt`; messages / checkpoint / working-directory binding are kept; sessions with still-running jobs are counted to avoid deleting an in-flight session
- **Recycle bin** — a new entry in the all-sessions panel lists trashed sessions by deletion time, computing remaining days (expires today / N days left); clicking a row restores and jumps into it; single permanent delete and empty-bin are available
- **Auto-purge on expiry** — trashed sessions older than 30 days are physically removed by a background sweeper

### 4.14 First-use Onboarding Wizard & Unconfigured-Model Guidance

- On first use with no model configured, an onboarding wizard guides the user through API key / model / endpoint setup; with no model configured the chat entry shows explicit guidance instead of failing silently
- The wizard is width-limited and centered, with an explicit close button in the top-right (clicking the mask does not auto-close, preventing accidental dismissal)

## 5. Web Operations & Local Capabilities

### 5.1 Text-Selection Floating Toolbar

Selecting text on any web page pops up a frosted-glass floating toolbar:

- **AI search**: opens the side panel and starts a search
- **Quick actions**: explain, translate, summarize
- **Custom tools**: add custom-prompt tools with drag-to-reorder
- **Follow-up input**: inline input box for direct follow-up questions
- **Result panel**: draggable, resizable floating panel with Markdown rendering and a lock to prevent closing
- **Suggested follow-ups**: auto-generated follow-up buttons in AI responses
- **Custom Q&A & tool calls**: a "manage" entry in the top-right configures custom prompts for one-tap custom Q&A; the floating answer panel supports tool calls, so answers are no longer text-only
- **Config options**: icon-compact mode, direct count display, domain blocking, temporary hide

### 5.2 Deep Shadow DOM Penetration

Recursive penetration of Shadow DOM and same-origin iframes for element lookup and operation:

- **Recursive penetration**: `deepQuerySelector` / `deepQuerySelectorAll` can pierce multiple Shadow DOM layers (max depth 5)
- **iframe support**: automatically searches inside same-origin iframes
- **Visibility detection**: strict visibility checks (display / visibility / opacity / size)
- **React component support**: `keyboard_input` bypasses React's synthetic event system; `fill_form` supports rich-text editors like contenteditable / prosemirror

### 5.3 @ Web Page Tab Selector

Typing `@` in the input box opens a selector with a new "Web" tab to quickly pick a current browser tab as conversation context:

- **Tab list**: lists all open tabs in the current window with favicon, title, and URL
- **Current-page marker**: highlights the active tab
- **Keyword filter**: quick filtering by title / URL
- **Context injection**: selecting a page injects its content as conversation context
- **Dynamic counts**: tab titles show live option counts (e.g. "Assistants (5)", "Web (12)")

### 5.4 Working Directory Management

After connecting the Agent service, browse and manage the local file system directly in the side panel:

- **Directory tree browsing**: breadcrumb navigation, go up a level, click to expand, sort by name / size / modification time
- **Multi-select operations**: checkbox batch selection with select-all / deselect-all, batch download as ZIP, batch delete
- **Drag-and-drop move**: drag files / directories within the panel to a target path, including onto the breadcrumb for quick moves
- **Keyboard navigation**: `↑↓` navigate, `Enter` open, `Space` select, `Delete` delete, `F2` rename, `Esc` cancel
- **Directory cache**: LRU cache of the 20 most recent directories (30s TTL)
- **Agent-switch awareness**: cache resets and refreshes automatically when the Agent connection state changes
- **File-based Q&A**: select a file to attach its path as context to the chat input with one click
- **Upload**: button selection and drag-and-drop upload, streaming HTTP upload (up to 3 concurrent), with progress panel and cancel
- **Download**: streaming download with progress bar, cancel support, auto-ZIP for directories
- **Virtual scrolling**: auto-enabled when there are more than 200 file items, rendering only the visible area
- **Right-click action menu**: file / directory rows expose copy path / rename / delete / move and other common actions via right-click
- **Multi-select drag**: select several files and drag the whole batch to a target directory or breadcrumb node to move them, with per-file success / failure feedback
- **Per-session memory**: the workspace panel remembers each session's last view (File / Git) and selected repo, restoring them on switch-back; breadcrumbs support `Ctrl` / `⌘` + click to copy that level's path

### 5.5 File Preview

Click a file in the working directory to preview it instantly without leaving the side panel:

| Type | Preview capability |
| --- | --- |
| Text / code | Syntax-highlighted preview with line numbers (limit 1MB / 10000 lines) |
| PDF | Built-in PDF.js preview with zoom, page navigation, fit-to-page |
| Word (.docx) | mammoth.js HTML preview (limit 20MB) |
| Excel (.xlsx) | Parsed server-side and rendered as a table, first 2000 rows |
| Images | Built-in preview with wheel zoom + drag pan (limit 50MB) |

- **File details**: click the info button to show permissions (rwx + octal), UID/GID, MIME type, and timestamps

### 5.6 Scheduled Tasks

Create scheduled tasks that automatically run preset instructions at specified times and write results into a bound host session:

- **Three scheduling rules**: one-time (after N minutes / at a specific time), interval (e.g. `30m` / `2h` / `1d`), and Cron expressions (5-field)
- **Web context**: bind a specific web page as context, with "extract body" or "URL only" modes
- **Host session**: results land in a host session; if the host session is deleted, a dedicated session is self-healed on execution
- **Scheduling engine**: based on Chrome Alarms; alarms are rebuilt automatically after a Service Worker restart
- **Management & control**: the management panel supports create / edit / delete / enable / disable / run-now
- **Run history**: records status, duration, and errors for each run (up to 50 entries)
- **Desktop notification**: task completion / failure triggers a desktop alert per the "Scheduled task notification" switch (on by default — especially important since background runs have no other alert channel); click the notification to open the side panel
- **End conditions**: interval tasks support "max run count" and "deadline" for auto-disable

### 5.7 Git Source-Control Panel (SCM)

A **File / Git** view switch on the workspace panel opens an in-sidebar Git workflow — no need to switch to a terminal. Requires the local Agent and a detected Git repository in the working directory; when none is detected, a "recheck" entry clears the cache and re-probes (and never leaves the button stuck on "checking…"):

- **Changes / History tabs**: Changes (staged / unstaged grouping, list / tree toggle, stage-all / unstage-all); History (commit list, search by message / author / hash, author filter, paginated load-more)
- **Full branch lifecycle**: switch / create / merge / rename / delete, set / unset upstream, delete remote branches; merge supports `--no-ff` and squash; deleting an unmerged branch requires forced confirmation
- **AI-generated commit messages**: reads the current diff and produces a Conventional Commits message to fill the commit input; committing with nothing staged auto-stages
- **History signatures & right-click actions**: commits show a GPG signature badge (signed / bad signature / unverified); right-click on a commit or file change supports revert and cherry-pick
- **Ignore rules / Stash / repo maintenance**: visual add/remove + raw edit for `.gitignore`, plus local ignore rules (`.git/info/exclude`); stash, pull/push; repo maintenance covers reflog recovery, tag management, worktrees, and editing the remote URL
- **Discovery & memory**: repo discovery uses a TTL cache; the workspace panel remembers each session's view and selected repo; **Git sub-tabs (changes / history / branches) are remembered per session** and their storage keys are reclaimed when the session is cleaned up; breadcrumbs support `Ctrl` / `⌘` + click to copy a level's path
- **Branches tab and branch chip**: a dedicated Branches tab manages local / remote branches, and the input area shows a branch chip to see and switch the current branch
- **One-click `git init`**: an empty directory can be initialized straight from the Git panel, no terminal needed
- **Project-level commit rules**: a `commit-message.md` in the project defines how AI-generated commit messages are written, and the Git panel prefers it over the default Conventional Commits style

---

## 6. Reliability & Operations

### 6.1 ReAct Checkpoint Resume

- **Auto-save**: a Checkpoint is saved to IndexedDB after each ReAct reasoning round
- **SW restart recovery**: state auto-recovers via `chrome.storage.session` after a silent Service Worker restart
- **Manual resume**: interrupted task cards show a "**Continue**" button to append a description and resume
- **Streaming output preserved**: resumed streaming output is fully saved to message history and survives page refresh
- **TTL expiry**: Checkpoints are cleaned up automatically after 7 days
- **Multi-connection management**: IndexedDB supports safe close and rebuild of the SW + Side Panel dual connection

### 6.2 Token Statistics Panel

- **Real-time stats**: token consumption updates after every API call
- **Session stats**: cumulative consumption and average per round for the current session
- **Today's stats**: cumulative consumption and call count for today
- **History**: token usage history for the last 7 days

### 6.3 Desktop Notifications & Completion Feedback

Know the outcome even when tasks run in the background (managed in the options page "Basic" → "Completion feedback" section):

- **Three independent switches**: task completion / failure notifications, scheduled-task notifications, and interaction reminders (when the AI is waiting for confirmation or clarification) — toggle any time in the options page with immediate effect
- **Task completion / failure notifications**: shown only when the side panel is not visible (no interruption when visible); success notifications auto-dismiss, failures stay until manually closed; clicking a notification opens the side panel and jumps to the corresponding session
- **Scheduled-task notifications**: scheduled tasks run in the background with no other alert channel, so they always pop up when the switch is on (on by default)
- **Interaction reminders**: when the reasoning loop is waiting on a sensitive-operation confirmation or clarification, a desktop reminder pops up so a task never gets stuck unnoticed; no interruption while the side panel is visible
- **Multi-instance dedup**: tab-bound mode can open multiple side-panel instances; notification creation is centralized in the Background (globally unique) and visibility is judged against the instance that started the task, so duplicates never pop up
- **Completion sound & confetti**: distinct sounds for success / failure and a success confetti animation, each independently switchable

### 6.4 Theme Switching (Light / Dark / System)

The entire UI is built on semantic color tokens and supports three theme modes (light by default); switching takes effect instantly and stays in sync across every surface (storage key `appTheme`):

- **Three modes**: System (flips live with the OS `prefers-color-scheme`) / Light / Dark
- **Two entry points**: the segmented control in Options → Basic → "Appearance" to pick directly; and the "Theme: <current>" item in the side panel's top "More" menu, which cycles Light → Dark → System
- **Cross-page sync**: switching in the side panel, options page, or selection toolbar propagates to the others instantly without a reload
- **No first-paint flash**: the resolved theme is mirrored locally and applied to the root element before scripts run, so dark-mode users never see a white flash on open
- **Fully tokenized**: body text / Markdown / tables / code blocks / blockquotes / Mermaid diagrams follow the theme; PDF / Word / HTML exports stay a white-background, black-text light paper regardless of dark mode
- **Dark-mode quality gate**: dark mode is verified by a per-overlay contrast scan (WCAG AA) and large white-blob detection, eliminating any "mismatched" leftover colors
- **White text on brand fills is gated**: `--brand-fill` is the dedicated solid token for persistent white body text (not an alias of `--brand-500`, which is specced at the 3:1 non-text-graphic threshold), measuring 5.59:1 light / 4.77:1 dark; `scripts/theme-contrast-check.py` checks both theme blocks and exits non-zero when either falls below AA

### 6.5 Objective Sub-task Completion Verification

Complements the "Reflection System": reflection is the model's subjective self-scoring of answer quality, whereas this feature uses real page / command evidence to **objectively** verify whether the sub-tasks decomposed by `plan_task` were actually met, instead of trusting the model's self-report (fully byte-for-byte unchanged when left off):

- **Criteria declaration**: each sub-task may carry `doneCriteria` acceptance checks supporting `element_exists` / `element_absent` / `text_contains` / `attribute_equals` / `url_matches`
- **Objective evidence gathering**: the content side penetrates multi-layer Shadow DOM and same-origin iframes to locate targets; a tri-state verdict `satisfied` / `unmet` / `indeterminate` never reports an unavailable evidence channel as unmet
- **Optional auto-rerun loop**: four gates (retryable / progress / budget / under-max) drive unmet sub-tasks back through re-execution; the rerun halts the moment the missing set stops shrinking monotonically, preventing oscillation
- **Inline, non-blocking**: evidence is gathered live inside each sub-task's `onDone` (best effort) with a per-item timeout, without interrupting the main loop
- **Toggles**: the "Completion Verification" switch and the "auto-rerun" sub-switch (shown only when the former is on) live in the Options → ReAct tab

### 6.6 Voice Input (Local STT)

Say it instead of typing it, with **audio that never leaves the machine**: the optional Agent runs an ONNX recognizer locally — a streaming model writes the draft as you speak, then a final-pass model adds punctuation and normalizes numbers (off by default; needs the dependency and a model pack first):

- **Three-part enablement** — optional dependency (`sherpa-onnx-node`) + model packs (`online` / `offline` / `vad`, any subset) + the switch. Until all three are ready the 🎤 button stays hidden instead of failing after a click
- **Three pacing modes** — Options → Voice → Recognition pacing offers **Instant / Balanced (default) / Precise**: Instant only shows the streaming draft (the pre-refinement behavior), Balanced refines each finished sentence as you speak, Precise emits text when a sentence ends
- **Sentence-level live refinement** — the Agent splits sentences with endpoint detection plus RMS silence (pure JS, avoiding the VAD crash), looks back for a cut point on very long sentences, and refines each sentence with the offline model; the client draft is a sentence table where manual edits lock only that sentence
- **Pickable microphone** — Options → Voice → Input device can target any recording device on the machine (system default by default); if it disappears, capture falls back and the strip says so once
- **Taking over never loses text** — once you edit the input by hand, later drafts only append what is genuinely new; a hypothesis that would rewrite rather than extend your text is skipped entirely
- **Finalizing never sends** — the result only fills the input; sending stays your call, and adding a sentence mid-generation does not turn Send into Stop
- **A recorder strip that holds up** — 24 volume bars, timer, silence hint, `Esc` to cancel, `Alt+V` that also works while the focus is on the page, and Enter-to-send that stops and finalizes first
- **Bounded resources** — 5-minute take limit, one concurrent session, engines unloaded after 10 idle minutes; the final pass runs on a worker thread so the Agent stays responsive, and near the RSS threshold it falls back to the draft

> Full setup, model-pack layout and API → **[Voice Input (Local STT)](Voice-Input-Local-STT-EN)**

## 7. Terminal, External Tasks & Project-Level Assets

### 7.1 Interactive Sidebar Terminal

A real interactive shell in the sidebar instead of switching to an editor terminal (`src/side_panel/terminal-panel.js` + `agent/src/terminal/`):

- **A real PTY, not command replay** — the Agent provides a pseudo-terminal via `@homebridge/node-pty-prebuilt-multiarch`, the front end renders with `@xterm/xterm` + `addon-fit`, and a WebSocket carries input/output, so full-screen programs such as `vim` or `top` work
- **Multiple tabs** — right-click the tab strip to rename / create / close a tab; the terminal area menu offers copy / paste / select all / clear; with a selection `Cmd/Ctrl+C` copies and `Cmd/Ctrl+V` pastes (multi-line paste uses bracketed paste and is not executed line by line)
- **Auto reconnect** — after the Agent drops, the terminal reconnects with backoff; switching sessions invalidates the working-directory cache so it never runs in a stale directory
- **Hideable entry** — turn the terminal entry off in the sidebar-entry settings if you do not need it
- **On-demand dependencies** — the panel guides the optional PTY install on first use and reports failures explicitly

### 7.2 External Task Open API & Inbox

Let CI, scripts or other systems hand tasks directly to AI Helper, which runs them in a session and writes results back.

- **Open API** (`agent/src/openapi/`): `/open/v1` offers submit / detail / list / cancel / capability probing; tasks are file-backed, pending tasks expire in 7 days, terminal states are kept 7 days, and each key may hold at most 50 pending tasks
- **Identity and keys**: an install-level `identityId` distinguishes multiple devices sharing one extension ID; keys are bound to an identity and can be revoked
- **Callbacks**: HMAC-SHA256 signatures, exponential-backoff retries and SSRF protection; the **query endpoint is authoritative**, callbacks are notifications only
- **Inbox** (`external-tasks-panel.js`): 30-second polling, search / sort / filter, sync-now and a badge; run a task manually (new or current session, optional model provider), reject it, and the result is written back automatically
- **Notifications and retries**: desktop notifications have their own switch, and failed / expired external tasks can be retried manually
- **CLI**: `ai-helper-agent task submit / list / get / wait / cancel`
- **Pairing window**: to add a device to an already-paired Agent, open a 5-minute pairing window from the settings page (code auto-filled, with a countdown); it is reclaimed on expiry, successful pairing or manual close. `paircode --open [minutes] / --close` does the same on the CLI

### 7.3 Project-Level Assets & Project Prompts

Skills, commands and rules that only apply to one project live in that project's directory and load per working directory.

- **`.ai-helper` project directory**: holds project prompts, rules, preset commands and skill templates, loaded per session working directory
- **Unified naming**: the former "project preset commands" are now called **project prompts** consistently across UI and docs
- **Project commit rules**: `commit-message.md` in the project decides AI-generated commit message style
- **Zip skill import**: import a project skill from a local Zip; duplicate detection checks directories, so existing assets are never silently overwritten

### 7.4 Web Search (`web_search`)

- Returns title, URL and snippet, treated as **untrusted external content**
- Providers: Tavily / Brave / Serper / SerpAPI / Bocha / Zhipu / DeepSeek / SearXNG or a custom endpoint; each provider's API key is stored separately, so switching back and forth never loses a key
- **Availability gating**: the tool is absent until a provider is configured, and the sidebar and tool layer agree on that gate

## 8. Interaction Efficiency & Tool Governance

### 8.1 Selection Enhancements

- **Add to chat** — append the selection to the current conversation as context for the next turn
- **One-turn model / agent override** — use a different model or agent for a single turn without changing the session defaults
- **Menu layout** — custom Q&A and add-to-chat buttons stay pinned at the bottom while the command list scrolls; the file picker drops its own search box and filters with the input keyword
- **Custom Q&A overlay** — multi-turn history, image editing passthrough, lightweight step notices, and a **per-turn token usage** label; context is trimmed to the model budget and historical images are not resent
- **Saved Q&A** — selection Q&A can be stored in the "Custom Q&A" tab of the collection panel with summaries and cascading cleanup
- **Can be turned off entirely** — the options page can disable selection features for users who do not want them

### 8.2 Voice Reading & Follow-up Suggestions

- **Voice reading** (`message-speech.js`): Web Speech API based, available from both the message toolbar and the full-screen header; long text is split into chunks, playback stops when switching sessions, and the header collapses to icons when narrow
- **Follow-up suggestions** (`followup-generator.js`): 2–3 clickable follow-ups after each answer, either sent directly or dropped into the input box; a "shuffle" action regenerates them, results persist with the message, and the feature can be disabled (it costs one extra lightweight model call)

### 8.3 Floating Panels & Double-Click Full Screen

- **Float and resize**: workspace, favorites, search, todo, schedule and terminal panels can detach into floating windows with a draggable title bar and bottom-right resize; returning to embedded mode resets the float styles
- **Double-click the title bar** on schedule, bookmark, terminal and other panels to toggle full screen
- **No focus stealing**: after a panel detaches into its own window, tool actions no longer treat the extension page as the active tab and pull the window forward

### 8.4 Input Queue (Interject / Sequential / Merge)

- **Two modes** per entry: **interject** (can be carried into the round after the current one finishes) and **sequential** (acts as a barrier until the previous round fully ends)
- **Multi-select merge**: two or more queued messages can be merged into one with their attachments; entries already executing are excluded and explained
- **Ordering**: drag to reorder; state is persisted synchronously, so a crash loses at most the wording being edited

### 8.5 Tool Governance & Usage Stats

- **Action-level parallelism**: read-only actions (e.g. `manage_storage` `get`) run in parallel while writes within the same tool stay serialized
- **Unified error result protocol**: `makeErrorResult` normalizes errors with codes and retryability so the model can retry or change course
- **Usage stats panel**: call frequency, success rate and average duration per tool
- **No layout jumping on consecutive calls**: the existing tool card / group title is reused for "thinking / streaming" instead of inserting a dedicated row

### File Recycle Bin

Agent-side file deletions default to soft delete — moved to the recycle bin instead of being physically removed:

- **Soft-delete protection**: deleted files are auto-moved to `~/.ai-helper-agent/.trash/` with the original path and time recorded
- **7-day retention**: expired files are auto-cleaned (opportunistic cleanup before operations + periodic cleanup every 6 hours)
- **One-click restore**: restore to the original path via `agent_file(action=trash_restore)`
- **API integration**: `/api/fs/delete` uses the recycle bin by default; `/api/trash/restore` and `/api/trash/list` provide the interfaces

### Agent Restart & Auto-Update

- **Online restart**: `/api/agent/restart` is a two-phase restart (spawn helper → wait for the old process to exit → start the new process)
- **Auto-update**: `/api/agent/update` runs `npm install -g ai-helper-agent@latest` and restarts automatically (90s timeout protection)
- **Update cooldown**: repeated restart / update within 10 seconds is blocked to prevent accidental concurrency
- **Failure fallback**: a failed update does not roll back the old process; it returns manual-install instructions

---

## Next Steps

- See all available tools → **[Built-in Tools Reference](Built-in-Tools-EN)**
- Learn about the local Agent and knowledge base → **[Agent Service](Agent-Service-EN)**
- Tune reasoning / reflection / chat parameters → **[Configuration](Configuration-EN)**
