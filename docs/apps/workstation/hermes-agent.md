# Hermes Autonomous AI Agent Gateway

The **Hermes Agent Gateway** (`AppData\Local\hermes`) is a persistent, autonomous AI agent subsystem running as a background service on the Windows workstation. Powered by the Nous Hermes architecture, it provides an agentic runtime capable of long-horizon task execution, tool loop guardrails, context compression, persistent SQLite memory, and multi-skill dispatching.

---

## 1. System Architecture

```mermaid
graph TD
    subgraph HermesCore["Hermes Agent Subsystem (Windows Workstation)"]
        Gateway["Hermes Gateway Service (Process ID: 6248)<br/>Background Lifecycle & Heartbeat"]
        Kanban["Kanban Task Dispatcher (kanban.db)<br/>SQLite WAL Journaling & Inter-Process Locks"]
        ContextCompressor["Trajectory Compressor<br/>Threshold: 0.5 | Target: 0.2 Ratio"]
        Guardrails["Tool Loop Guardrails<br/>Failure Detection & Anti-Stall Engine"]
    end

    subgraph SkillRegistry["Extensible Skill Modules"]
        S_Dev["software-development"]
        S_DevOps["devops"]
        S_Auto["autonomous-ai-agents"]
        S_Research["research"]
        S_SmartHome["smart-home"]
        S_Prod["productivity & note-taking"]
    end

    subgraph Runtimes["Execution Runtimes & Backends"]
        LocalTerminal["Local Terminal & PowerShell Engine"]
        OllamaLocal["Local Ollama LLM (Port 11434)"]
        OpenCodeCloud["Opencode / Remote Inference"]
        MemoryStore["Persistent Vector & Session Memories"]
    end

    Gateway --> Kanban
    Kanban --> SkillRegistry
    Gateway --> Guardrails
    Gateway --> ContextCompressor
    SkillRegistry --> LocalTerminal
    SkillRegistry --> OllamaLocal
    SkillRegistry --> OpenCodeCloud
    Gateway --> MemoryStore
```

---

## 2. Core Capabilities & Subsystems

### 1. Kanban Task Dispatcher & SQLite WAL Database
Task management and agent scheduling are coordinated via `kanban.db` operating in high-concurrency **Write-Ahead Logging (WAL)** mode.
- Multiple threads and processes synchronize via file locks (`.dispatcher.lock`, `kanban.db.init.lock`).
- Tasks can be scheduled, paused, assigned to autonomous agent loops, and resumed seamlessly across workstation reboots.

### 2. Trajectory Compression Engine
Long-running agent workflows generate massive context traces that exceed model context windows. Hermes includes an automatic **Trajectory Compressor**:
- **Trigger Threshold**: Engages when context utilization reaches 50% (`threshold: 0.5`).
- **Target Ratio**: Compresses verbose outputs down to 20% of original tokens (`target_ratio: 0.2`).
- **Tail Protection**: Preserves the last 20 messages (`protect_last_n: 20`) to guarantee that immediate short-term memory and execution steps remain uncorrupted.

### 3. Tool Loop Guardrails & Anti-Stall Mechanics
To prevent endless loops or repetitive tool execution failures:
- **Warning Threshold**: Triggers warnings after 2 identical tool failures or 3 same-tool failures.
- **Hard Stop Trigger**: Forces a plan revision after 5 exact failures or 8 same-tool failures.
- **Idempotency Detection**: Flags tools executing without state progress.

---

## 3. Skill & Toolset Distribution

Hermes bundles a curated set of specialized skills in `AppData\Local\hermes\skills`:

| Skill Directory | Focus Area | Capabilities |
| :--- | :--- | :--- |
| **`autonomous-ai-agents`** | Subagent Orchestration | Spawning multi-agent teams, consensus voting, state delegation |
| **`software-development`** | Code Engineering | AST parsing, refactoring, test execution, syntax verification |
| **`devops`** | Infrastructure Automation | Container management, CI/CD configuration, shell scripts |
| **`research`** | Web & Deep Research | Fact verification, multi-source synthesis, structured reports |
| **`smart-home`** | IoT & Homelab Control | Home Assistant integration, local hardware API querying |
| **`productivity`** | Calendar & Notes | Markdown documentation, obsidian notes, task tracking |

---

## 4. Workstation Service Management

The Hermes gateway maintains a continuous heartbeat (`state/gateway.heartbeat`) and state tracking (`state/gateway_state.json`):

```bash
# Gateway status verification
python -m hermes_cli.main status

# Run agent in interactive CLI mode
python -m hermes_cli.main chat --skill software-development
```

Logs are continuously written and rotated in `AppData\Local\hermes\logs/`:
- `agent.log`: Agent thinking steps, tool invocations, and decisions.
- `gateway.log`: Lifecycle status, lock acquisitions, and inter-process signals.
- `errors.log`: Stack traces and unhandled exception diagnostics.
