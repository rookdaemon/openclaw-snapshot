# OpenClaw Agent Runtime Capability Inventory

**Purpose**: Structured inventory of OpenClaw agent-facing capabilities for daemon-engine substrate equivalence analysis.

**Last Updated**: 2026-02-03

---

## 1. Session Management

### Capability: Session Store & Caching

**Location**: `src/config/sessions/store.ts`

**Description**: Session store cache management with TTL support. Loads and saves SessionEntry objects to disk with in-memory caching to reduce file I/O.

**Agent-visible**: No (infrastructure)

**Notes**: 
- Uses TTL-based caching to avoid repeated disk reads
- Session entries stored as JSON files
- Handles session metadata (sessionId, token usage, model, auth, chat type, delivery context, origin)

---

### Capability: Session Metadata Types

**Location**: `src/config/sessions/types.ts`

**Description**: Core `SessionEntry` type defining session metadata structure including token usage, model selection, authentication profiles, chat type, delivery context, and origin tracking.

**Agent-visible**: No (data structure)

**Notes**: Foundation type used throughout session management system

---

### Capability: Session Lifecycle Management

**Location**: `src/agents/pi-embedded-runner/session-manager-init.ts`, `src/agents/pi-embedded-runner/session-manager-cache.ts`

**Description**: Initializes and caches SessionManager instances for pi-coding-agent. Manages session lifecycle including creation (new UUID), reset triggers, compaction on overflow, and persistence.

**Agent-visible**: No (infrastructure)

**Notes**:
- SessionManager cache has 45-second TTL
- Prevents repeated disk reads during active sessions
- Integrates with pi-coding-agent's file state management

---

### Capability: Session History Management

**Location**: `src/agents/pi-embedded-runner/history.ts`

**Description**: Limits conversation history to recent turns. Supports per-DM limits and strips thread suffixes for cleaner context.

**Agent-visible**: Partially (history affects agent context)

**Notes**: Optimizes token usage by limiting context window size

---

### Capability: Session Transcript Storage

**Location**: `src/config/sessions/transcript.ts`, `src/config/sessions/paths.ts`

**Description**: Session transcript file management using JSONL format. Handles path resolution for session storage on disk.

**Agent-visible**: No (infrastructure)

**Notes**: Transcripts stored as append-only JSONL files for durability

---

### Capability: Session Transcript Repair

**Location**: `src/agents/session-transcript-repair.ts`

**Description**: Repairs broken session transcripts by synthesizing missing tool results to maintain conversation continuity.

**Agent-visible**: No (error recovery)

**Notes**: Ensures transcripts remain valid for session restoration

---

### Capability: Session Write Lock

**Location**: `src/agents/session-write-lock.ts`

**Description**: Prevents concurrent session writes to avoid data corruption.

**Agent-visible**: No (concurrency control)

**Notes**: Critical for multi-threaded/multi-process safety

---

### Capability: Session Tools

**Location**: `src/agents/tools/sessions-list-tool.ts`, `src/agents/tools/sessions-send-tool.ts`, `src/agents/tools/sessions-history-tool.ts`, `src/agents/tools/sessions-spawn-tool.ts`, `src/agents/tools/session-status-tool.ts`

**Description**: Agent-facing tools for session introspection and control:
- **sessions_list**: Lists sessions with filtering (kind, active time, message preview)
- **sessions_send**: Sends messages to other sessions
- **sessions_history**: Reads session history/transcript
- **sessions_spawn**: Spawns child sessions with parent tracking
- **session_status**: Returns current session status

**Agent-visible**: Yes (primary session control interface)

**Notes**: Enables multi-agent orchestration and session awareness

---

### Capability: Session API Methods

**Location**: `src/gateway/server-methods/sessions.ts`

**Description**: REST API handlers for session operations: session.list, patch, delete, reset, compact, etc.

**Agent-visible**: No (gateway HTTP API)

**Notes**: Used by web UI and external tools, not directly by agents

---

### Capability: Session Reset System

**Location**: `src/config/sessions/reset.ts`, `src/auto-reply/reply/session.ts`

**Description**: Session reset policies and triggers. Handles session initialization during message handling, creates/loads sessions, and manages reset lifecycle.

**Agent-visible**: No (automatic behavior)

**Notes**: Resets triggered by policy rules (timeout, explicit user command, etc.)

---

