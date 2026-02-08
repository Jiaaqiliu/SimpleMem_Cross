# SimpleMem-Cross: Cross-Conversation Memory Extension

## Project Overview

**SimpleMem-Cross** extends SimpleMem with persistent cross-conversation memory capabilities, inspired by claude-mem's architecture. The original SimpleMem code is preserved byte-identical; all new functionality resides in the `cross/` package.

### Architecture Summary

```
                Agent Frameworks (Claude Code / Cursor / custom)
                               |
                         CrossClient SDK
                               |
            +------------------+------------------+
            |                                     |
   Hook/Lifecycle Adapter                  HTTP/MCP API (FastAPI)
 (SessionStart/ToolUse/End)              (start/end/events/search)
            |                                     |
            +------------------+------------------+
                               |
                      SimpleMem-Cross Orchestrator
                               |
     +-------------------------+--------------------------+
     |                         |                          |
Session Manager (SQLite)   Context Injector          Consolidation Worker
(sessions/events/summ)     (budgeted bundle)         (merge/decay/link)
     |                         |                          |
     +-------------+-----------+                          |
                   |                                      |
         Cross-Session Vector Store (LanceDB table) <-----+
                   |
     Reuse existing SimpleMem pipeline as-is (composition):
     MemoryBuilder -> HybridRetriever -> AnswerGenerator
```

### Key Design Decisions

1. **Composition over modification**: Original SimpleMem is wrapped, never edited
2. **SQLite for session timeline** + **LanceDB for vectors**: best of both worlds
3. **Hook-based lifecycle**: SessionStart/ToolUse/Stop/SessionEnd pattern
4. **Progressive disclosure**: token-budgeted context injection
5. **Provenance tracking**: every vector links back to its evidence

---

## Implementation Progress

### Phase 0: Project Setup
- [x] Copy SimpleMem to SimpleMem-Cross
- [x] Create `cross/` directory structure
- [x] Remove `.git` from copy (independent from original repo)

### Phase 1: Foundation Layer
- [x] `cross/types.py` - Data models and type definitions (227 lines)
- [x] `cross/storage_sqlite.py` - SQLite storage for sessions/events/observations/summaries (805 lines)
- [x] `cross/storage_lancedb.py` - Cross-session LanceDB vector storage with provenance (542 lines)

### Phase 2: Core Logic
- [x] `cross/hooks.py` - Hook system for agent lifecycle events (401 lines)
- [x] `cross/collectors.py` - Message/tool/file observation capture + redaction (413 lines)
- [x] `cross/session_manager.py` - Session lifecycle management (755 lines)
- [x] `cross/context_injector.py` - Progressive context injection at session start (385 lines)
- [x] `cross/orchestrator.py` - Main facade wrapping SimpleMemSystem (530 lines)

### Phase 3: API Layer
- [x] `cross/api_http.py` - FastAPI HTTP endpoints (556 lines)
- [x] `cross/api_mcp.py` - MCP tool wrappers for Claude/agent integration (620 lines)

### Phase 4: Maintenance
- [x] `cross/consolidation.py` - Memory consolidation worker (merge/decay) (390 lines)

### Phase 5: Testing (127 tests, all passing in 0.61s)
- [x] `cross/tests/conftest.py` - Shared fixtures (103 lines)
- [x] `cross/tests/test_types.py` - 30 tests for all Pydantic models + enums (296 lines)
- [x] `cross/tests/test_storage.py` - 14 tests for SQLite CRUD (real temp DB) (350 lines)
- [x] `cross/tests/test_collectors.py` - 24 tests for redaction/collector/extractor (270 lines)
- [x] `cross/tests/test_session_lifecycle.py` - 15 tests for SessionManager lifecycle (473 lines)
- [x] `cross/tests/test_context_injector.py` - 12 tests for context injection + rendering (240 lines)
- [x] `cross/tests/test_orchestrator.py` - 13 tests for orchestrator facade (300 lines)
- [x] `cross/tests/test_consolidation.py` - 13 tests for consolidation worker (230 lines)

### Phase 6: Documentation
- [x] `cross/README.md` - Extension README with architecture, quick start, API reference, examples (280 lines)

