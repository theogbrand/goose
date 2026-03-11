# Goose Core Architecture

> A deep walkthrough of every system and pipeline that makes up the end-to-end workflow, written so you can find the exact file to edit for any change.

---

## 1. Crate Map (what lives where)

```
goose/                          # Cargo workspace root
├── crates/
│   ├── goose/                  # Core library — ALL domain logic lives here
│   ├── goose-cli/              # Terminal REPL & headless mode (thin wrapper)
│   ├── goose-server/           # Axum HTTP server, SSE streaming (thin wrapper)
│   ├── goose-mcp/              # Built-in MCP server extensions (developer tools, memory, etc.)
│   ├── goose-acp/              # ACP (Agent Communication Protocol) support
│   └── goose-test-support/     # Test fixtures and helpers
├── ui/                         # Electron/Tauri desktop frontend
└── services/                   # Auxiliary services
```

**Key insight:** `crates/goose/` is the monolith. The CLI and server crates are ~thin shells that wire up user I/O and call into `goose::agents::Agent`.

---

## 2. The Core Reply Loop (the heart of everything)

The single most important pipeline in the codebase. Every user interaction flows through it.

### Entry points

| Surface | File | How it calls the agent |
|---------|------|----------------------|
| **Desktop/Web** | `goose-server/src/routes/reply.rs` | HTTP POST `/reply` → `agent.reply()` → SSE stream of `MessageEvent` |
| **CLI** | `goose-cli/src/session/mod.rs` | REPL loop → `agent.reply()` → terminal output |

### The `Agent::reply()` pipeline

**File:** `crates/goose/src/agents/agent.rs` (line ~873)

```
User message arrives
        │
        ▼
┌─── reply() ───────────────────────────────────────────────────┐
│ 1. Handle elicitation responses (ActionRequired messages)     │
│ 2. Execute slash commands (/compact, /clear, etc.)            │
│ 3. Save user message to SessionManager                        │
│ 4. Load full conversation from session                        │
│ 5. Auto-compact if context exceeds threshold                  │
│    └── compact_messages() in context_mgmt/mod.rs              │
│ 6. Call reply_internal()                                      │
└───────────────────────────────────────────────────────────────┘
        │
        ▼
┌─── reply_internal() ─────────────────────────────────────────┐
│ 1. prepare_reply_context()                                    │
│    ├── fix_conversation() — enforces user/assistant           │
│    │   alternation, removes orphaned tool calls               │
│    │   (conversation/mod.rs)                                  │
│    ├── prepare_tools_and_prompt() — gathers all tools         │
│    │   from ExtensionManager + platform tools + frontend      │
│    │   tools, builds system prompt via PromptManager          │
│    └── Returns: ReplyContext { conversation, tools,           │
│        system_prompt, goose_mode, ... }                       │
│                                                               │
│ 2. AGENTIC LOOP (the main loop):                             │
│    while true {                                               │
│      a. inject_moim() — inject MCP resources into context     │
│      b. stream_response_from_provider() — call LLM           │
│      c. For each streamed response chunk:                     │
│         - Yield AgentEvent::Message (text chunks)             │
│         - If response contains tool calls:                    │
│           i.  categorize_tool_requests()                      │
│               → frontend_requests vs remaining_requests       │
│           ii. tool_inspection_manager.inspect_tools()          │
│               → security + permission + repetition checks     │
│           iii. handle_approved_and_denied_tools()             │
│               → dispatch approved tools via                   │
│                 extension_manager.dispatch_tool_call()         │
│           iv. handle_approval_tool_requests()                 │
│               → yield ActionRequired for tools needing        │
│                 user confirmation, wait on confirmation_rx    │
│           v.  Collect tool results, add to conversation       │
│           vi. Continue loop (LLM sees tool results)           │
│         - If no tool calls: break (final response)            │
│      d. Check max_turns, cancellation, final_output_tool     │
│    }                                                          │
└───────────────────────────────────────────────────────────────┘
```

**Files to edit for the loop:**
- `crates/goose/src/agents/agent.rs` — the full reply loop (lines ~873–1400+)
- `crates/goose/src/agents/tool_execution.rs` — tool dispatch, approval handling
- `crates/goose/src/agents/reply_parts.rs` — helper functions split from agent.rs

---

## 3. Message & Conversation Model

**File:** `crates/goose/src/conversation/message.rs`

```rust
struct Message {
    role: Role,                    // User or Assistant
    created: i64,                  // Timestamp
    content: Vec<MessageContent>,  // Multi-part content
    metadata: MessageMetadata,     // Visibility flags (agent_visible, user_visible)
    id: Option<String>,
}

enum MessageContent {
    Text(TextContent),
    Image(ImageContent),
    ToolRequest(ToolRequest),      // Assistant asks to call a tool
    ToolResponse(ToolResponse),    // User message containing tool result
    ToolConfirmationRequest(..),   // Permission prompt
    ActionRequired(..),            // Elicitation / confirmation UI
    Thinking(..),                  // Claude thinking blocks
    RedactedThinking(..),
    FrontendToolRequest(..),       // Tool executed by the UI, not backend
}
```