## 2. Tool System

### Capability: Tool Definition & Registration

**Location**: `src/agents/pi-tools.ts`, `src/agents/pi-tools.types.ts`, `src/agents/openclaw-tools.ts`

**Description**: Main tool builder that integrates all tool types. Creates OpenClaw-specific tools and defines the `AnyAgentTool` type system.

**Agent-visible**: No (tool infrastructure)

**Notes**: Central registry for all agent-accessible tools

---

### Capability: Tool Execution & Routing

**Location**: `src/agents/pi-embedded-subscribe.handlers.tools.ts`, `src/agents/pi-tools.before-tool-call.ts`, `src/agents/pi-tools.abort.ts`

**Description**: Tool execution lifecycle management including start/end hooks, pre-execution validation, and tool cancellation/abort signals.

**Agent-visible**: No (execution framework)

**Notes**: Handles tool call tracking, timing, and error recovery

---

### Capability: Tool Policy System

**Location**: `src/agents/tool-policy.ts`, `src/agents/pi-tools.policy.ts`, `src/agents/tool-policy.conformance.ts`, `src/agents/sandbox/tool-policy.ts`

**Description**: Tool access control via allowlists/blocklists, tool groups, and profiles. Supports pattern matching, tool naming normalization (bash→exec, apply-patch→apply_patch), and sandbox-specific policies.

**Agent-visible**: No (access control)

**Notes**: 
- Predefined profiles: minimal, coding, messaging, full
- Tool groups: memory, web, fs, runtime, sessions, ui, automation, messaging, nodes
- Enforces security boundaries

---

### Capability: Tool Schema & Parameters

**Location**: `src/agents/pi-tools.read.ts`, `src/agents/pi-tools.schema.ts`, `src/agents/tools/common.ts`

**Description**: Schema normalization, Claude compatibility patching, Gemini cleaning, and parameter parsing utilities (string, number, array, JSON).

**Agent-visible**: No (schema layer)

**Notes**: Ensures cross-provider compatibility for tool definitions

---

### Capability: Coding & Workspace Tools

**Location**: Various files in `src/agents/tools/` and `src/agents/bash-tools.*.ts`

**Description**: File system and execution tools:
- **read**: File reading (from pi-coding-agent)
- **write**: File writing (from pi-coding-agent)
- **edit**: File editing (from pi-coding-agent)
- **exec**: Bash command execution
- **process**: Process management
- **apply_patch**: Apply patches to files

**Agent-visible**: Yes (primary coding interface)

**Notes**: Core tools for code modification and execution

---

### Capability: Web & Search Tools

**Location**: `src/agents/tools/web-search.ts`, `src/agents/tools/web-fetch.ts`

**Description**: 
- **web_search**: Web search capability
- **web_fetch**: HTTP fetch/scraping

**Agent-visible**: Yes

**Notes**: Enable agent access to web information

---

### Capability: UI & Interaction Tools

**Location**: `src/agents/tools/browser-tool.ts`, `src/agents/tools/canvas-tool.ts`, `src/agents/tools/image-tool.ts`, `src/agents/tools/tts-tool.ts`

**Description**:
- **browser**: Browser automation (Playwright-based)
- **canvas**: Canvas drawing/visualization
- **image**: Image generation/manipulation
- **tts**: Text-to-speech

**Agent-visible**: Yes

**Notes**: Rich multimedia capabilities for agent interaction

---

### Capability: Messaging & Automation Tools

**Location**: `src/agents/tools/message-tool.ts`, `src/agents/tools/cron-tool.ts`, `src/agents/tools/gateway-tool.ts`

**Description**:
- **message**: Send messages to channels
- **cron**: Schedule tasks
- **gateway**: Gateway/infrastructure access

**Agent-visible**: Yes

**Notes**: Enable agents to communicate and schedule tasks

---

### Capability: Memory & Knowledge Tools

**Location**: `src/agents/tools/memory-tool.ts`

**Description**:
- **memory_search**: Search agent memory
- **memory_get**: Retrieve memory items

**Agent-visible**: Yes

**Notes**: Long-term memory storage and retrieval

---

### Capability: Infrastructure Tools

**Location**: `src/agents/tools/nodes-tool.ts`, `src/agents/tools/agents-list-tool.ts`

**Description**:
- **nodes**: Node/device management
- **agents_list**: List available agents

