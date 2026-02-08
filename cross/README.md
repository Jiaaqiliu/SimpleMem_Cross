# SimpleMem-Cross: Cross-Conversation Memory Extension

**SimpleMem-Cross** extends [SimpleMem](https://github.com/your-org/SimpleMem) with persistent cross-conversation memory capabilities. Agents can recall context, decisions, and observations from previous sessions — enabling continuity across conversations without manual context re-injection.

The original SimpleMem code is preserved byte-identical. All new functionality resides in the `cross/` package, using composition (not modification) to wrap the existing pipeline.

---

## Architecture

```
            Agent Frameworks (Claude Code / Cursor / custom)
                               |
            +------------------+------------------+
            |                                     |
   Hook/Lifecycle Adapter                  HTTP/MCP API (FastAPI)
 (SessionStart/ToolUse/End)              (start/end/events/search)
            |                                     |
            +------------------+------------------+
                               |
                      CrossMemOrchestrator
                               |
     +-------------------------+--------------------------+
     |                         |                          |
Session Manager (SQLite)   Context Injector          Consolidation Worker
(sessions/events/summ)     (budgeted bundle)         (merge/decay/prune)
     |                         |                          |
     +-------------+-----------+                          |
                   |                                      |
         Cross-Session Vector Store (LanceDB) <-----------+
                   |
     Reuses SimpleMem 3-stage pipeline (composition):
     MemoryBuilder -> HybridRetriever -> AnswerGenerator
```

**Key design decisions:**

- **Composition over modification** — Original SimpleMem is wrapped, never edited
- **SQLite for session timeline** — sessions, events, observations, summaries
- **LanceDB for vectors** — cross-session memory entries with provenance
- **Hook-based lifecycle** — `SessionStart → UserMessage/ToolUse → Stop → End`
- **Progressive disclosure** — token-budgeted context injection at session start
- **Provenance tracking** — every vector links back to its source evidence

---

## Quick Start

```python
import asyncio
from cross.orchestrator import create_orchestrator

async def main():
    # Create the orchestrator for your project
    orch = create_orchestrator(project="my-project")

    # Start a new session — cross-session context is injected automatically
    result = await orch.start_session(
        content_session_id="session-001",
        user_prompt="Continue building the REST API authentication",
    )
    memory_session_id = result["memory_session_id"]
    print(result["context"])  # Relevant context from previous sessions

    # Record events during the session
    await orch.record_message(memory_session_id, "User asked about JWT auth")
    await orch.record_tool_use(
        memory_session_id,
        tool_name="read_file",
        tool_input="auth/jwt.py",
        tool_output="class JWTHandler: ...",
    )
    await orch.record_message(memory_session_id, "Implemented token refresh logic", role="assistant")

    # Finalize — extracts observations, generates summary, stores memory entries
    report = await orch.stop_session(memory_session_id)
    print(f"Stored {report.entries_stored} memory entries, {report.observations_count} observations")

    # Cleanup
    await orch.end_session(memory_session_id)
    orch.close()

asyncio.run(main())
```

---

## Installation

SimpleMem-Cross uses the same dependencies as SimpleMem, plus standard library `sqlite3`:

```bash
pip install -r requirements.txt
```

No additional packages are required. LanceDB and Pydantic are already in the SimpleMem dependency tree.

---

## Module Reference

| Module | Lines | Description |
|--------|------:|-------------|
| `types.py` | 227 | Pydantic models — enums, records, ContextBundle, FinalizationReport, CrossMemoryEntry |
| `storage_sqlite.py` | 805 | SQLite backend — 6 tables (sessions, events, observations, summaries, links, consolidation_runs) |
| `storage_lancedb.py` | 542 | LanceDB vector store — semantic/keyword/structured search with provenance fields |
| `hooks.py` | 401 | Abstract `SessionHooks` with 5 async lifecycle methods, `DefaultHooks`, `NoOpHooks` |
| `collectors.py` | 413 | `RedactionFilter` (3-tier regex), thread-safe `EventCollector`, heuristic `ObservationExtractor` |
| `session_manager.py` | 755 | Full lifecycle orchestration — start/record/finalize/end with optional SimpleMem pipeline |
| `context_injector.py` | 385 | Token-budgeted `ContextBundle` builder and `ContextRenderer` for system prompts |
| `orchestrator.py` | 530 | Top-level facade `CrossMemOrchestrator` and `create_orchestrator()` factory |
| `api_http.py` | 556 | FastAPI router — 8 REST endpoints with Pydantic models and CORS |
| `api_mcp.py` | 620 | `MCPToolRegistry` — 8 MCP tool definitions with JSON Schema and async dispatch |
| `consolidation.py` | 390 | `ConsolidationWorker` — decay/merge/prune pipeline with configurable policy |

---

## API Reference

### CrossMemOrchestrator

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `start_session` | `content_session_id, user_prompt?` | `dict` with `memory_session_id`, `context`, `context_bundle` | Start a new session with context injection |
| `record_message` | `memory_session_id, content, role?` | `None` | Record a chat message event |
| `record_tool_use` | `memory_session_id, tool_name, tool_input, tool_output` | `None` | Record a tool invocation event |
| `stop_session` | `memory_session_id` | `FinalizationReport` | Finalize memory: extract observations, generate summary |
| `end_session` | `memory_session_id` | `None` | Mark session completed, cleanup |
| `search` | `query, top_k?` | `list[CrossMemoryEntry]` | Semantic search across all sessions |
| `get_context_for_prompt` | `user_prompt?` | `str` | Build and render context for system prompt |
| `get_stats` | — | `dict` | Storage statistics |
| `close` | — | `None` | Close SQLite connection |

### HTTP API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/cross/sessions/start` | Start a new cross-session |
| `POST` | `/cross/sessions/{id}/message` | Record a message event |
| `POST` | `/cross/sessions/{id}/tool-use` | Record a tool-use event |
| `POST` | `/cross/sessions/{id}/stop` | Finalize session memory |
| `POST` | `/cross/sessions/{id}/end` | End and cleanup session |
| `POST` | `/cross/search` | Search cross-session memories |
| `GET` | `/cross/stats` | Get memory system statistics |
| `GET` | `/cross/health` | Health check with uptime |

### MCP Tools

| Tool Name | Description |
|-----------|-------------|
| `cross_session_start` | Start a new cross-session memory session |
| `cross_session_message` | Record a user/assistant message |
| `cross_session_tool_use` | Record a tool invocation |
| `cross_session_stop` | Finalize and persist session memory |
| `cross_session_end` | End session and cleanup |
| `cross_session_search` | Search across all session memories |
| `cross_session_context` | Get context bundle for system prompt |
| `cross_session_stats` | Get memory system statistics |

---

## Configuration

### Default Paths

| Setting | Default | Description |
|---------|---------|-------------|
| SQLite DB | `~/.simplemem-cross/cross_memory.db` | Session metadata, events, observations |
| LanceDB | `~/.simplemem-cross/lancedb_cross` | Vector storage for memory entries |
| Max context tokens | `2000` | Token budget for context injection |

Override via constructor:

```python
orch = create_orchestrator(
    project="my-project",
    tenant_id="team-alpha",
    db_path="/custom/path/memory.db",
    lancedb_path="/custom/path/lancedb",
    max_context_tokens=3000,
)
```

### Multi-Tenant Support

Pass `tenant_id` to isolate memory across tenants. Each tenant's memories are stored and retrieved independently.

---

## HTTP Server

```python
from cross.api_http import create_app

app = create_app(project="my-project")

# Run with uvicorn
# uvicorn cross.api_http:app --host 0.0.0.0 --port 8000
```

Or mount the router on an existing FastAPI app:

```python
from cross.api_http import create_cross_router
from cross.orchestrator import create_orchestrator

orch = create_orchestrator(project="my-project")
router = create_cross_router(orch)
app.include_router(router, prefix="/cross")
```

---

## MCP Integration

```python
from cross.api_mcp import create_mcp_tools
from cross.orchestrator import create_orchestrator

orch = create_orchestrator(project="my-project")
tools = create_mcp_tools(orch)

# Get tool definitions for MCP server registration
definitions = tools.get_tool_definitions()

# Dispatch a tool call
result = await tools.call_tool("cross_session_start", {
    "tenant_id": "default",
    "content_session_id": "ses-1",
    "project": "my-project",
    "user_prompt": "Help me debug the auth module",
})
```

---

## Consolidation

The consolidation worker maintains memory quality over time:

```python
from cross.consolidation import ConsolidationWorker, ConsolidationPolicy

policy = ConsolidationPolicy(
    max_age_days=90,       # Decay entries older than 90 days
    decay_factor=0.9,      # Multiply importance by 0.9 per period
    merge_similarity_threshold=0.95,  # Merge near-duplicates
    min_importance=0.05,   # Prune below this threshold
)

worker = ConsolidationWorker(sqlite_storage, vector_store, policy)
result = worker.run(tenant_id="default")
print(f"Decayed: {result.decayed_count}, Merged: {result.merged_count}, Pruned: {result.pruned_count}")
```

---

## Testing

```bash
# Run all cross-session tests
pytest cross/tests/ -v

# Run specific test module
pytest cross/tests/test_types.py -v
pytest cross/tests/test_storage.py -v
pytest cross/tests/test_e2e.py -v
```

Tests use real SQLite (temp databases) and mock LanceDB. No external services, API keys, or GPU required.

---

## Constraints

1. **Original SimpleMem is byte-identical** — it's a published research paper; never modified
2. **All code in English** — no Chinese in code, comments, docstrings, or strings
3. **Python-only** — matches SimpleMem's tech stack
4. **Composition pattern** — SimpleMem is wrapped via duck typing, never subclassed or patched