**File:** `crates/goose/src/conversation/mod.rs`

`Conversation` is a `Vec<Message>` wrapper with:
- `fix_conversation()` — auto-repairs malformed conversations before sending to LLM (merges consecutive same-role, removes orphaned tool calls, ensures user-first/user-last)
- `agent_visible_messages()` / `user_visible_messages()` — visibility filtering
- `push()` — deduplicates by message ID, coalesces streaming text

---

## 4. Provider System (LLM Integration)

### Architecture

```
Provider trait (base.rs)
    ├── stream()        — primary: returns MessageStream (streaming chunks)
    ├── complete()      — collects stream into single (Message, ProviderUsage)
    ├── complete_fast() — tries fast model, falls back to regular
    └── generate_session_name() — auto-names sessions
```

**File:** `crates/goose/src/providers/base.rs`

### Provider Registry

**File:** `crates/goose/src/providers/init.rs`

All providers are registered in `init_registry()`:
```
Anthropic, OpenAI, Google, Ollama, Databricks, Azure, Bedrock,
GCP VertexAI, OpenRouter, LiteLLM, Snowflake, XAI, Venice,
ClaudeCode, ChatGPTCodex, Codex, CursorAgent, LeadWorker, ...
```

`create()` / `create_with_named_model()` instantiate a provider from config.

### Adding a new provider
1. Create `crates/goose/src/providers/your_provider.rs`
2. Implement `Provider` trait + `ProviderDef` trait
3. Register in `init_registry()` in `init.rs`

### Model Config

**File:** `crates/goose/src/model.rs`

`ModelConfig` holds: model name, context limit, temperature, max_tokens, toolshim settings, fast model config, reasoning flag. Canonical model limits are looked up from `providers/canonical/`.

### Message Format Translation

**File:** `crates/goose/src/providers/formats/`

Each provider translates between Goose's `Message`/`MessageContent` and the provider's native API format (OpenAI chat format, Anthropic messages format, etc.)

---

## 5. Extension System (Tools via MCP)

### Architecture

```
Agent
  └── ExtensionManager (agents/extension_manager.rs)
        └── HashMap<name, Extension>
              └── McpClient (agents/mcp_client.rs)
                    └── rmcp crate (MCP protocol implementation)
```

**File:** `crates/goose/src/agents/extension_manager.rs`

`ExtensionManager` is the central hub:
- Starts MCP servers as child processes (stdio transport) or connects via HTTP (streamable HTTP transport)
- Caches tool lists
- Dispatches tool calls to the correct extension
- Handles resources (context injection)

### Extension Config

**File:** `crates/goose/src/agents/extension.rs`

```rust
enum ExtensionConfig {
    Sse { name, uri, envs, ... },           // HTTP/SSE MCP server
    Stdio { name, cmd, args, envs, ... },   // Subprocess MCP server
    Builtin { name, ... },                  // Compiled-in MCP server
    Frontend { tools, instructions, ... },   // UI-provided tools
}
```

### Built-in Extensions

**File:** `crates/goose-mcp/src/`

Ships as compiled-in MCP servers:
- **developer** — shell, file read/write, text editor, etc.
- **computercontroller** — screen capture, input automation
- **memory** — persistent memory across sessions
- **tutorial** — onboarding

### Tool Execution Flow

```
Agent receives ToolRequest from LLM
        │
        ▼
categorize_tool_requests()
  ├── Frontend tools → sent to UI via FrontendToolRequest
  └── Backend tools → tool_inspection_manager
        │
        ▼
inspect_tools() (tool_inspection.rs)
  ├── SecurityInspector — command injection detection
  ├── PermissionInspector — permission level checks
  └── RepetitionInspector — detects stuck loops
        │
        ▼
  ┌─────┴──────┐
  │  approved   │──→ dispatch_tool_call() → extension_manager
  │  needs_approval │──→ yield ActionRequired → wait for user
  │  denied     │──→ inject DECLINED_RESPONSE
  └─────────────┘
```

---

## 6. System Prompt Construction

**File:** `crates/goose/src/agents/prompt_manager.rs`

`PromptManager` builds the system prompt by:
1. Rendering `prompts/system.md` (Tera template) with:
   - Extension list + their instructions
   - GooseMode (Auto/Chat/SmartApprove)
   - Current date/time
   - Tool count warnings
2. Appending `system_prompt_extras` (indexed map of named sections)
3. Appending hints from `.goosehints` and `AGENTS.md` files in the working directory

**Prompt templates:** `crates/goose/src/prompts/` — `system.md`, `compaction.md`, `session_name.md`, `plan.md`, etc.

---

## 7. Session & Persistence

**File:** `crates/goose/src/session/session_manager.rs`

`SessionManager`:
- Stores sessions as JSON files on disk (in `~/.local/share/goose/sessions/`)
- Each session has: id, name, conversation, working_dir, extension_data, token metrics
- Operations: create, get, add_message, replace_conversation, update metadata