**Agent-visible**: Yes

**Notes**: Infrastructure introspection and control

---

## 3. Webhooks & Inbound

### Capability: Gateway Webhook Endpoints

**Location**: `src/gateway/server-http.ts`

**Description**: Main HTTP request dispatcher with webhook handler factory (`createHooksRequestHandler()`). Routes incoming POST requests to `/hooks` endpoint with token authentication. Supports `/hooks/wake` and `/hooks/agent` endpoints.

**Agent-visible**: No (gateway infrastructure)

**Notes**:
- Bearer token or `X-OpenClaw-Token` header authentication
- 256KB default body size limit
- POST-only for security

---

### Capability: Webhook Configuration

**Location**: `src/gateway/hooks.ts`

**Description**: Webhook configuration loading and token extraction. Supports Authorization header, custom headers, and query params (deprecated).

**Agent-visible**: No (configuration)

**Notes**: `resolveHooksConfig()`, `extractHookToken()`, `readJsonBody()` utilities

---

### Capability: Webhook Dispatchers

**Location**: `src/gateway/server/hooks.ts`

**Description**: Gateway-specific webhook dispatcher that integrates hooks with cron jobs. Routes to `dispatchWakeHook()` and `dispatchAgentHook()` functions to create isolated agent turns from webhook payloads.

**Agent-visible**: No (routing layer)

**Notes**: Async processing to prevent webhook timeout

---

### Capability: Webhook Security Validation

**Location**: `extensions/voice-call/src/webhook-security.ts`, `src/line/webhook.ts`, `src/telegram/webhook.ts`

**Description**: Platform-specific webhook signature validation:
- **Twilio**: HMAC-SHA1 validation with timing-safe comparison
- **LINE**: `X-Line-Signature` header verification
- **Telegram**: Secret token validation via grammy library

**Agent-visible**: No (security layer)

**Notes**: Includes proxy header handling for ngrok/Tailscale deployments

---

### Capability: Inbound Message Routing

**Location**: `src/routing/resolve-route.ts`

**Description**: Channel/peer to agent routing. Binds channels, peers (DM/group), and accounts to agents using precedence-based matching.

**Agent-visible**: No (routing infrastructure)

**Notes**: Generates session keys based on routing context

---

### Capability: Plugin HTTP Routes

**Location**: `src/gateway/server/plugins-http.ts`

**Description**: Plugin HTTP route registry. Routes requests to registered plugin paths and handlers with error handling.

**Agent-visible**: No (extension mechanism)

**Notes**: Enables plugins to expose custom HTTP endpoints

---

## 4. Channel Routing

### Capability: Channel Registry

**Location**: `src/channels/registry.ts`

**Description**: Defines 7 core messaging channels: Telegram, WhatsApp, Discord, Google Chat, Slack, Signal, iMessage. Extension channels supported via plugin system (Matrix, MS Teams, Twitch, Zalo, BlueBubbles, NextCloud Talk, Line, etc.).

**Agent-visible**: No (channel definitions)

**Notes**: Central registry for all supported messaging platforms

---

### Capability: Channel Routing Resolution

**Location**: `src/routing/resolve-route.ts`

**Description**: Resolves which agent/session handles messages based on matching priority:
1. Peer binding (direct message from specific user)
2. Parent peer binding (thread inheritance)
3. Guild binding (Discord guild-specific)
4. Team binding (MS Teams)
5. Account binding (channel account level)
6. Wildcard binding (any account on channel)
7. Default (main agent fallback)

**Agent-visible**: No (routing logic)

**Notes**: 
- Type: `ResolveAgentRouteInput` → `ResolvedAgentRoute`
- Supports DM scoping: main | per-peer | per-channel-peer | per-account-channel-peer
- Supports cross-provider identity linking

---

### Capability: Outbound Delivery Pipeline

**Location**: `src/infra/outbound/deliver.ts`

**Description**: Message delivery pipeline: Message → Channel Adapter → Chunking → Send Primitive → Delivery Result

**Agent-visible**: No (delivery infrastructure)

**Notes**: Coordinates channel-agnostic message delivery

---

### Capability: Channel Outbound Adapters

**Location**: `src/channels/plugins/outbound/`