### Phase 7: Integration Testing
- [x] `cross/tests/test_e2e.py` - 5 end-to-end tests: full lifecycle, multi-session accumulation, multi-tenant isolation, redaction, event persistence (250 lines)

---

## Module Summary

| Module | Lines | Description |
|--------|------:|-------------|
| `types.py` | 227 | Pydantic models: SessionRecord, SessionEvent, CrossObservation, CrossMemoryEntry, ContextBundle, FinalizationReport, etc. |
| `storage_sqlite.py` | 805 | SQLite backend with WAL mode, 6 tables (sessions, events, observations, summaries, links, consolidation_runs), full CRUD |
| `storage_lancedb.py` | 542 | LanceDB vector store with semantic/keyword/structured search, provenance fields, FTS index |
| `hooks.py` | 401 | ABC `SessionHooks` with 5 async lifecycle methods, `DefaultHooks` (delegates to session manager), `NoOpHooks` |
| `collectors.py` | 413 | `RedactionFilter` (3-tier regex scrub), thread-safe `EventCollector`, heuristic `ObservationExtractor` |
| `session_manager.py` | 755 | Full lifecycle: start/record/finalize/end, optional SimpleMem pipeline integration, template-based summaries |
| `context_injector.py` | 385 | Token-budgeted `ContextBundle` builder (summaries > observations > semantic search), `ContextRenderer` |
| `orchestrator.py` | 530 | Top-level facade `CrossMemOrchestrator`, convenience factory `create_orchestrator()` |
| `api_http.py` | 556 | FastAPI router with 8 endpoints (sessions, search, stats, health), Pydantic request/response models, CORS |
| `api_mcp.py` | 620 | `MCPToolRegistry` with 8 MCP tools, JSON Schema definitions, async dispatch, sync/async orchestrator support |
| `consolidation.py` | 390 | `ConsolidationWorker` with decay/merge/prune pipeline, configurable `ConsolidationPolicy` |
| **Total** | **~5,624** | |

---

## File Structure

```
SimpleMem-Cross/
├── cross/                          # NEW: Cross-conversation extension
│   ├── __init__.py                 # Package exports (all public API)
│   ├── types.py                    # Data models (Pydantic)
│   ├── storage_sqlite.py           # SQLite storage layer
│   ├── storage_lancedb.py          # LanceDB cross-session vectors
│   ├── session_manager.py          # Session lifecycle
│   ├── hooks.py                    # Agent lifecycle hooks
│   ├── collectors.py               # Event/observation capture
│   ├── context_injector.py         # Context injection
│   ├── orchestrator.py             # Main facade
│   ├── consolidation.py            # Memory consolidation
│   ├── api_http.py                 # HTTP API
│   ├── api_mcp.py                  # MCP tools
│   └── tests/                      # Tests
│       ├── __init__.py
│       └── ...
│
├── main.py                         # ORIGINAL: SimpleMem (unchanged)
├── models/                         # ORIGINAL: Data models (unchanged)
├── core/                           # ORIGINAL: Pipeline stages (unchanged)
├── database/                       # ORIGINAL: Vector store (unchanged)
├── utils/                          # ORIGINAL: Utilities (unchanged)
├── MCP/                            # ORIGINAL: MCP server (unchanged)
├── SKILL/                          # ORIGINAL: Claude Skills (unchanged)
└── PROGRESS.md                     # This tracking file
```

---

## Changelog

### 2026-02-05
- Project initialized from SimpleMem copy
- Architecture design completed (Oracle consultation)
- Phase 1 completed: types.py, storage_sqlite.py, storage_lancedb.py
- Phase 2 completed: hooks.py, collectors.py, session_manager.py, context_injector.py, orchestrator.py
- Phase 3 completed: api_http.py, api_mcp.py
- Phase 4 completed: consolidation.py
- cross/__init__.py updated with all public exports
- Phase 5 completed: 8 test files, 127 tests, all passing in 0.61s
- Phase 6 completed: cross/README.md with architecture, quick start, API reference
- Phase 7 completed: 5 end-to-end integration tests
- Total: ~5,624 lines of production code across 11 modules + ~2,500 lines of tests across 8 test files
- ALL PHASES COMPLETE