**Session flow:**
1. CLI/Server creates a session via `SessionManager`
2. Each `agent.reply()` call reads the conversation from session, appends messages, writes back
3. Extension state is persisted in `session.extension_data`

---

## 8. Context Management (Compaction)

**File:** `crates/goose/src/context_mgmt/mod.rs`

Two compaction mechanisms:
1. **Auto-compaction** — triggered when token count exceeds `GOOSE_AUTO_COMPACT_THRESHOLD` (default 80%) of context limit
2. **Manual compaction** — user runs `/compact`

`compact_messages()`:
- Summarizes the conversation using the LLM itself
- Replaces old messages with a summary message
- Preserves the last user message for continuity

`maybe_summarize_tool_pair()` — (currently disabled) summarizes old tool call/response pairs to save tokens.

---

## 9. GooseMode (Permission Modes)

**File:** `crates/goose/src/config/goose_mode.rs`

```
Auto        — tools run without asking (default)
Chat        — tools are skipped, only conversation
SmartApprove — tools checked against permission rules
```

This affects the tool execution pipeline in `reply_internal()`: in Chat mode all tools are skipped; in SmartApprove the `ToolInspectionManager` checks permission levels.

---

## 10. Server Layer

**File:** `crates/goose-server/src/`

Axum HTTP server with routes:
- `POST /reply` — main chat endpoint, returns SSE stream (`routes/reply.rs`)
- `POST /sessions` — session CRUD (`routes/session.rs`)
- `POST /extensions` — manage extensions (`routes/agent.rs`)
- `POST /confirmation` — tool permission responses (`routes/action_required.rs`)
- Various config, recipe, telemetry, and setup endpoints

**State:** `state.rs` — `AppState` holds `Arc<Agent>` per session, `SessionManager`, provider.

**SSE Protocol:** Server streams `MessageEvent` variants:
```
Message { message, token_state }
Notification { request_id, message }
ModelChange { model, mode }
UpdateConversation { conversation }
Finish { reason, token_state }
Ping
Error { error }
```

---

## 11. CLI Layer

**File:** `crates/goose-cli/src/session/mod.rs`

REPL loop:
1. Read user input via `rustyline` editor
2. Call `agent.reply(message, session_config, cancel_token)`
3. Stream `AgentEvent`s → format and print to terminal
4. Handle `ActionRequired` → prompt user for Y/N in terminal
5. Support non-interactive (piped input) and headless modes

**Builder:** `session/builder.rs` — constructs the session with provider, extensions, working directory.

---

## 12. Key Data Flow Diagram

```
User Input (CLI/Desktop/API)
    │
    ▼
goose-server POST /reply          OR    goose-cli REPL
    │                                       │
    └──────────── Agent::reply() ───────────┘
                      │
                      ├── SessionManager.add_message()
                      ├── fix_conversation()
                      ├── auto-compact if needed
                      │
                      ▼
              reply_internal()
                      │
           ┌──────────┴──────────┐
           │    AGENTIC LOOP     │
           │                     │
           │  PromptManager      │──→ system prompt
           │  ExtensionManager   │──→ tool list
           │         │           │
           │         ▼           │
           │  Provider.stream()  │──→ LLM API call
           │         │           │
           │         ▼           │
           │  Parse response     │
           │    ├── Text → yield │
           │    └── ToolRequest  │
           │         │           │
           │    inspect + dispatch│
           │    ExtensionManager │──→ MCP server
           │         │           │
           │    ToolResponse     │
           │    added to convo   │
           │         │           │
           │    ┌────┴────┐      │
           │    │ continue │      │
           │    └─────────┘      │
           └─────────────────────┘
                      │
                      ▼
              AgentEvent stream
              (Message, Notification, Finish)
                      │
                      ▼
              SSE / Terminal output
```

---

## 13. Quick Reference: Where to Edit for Common Changes

| Want to change... | Edit this file |
|---|---|
| How the LLM is called | `providers/base.rs` (trait), `providers/<name>.rs` (impl) |
| System prompt | `prompts/system.md` + `agents/prompt_manager.rs` |
| Tool dispatch/execution | `agents/agent.rs` (dispatch_tool_call), `agents/extension_manager.rs` |
| Permission/approval flow | `agents/tool_execution.rs`, `tool_inspection.rs`, `permission/` |
| Message format/types | `conversation/message.rs` |
| Conversation repair | `conversation/mod.rs` (fix_conversation) |
| Context compaction | `context_mgmt/mod.rs` |
| Add a new provider | `providers/<name>.rs` + register in `providers/init.rs` |
| Add a new MCP extension | `crates/goose-mcp/src/<name>/` |
| Add a new tool to an extension | The MCP server's tool handler |
| Session persistence | `session/session_manager.rs` |
| Server API endpoints | `goose-server/src/routes/` |
| CLI REPL behavior | `goose-cli/src/session/mod.rs` |
| Extension config format | `agents/extension.rs` (ExtensionConfig enum) |
| Slash commands | `slash_commands.rs`, `agents/execute_commands.rs` |
| GooseMode behavior | `config/goose_mode.rs`, checked in agent.rs reply loop |