**Description**: Channel-specific delivery implementations with capabilities:
- **Discord**: Direct delivery, 2000 char limit, polls (10 options max)
- **Telegram**: Direct delivery, HTML markup chunking, 4000 char limit
- **Slack**: Direct delivery, 4000 char limit, thread support
- **WhatsApp**: Web-based delivery
- **Signal**: Direct delivery, text styling support
- **iMessage**: Direct delivery

**Agent-visible**: No (channel adapters)

**Notes**: Each adapter implements `ChannelOutboundAdapter` interface

---

### Capability: Channel Send Primitives

**Location**: `src/telegram/send.ts`, `src/discord/send.outbound.ts`, `src/slack/send.ts`, `src/signal/send.ts`, `src/web/outbound.ts`, `src/imessage/send.ts`

**Description**: Low-level channel-specific message sending functions. Direct integration with platform APIs (Telegram Bot API, Discord API, Slack Socket Mode, signal-cli, etc.).

**Agent-visible**: No (platform integration)

**Notes**: Handle platform-specific message formatting, media uploads, error handling

---

### Capability: Channel Plugin System

**Location**: `src/channels/plugins/types.plugin.ts`, `src/channels/plugins/load.ts`

**Description**: Channel plugin architecture with adapters for:
- Setup adapter (account onboarding)
- Config adapter (account management)
- Security adapter (permission checks)
- Outbound adapter (message sending)
- Messaging adapter (target resolution)
- Threading adapter (reply modes: off/first/all)
- Directory adapter (user/group lookup)
- Status adapter (health checks)

**Agent-visible**: No (extension framework)

**Notes**: Lazy loading to keep imports lightweight

---

### Capability: Delivery Modes

**Location**: Throughout channel adapters

**Description**: Three delivery modes:
1. **Direct**: Sends directly via channel API (Discord, Telegram, Slack, Signal)
2. **Gateway**: Routes through OpenClaw HTTP gateway
3. **Hybrid**: Supports both modes depending on context

**Agent-visible**: No (delivery strategy)

**Notes**: Mode selection affects latency and deployment architecture

---

## 5. Heartbeat System

### Capability: Heartbeat Scheduling & Execution

**Location**: `src/infra/heartbeat-runner.ts`

**Description**: Main heartbeat scheduling and execution engine (~600+ lines). Checks active hours, queue availability, config updates. Skips heartbeat if `HEARTBEAT.md` is effectively empty. Retries on queue busy. Coalesces multiple requests (250ms default).

**Agent-visible**: Partially (agent receives heartbeat prompts)

**Notes**:
- Default interval: 30m (1h for Anthropic OAuth)
- Per-agent heartbeat overrides possible
- Customizable prompts and delivery targets
- `activeHours` timezone-aware scheduling

---

### Capability: Heartbeat Event System

**Location**: `src/infra/heartbeat-events.ts`

**Description**: Event emission and listener management for heartbeat status. Enables observability of heartbeat execution.

**Agent-visible**: No (observability)

**Notes**: Used for monitoring and debugging heartbeat behavior

---

### Capability: Heartbeat Visibility Controls

**Location**: `src/infra/heartbeat-visibility.ts`

**Description**: Multi-layer visibility controls with 3-tier precedence:
1. Per-account settings (highest precedence)
2. Per-channel settings
3. Global channel defaults

Each layer has: `showOk`, `showAlerts`, `useIndicator`

**Agent-visible**: No (presentation layer)

**Notes**: Controls which heartbeat responses are shown to users

---

### Capability: Heartbeat Wake Triggering

**Location**: `src/infra/heartbeat-wake.ts`

**Description**: On-demand heartbeat triggering and wake handler coordination. Allows manual heartbeat invocation.

**Agent-visible**: No (trigger mechanism)

**Notes**: Used by `/hooks/wake` endpoint and manual triggers

---

### Capability: Heartbeat Response Handling

**Location**: `src/auto-reply/heartbeat.ts`

**Description**: Token stripping (`HEARTBEAT_OK`), prompt resolution, empty content detection. Ack suppression if content ≤ `ackMaxChars` (default 300). Strips token, logs, drops if only OK.

**Agent-visible**: Partially (agent can send HEARTBEAT_OK token)

**Notes**: Agents use `HEARTBEAT_OK` token to signal "all good, no action needed"

---

### Capability: Health & Status Endpoints

**Location**: `src/gateway/server-methods/health.ts`

**Description**: 
- `/health` endpoint: cached with `HEALTH_REFRESH_INTERVAL_MS`
- `/status` endpoint: real-time summary via `getStatusSummary()`
- Separate reasoning delivery option (`includeReasoning`)

**Agent-visible**: No (HTTP API)

**Notes**: Used for external monitoring and health checks

---

## 6. Workspace Model

### Capability: Workspace File Structure

**Location**: `src/agents/workspace.ts`

**Description**: Default workspace structure with bootstrap files:
- `AGENTS.md` - Agent definitions
- `SOUL.md` - Soul/identity configuration
- `TOOLS.md` - Tool definitions
- `IDENTITY.md` - Identity settings
- `USER.md` - User context
- `HEARTBEAT.md` - Heartbeat configuration
- `BOOTSTRAP.md` - Initial bootstrap content
- `MEMORY.md` or `memory.md` - Session memory (optional)

Default location: `~/.openclaw/workspace` (or `~/.openclaw/workspace-{PROFILE}` if `OPENCLAW_PROFILE` set)

**Agent-visible**: Yes (workspace files form agent context)

**Notes**: These files define agent behavior, identity, and capabilities

---

### Capability: Workspace Loading & Initialization

**Location**: `src/agents/workspace.ts`

**Description**: 
- `ensureAgentWorkspace()`: Creates workspace directory and bootstrap files from templates
- `loadWorkspaceBootstrapFiles()`: Loads all bootstrap files from disk
- `filterBootstrapFilesForSession()`: Filters files based on session type (main vs. subagent)

**Agent-visible**: No (loading infrastructure)

**Notes**: Templates stored in `docs/reference/templates/` with frontmatter stripping support

---

### Capability: Bootstrap Context Building

**Location**: `src/agents/bootstrap-files.ts`, `src/agents/pi-embedded-helpers/bootstrap.ts`

**Description**: Resolves bootstrap context for runs:

```
resolveBootstrapContextForRun({
  workspaceDir,
  config,
  sessionKey,
  sessionId,
  agentId
}) → { bootstrapFiles, contextFiles }
```

Process:
1. Load from disk
2. Filter by session type
3. Apply hook customizations
4. Convert to `EmbeddedContextFile[]` with truncation

**Agent-visible**: Yes (becomes agent's system context)

**Notes**:
- Default max: 20,000 characters per file (configurable via `config.agents.defaults.bootstrapMaxChars`)
- Truncation strategy: Keep 70% head + 20% tail, insert truncation marker
- Missing files show `[MISSING]` indicator

---

### Capability: Sandbox Workspace Context

**Location**: `src/agents/sandbox/context.ts`

**Description**: Creates isolated workspace per session with workspace access modes:
- `"rw"`: Read/write (uses agent workspace directly)
- `"ro"`: Read-only (creates sandbox copy, syncs skills)
- `"none"`: No workspace access

**Agent-visible**: Partially (affects workspace availability)

**Notes**: 
- Scope options: session, agent, shared
- Workspace syncing via `syncSkillsToWorkspace()`
- Seeds sandbox with bootstrap files from agent workspace

---

### Capability: Working Directory Management

**Location**: `src/agents/sandbox/context.ts`, `src/agents/sandbox/config.ts`

**Description**: Directory routing based on workspace access mode:
```
workspaceDir = cfg.workspaceAccess === "rw" 
  ? agentWorkspaceDir          // Direct agent workspace
  : sandboxWorkspaceDir        // Isolated sandbox copy
```

Working directory injected into system prompt:
```
Your working directory is: {params.workspaceDir}
```

**Agent-visible**: Yes (agent sees working directory)

**Notes**: Used in CLI runners, PI embedded agents, system prompt parameterization

---

### Capability: Workspace Template System

**Location**: `src/agents/workspace-templates.ts`

**Description**: Template resolution system with frontmatter stripping. Fallback resolution through package root detection. Loads templates from `docs/reference/templates/`.

**Agent-visible**: No (template infrastructure)

**Notes**: Enables customization of default workspace files

---

## 7. Gateway Control

### Capability: Gateway Restart Mechanisms

**Location**: `src/infra/restart.ts`

**Description**: Core restart infrastructure:
- `scheduleGatewaySigusr1Restart()`: Schedules graceful restart via SIGUSR1 signal
- `triggerOpenClawRestart()`: Platform-specific restart (systemd on Linux, launchctl on macOS)
- SIGUSR1 authorization system with time-based expiration to prevent abuse
- Support for external restart commands via `commands.restart` config

**Agent-visible**: Yes (via gateway tool)

**Notes**: Graceful restart ensures no message loss during updates

---

### Capability: Hot Reload & Restart Handlers

**Location**: `src/gateway/server-reload-handlers.ts`

**Description**: Hot reload support for compatible config changes (hooks, channels, cron). Requests gateway restart when incompatible config changes are detected. Emits SIGUSR1 signal to trigger graceful restart.

**Agent-visible**: No (automatic behavior)

**Notes**: Minimizes downtime for configuration updates

---

### Capability: Configuration Control Methods

**Location**: `src/gateway/server-methods/config.ts`

**Description**: Config control RPC methods:
- `config.get`: Read current configuration with base hash for conflict detection
- `config.set`: Replace entire config with validation
- `config.patch`: Apply JSON merge patches to config
- `config.apply`: Full config replacement with legacy migration support
- `config.schema`: Get runtime schema with plugin/channel configuration specs

**Agent-visible**: Yes (via gateway tool)

**Notes**: All operations track base hash to prevent concurrent modification conflicts

---

### Capability: Dynamic Config Reloading

**Location**: `src/gateway/config-reload.ts`

**Description**: File watcher monitors config changes. Determines if restart vs hot reload is needed. Rules for hot-reloadable sections (hooks, channels, cron, heartbeat, browser). Hybrid mode supports both hot reload and restart depending on changes.

**Agent-visible**: No (automatic behavior)

**Notes**: Reduces need for manual gateway restarts

---

### Capability: Self-Update System

**Location**: `src/gateway/server-methods/update.ts`, `src/infra/update-runner.ts`

**Description**: 
- `update.run` RPC handler: Execute full system update with progress tracking
- Update runner: Detects package manager (git, pnpm, bun, npm), executes update steps, tracks before/after versions and SHAs, captures stdout/stderr tails for debugging

**Agent-visible**: Yes (via gateway tool)

**Notes**: Supports timeout and restart delay configuration

---

### Capability: Graceful Shutdown Handler

**Location**: `src/gateway/server-close.ts`

**Description**: Coordinated cleanup of all subsystems (channels, hooks, cron, browser, plugins). WebSocket connection closure with service restart message. HTTP server graceful shutdown. Broadcast shutdown event with restart expectation time.

**Agent-visible**: No (shutdown logic)

**Notes**: Ensures clean state transitions during restarts

---

### Capability: Restart Sentinel System

**Location**: `src/gateway/server-restart-sentinel.ts`, `src/infra/restart-sentinel.ts`

**Description**: Post-restart recovery system. Routes restart sentinel message to appropriate channel/session. Preserves delivery context across restarts. Handles thread/topic IDs for proper message threading. Writes restart metadata (config-apply, update, restart kind) to sentinel file.

**Agent-visible**: No (recovery mechanism)

**Notes**: Used for post-restart reporting back to users with status and stats

---

### Capability: Gateway Server Initialization

**Location**: `src/gateway/server.impl.ts`

**Description**: Server initialization and lifecycle management. Initializes all gateway subsystems: config reloader, channels, cron, heartbeat runner, Gmail watcher, browser control, diagnostics, update checks.

**Agent-visible**: No (startup logic)

**Notes**: Coordinates all gateway components into a cohesive system

---

## 8. Skills System

### Capability: Skill Type Definitions

**Location**: `src/agents/skills/types.ts`

**Description**: Type definitions for skills system:
- `SkillEntry`: Skill + frontmatter + metadata
- `SkillSnapshot`: Serialized skills for runs
- `OpenClawSkillMetadata`: Installation specs, requirements, emoji
- `SkillCommandSpec`: Commands exposed by skills

**Agent-visible**: No (type system)

**Notes**: Foundation for skill representation and execution

---

### Capability: Skill Discovery & Loading

**Location**: `src/agents/skills/workspace.ts`

**Description**: Skill loading and processing functions:
- `loadWorkspaceSkillEntries()`: Discovers skills from multiple directories
- `buildWorkspaceSkillSnapshot()`: Creates serialized snapshot for runs
- `buildWorkspaceSkillsPrompt()`: Formats skills for LLM context
- `buildWorkspaceSkillCommandSpecs()`: Generates executable commands
- `syncSkillsToWorkspace()`: Copies skills between workspaces

**Agent-visible**: Yes (skills appear in agent context)

**Notes**: Skills loaded from multiple directories with precedence order

---

### Capability: Skill Directory Structure

**Location**: `src/agents/skills/workspace.ts`

**Description**: Skills loaded from (precedence order):
1. `extraDirs` (config-specified)
2. Plugin directories
3. `~/.openclaw/skills/` (managed)
4. `workspace/skills/` (workspace-specific)
5. Bundled skills (openclaw package)

**Agent-visible**: No (loading order)

**Notes**: Later directories override earlier ones for same skill name

---

### Capability: Skill Frontmatter Parsing

**Location**: `src/agents/skills/frontmatter.ts`

**Description**: Skill metadata parsing:
- `parseFrontmatter()`: Extracts YAML/JSON5 from skill files
- `resolveOpenClawMetadata()`: Parses installation specs, requirements
- `resolveSkillInvocationPolicy()`: User/model invocation settings

**Agent-visible**: No (parsing layer)

**Notes**: Frontmatter defines skill capabilities and constraints

---

### Capability: Skill Eligibility Filtering

**Location**: `src/agents/skills/config.ts`

**Description**: Skill filtering and platform handling:
- `shouldIncludeSkill()`: Filters by OS, binary requirements, config
- `resolveConfigPath()`: Config value lookups
- `resolveRuntimePlatform()`: Platform detection

**Agent-visible**: No (filtering logic)

**Notes**: Ensures only compatible skills are loaded

---

### Capability: Skill File Format (SKILL.md)

**Location**: Skills stored as `SKILL.md` files

**Description**: Skills use markdown format with YAML/JSON5 frontmatter:

```yaml
---
name: weather
description: Get current weather
homepage: https://example.com
metadata: { "openclaw": { "emoji": "🌤️", "requires": { "bins": ["curl"] } } }
user-invocable: true
disable-model-invocation: false
command-tool: tool_name
command-arg-mode: raw
---

# Documentation + bash examples
```

**Agent-visible**: Yes (skills appear in agent system prompt)

**Notes**: Markdown body contains documentation and executable bash examples

---

### Capability: Skill Command Execution

**Location**: `src/agents/skills/workspace.ts`

**Description**: Command handling:
- Commands normalized: `sanitizeSkillCommandName()` (alphanumeric + underscores, max 32 chars)
- De-duplication: `resolveUniqueSkillCommandName()` with numeric suffixes
- Tool dispatch: Optional `command-tool` routes to specific agent tools
- Filtering: Config/OS/binary checks prevent ineligible skills

**Agent-visible**: Yes (skills can be invoked by users or agents)

**Notes**: 
- `command-arg-mode`: raw | parsed
- `user-invocable`: Controls if users can directly invoke
- `disable-model-invocation`: Controls if agents can invoke

---

## Summary

This inventory documents 8 major capability areas of the OpenClaw agent runtime:

1. **Session Management** - 11 capabilities covering state, context, history, lifecycle
2. **Tool System** - 11 capabilities covering 24+ agent tools, routing, policies, parameters
3. **Webhooks & Inbound** - 6 capabilities covering endpoints, routing, authentication
4. **Channel Routing** - 8 capabilities covering 7+ channels, delivery pipeline, adapters
5. **Heartbeat System** - 6 capabilities covering scheduling, visibility, health checks
6. **Workspace Model** - 7 capabilities covering file structure, loading, context injection
7. **Gateway Control** - 8 capabilities covering restart, config, self-update, lifecycle
8. **Skills System** - 7 capabilities covering discovery, loading, execution conventions

**Key Observations for Daemon-Engine Equivalence:**

- Heavy reliance on file-based persistence (JSONL transcripts, JSON session store, markdown skills)
- Multi-layer configuration with hot reload support
- Platform-agnostic channel abstraction with plugin architecture
- Comprehensive tool policy system for security and capability control
- Workspace model supports isolated sandbox execution
- Graceful restart and self-update capabilities built-in
- Skills system provides extensibility without code changes

**Agent-Visible Capabilities**: Approximately 40% of capabilities are directly visible to agents through tools, system prompt injection, or behavioral effects. The remaining 60% are infrastructure, security, or delivery mechanisms.
