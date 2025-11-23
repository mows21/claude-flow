# Claude-Flow C4 Architecture Diagrams

**System:** Claude-Flow v2.7.34
**Created:** 2025-11-23
**Notation:** C4 Model (Context, Container, Component, Code)

---

## Level 1: System Context Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          System Context                                  │
│                                                                          │
│                                                                          │
│  ┌──────────────┐                                     ┌──────────────┐  │
│  │   Developer  │────────── Uses CLI ─────────────────│   Claude     │  │
│  │   (Person)   │                                     │   Code       │  │
│  └──────────────┘                                     │  (External)  │  │
│         │                                             └──────────────┘  │
│         │                                                     │          │
│         │                                                     │          │
│         │                                                     │          │
│         ▼                                                     ▼          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                  Claude-Flow Platform                           │   │
│  │                                                                  │   │
│  │  Enterprise AI Orchestration Platform with:                    │   │
│  │  - Swarm coordination (multi-agent AI)                         │   │
│  │  - Hive-mind intelligence (queen-led coordination)             │   │
│  │  - Persistent memory (ReasoningBank + AgentDB)                 │   │
│  │  - MCP protocol integration (100+ tools)                       │   │
│  │  - GitHub automation (6 modes)                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│         │                    │                    │                     │
│         │                    │                    │                     │
│         ▼                    ▼                    ▼                     │
│  ┌─────────────┐      ┌─────────────┐     ┌─────────────┐             │
│  │  Anthropic  │      │   GitHub    │     │ Flow-Nexus  │             │
│  │  Claude API │      │     API     │     │   Cloud     │             │
│  │ (External)  │      │ (External)  │     │ (Optional)  │             │
│  └─────────────┘      └─────────────┘     └─────────────┘             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

Key Relationships:
- Developer → Claude-Flow: Executes orchestration commands
- Claude Code → Claude-Flow: Provides MCP tool integration
- Claude-Flow → Claude API: Sends AI inference requests
- Claude-Flow → GitHub: Automates repository operations
- Claude-Flow → Flow-Nexus: Optional cloud execution
```

---

## Level 2: Container Diagram

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                            Claude-Flow Platform                               │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                          CLI Container                               │    │
│  │                      (Node.js TypeScript)                            │    │
│  │                                                                       │    │
│  │  Entry point: bin/claude-flow.js → src/cli/main.ts                  │    │
│  │  - Command parsing (Commander.js)                                    │    │
│  │  - User interaction (Inquirer)                                       │    │
│  │  - Output formatting (Chalk, cli-table3)                            │    │
│  └───────────────────────────────┬───────────────────────────────────────┘    │
│                                  │                                            │
│                                  ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Core Orchestrator Container                       │    │
│  │                      (Node.js TypeScript)                            │    │
│  │                                                                       │    │
│  │  src/core/orchestrator.ts - Central coordination                    │    │
│  │  - Agent lifecycle management                                        │    │
│  │  - Task assignment and scheduling                                    │    │
│  │  - Health monitoring and metrics                                     │    │
│  │  - Session persistence                                               │    │
│  └───┬──────────┬──────────┬──────────┬──────────┬──────────┬─────────┘    │
│      │          │          │          │          │          │               │
│  ┌───▼────┐ ┌──▼────┐ ┌───▼────┐ ┌──▼────┐ ┌───▼────┐ ┌───▼────┐         │
│  │  MCP   │ │ Swarm │ │  Hive  │ │Memory │ │ Agent  │ │ Event  │         │
│  │ Server │ │Engine │ │  Mind  │ │System │ │Manager │ │  Bus   │         │
│  └───┬────┘ └──┬────┘ └───┬────┘ └──┬────┘ └───┬────┘ └───┬────┘         │
│      │          │          │          │          │          │               │
│  ┌───▼──────────▼──────────▼──────────▼──────────▼──────────▼────┐         │
│  │                Infrastructure Container                        │         │
│  │                  (Node.js TypeScript)                          │         │
│  │                                                                 │         │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │         │
│  │  │ Terminal │  │  Memory  │  │ Coord.   │  │ Message  │     │         │
│  │  │ Manager  │  │ Backends │  │ Manager  │  │   Bus    │     │         │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │         │
│  │                                                                 │         │
│  └─────────────────────────────────────────────────────────────────┘         │
│      │                    │                    │                             │
│  ┌───▼────────────────────▼────────────────────▼──────────────────┐         │
│  │              Data Storage Container                             │         │
│  │                                                                  │         │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │         │
│  │  │ ReasoningBank│  │   AgentDB    │  │ Session JSON │         │         │
│  │  │   (SQLite)   │  │ (Vector DB)  │  │   Storage    │         │         │
│  │  └──────────────┘  └──────────────┘  └──────────────┘         │         │
│  │                                                                  │         │
│  │  Location: .swarm/memory.db, .swarm/sessions.json              │         │
│  └─────────────────────────────────────────────────────────────────┘         │
│                                                                               │
└──────────────────────────────────────────────────────────────────────────────┘

Container Technologies:
- CLI: Commander 11.1.0, Inquirer 9.2.12, Chalk 4.1.2
- Orchestrator: Node.js 20+, TypeScript 5.9.2
- MCP Server: @modelcontextprotocol/sdk 1.0.4
- Memory: SQLite (better-sqlite3), AgentDB 1.6.1
- Event Bus: Node.js EventEmitter
```

---

## Level 3: Component Diagram - Core Orchestrator

```
┌────────────────────────────────────────────────────────────────────────┐
│                      Core Orchestrator Container                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                   Session Manager Component                      │  │
│  │                                                                   │  │
│  │  Responsibilities:                                                │  │
│  │  - createSession(profile): Create agent sessions                 │  │
│  │  - terminateSession(id): Clean up sessions                       │  │
│  │  - persistSessions(): Save to disk                               │  │
│  │  - restoreSessions(): Load from disk                             │  │
│  │                                                                   │  │
│  │  Dependencies: ITerminalManager, IMemoryManager, IEventBus       │  │
│  └──────────────────────────┬────────────────────────────────────────┘  │
│                             │                                           │
│  ┌──────────────────────────▼───────────────────────────────────────┐  │
│  │                    Orchestrator Core                             │  │
│  │                                                                   │  │
│  │  public methods:                                                  │  │
│  │  - initialize(): Bootstrap all subsystems                        │  │
│  │  - shutdown(): Graceful shutdown with cleanup                    │  │
│  │  - spawnAgent(profile): Create new agent                         │  │
│  │  - spawnParallelAgents(profiles[]): Parallel spawning            │  │
│  │  - assignTask(task): Delegate task to agent                      │  │
│  │  - getHealthStatus(): System health check                        │  │
│  │  - getMetrics(): Performance metrics                             │  │
│  │                                                                   │  │
│  └─────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬─────────┘  │
│        │      │      │      │      │      │      │      │             │
│  ┌─────▼──┐ ┌─▼───┐ ┌▼────┐ ┌▼───┐ ┌▼───┐ ┌▼───┐ ┌▼───┐ ┌▼────┐     │
│  │Terminal│ │Memory│ │Coord│ │MCP │ │Event│ │API │ │Task│ │Agent│     │
│  │Manager │ │Mgr   │ │Mgr  │ │Srvr│ │ Bus │ │Clnt│ │Mgr │ │Reg  │     │
│  └────────┘ └──────┘ └─────┘ └────┘ └─────┘ └────┘ └────┘ └─────┘     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                Health & Metrics Component                        │  │
│  │                                                                   │  │
│  │  - Component health monitoring (Terminal, Memory, MCP, etc.)    │  │
│  │  - Metric collection (tasks completed, failed, duration)        │  │
│  │  - Circuit breaker states                                        │  │
│  │  - Resource usage tracking                                       │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘

Component Interactions:
1. CLI → Orchestrator.spawnAgent()
2. Orchestrator → SessionManager.createSession()
3. SessionManager → TerminalManager.spawnTerminal()
4. SessionManager → MemoryManager.createBank()
5. SessionManager → EventBus.emit('session:created')
6. Orchestrator → MCPServer (for tool registration)
```

---

## Level 3: Component Diagram - Swarm Execution

```
┌────────────────────────────────────────────────────────────────────────┐
│                      Swarm Engine Container                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                    Swarm Coordinator                             │  │
│  │                  (src/swarm/coordinator.ts)                      │  │
│  │                                                                   │  │
│  │  Central coordination logic for multi-agent swarms              │  │
│  │  - Topology management (mesh, hierarchical, adaptive)           │  │
│  │  - Agent lifecycle (spawn, monitor, terminate)                  │  │
│  │  - Task distribution and load balancing                         │  │
│  │  - Result aggregation                                            │  │
│  └────────────┬─────────────┬─────────────┬──────────────┬─────────┘  │
│               │             │             │              │             │
│  ┌────────────▼──┐  ┌───────▼────┐  ┌────▼──────┐  ┌───▼─────────┐  │
│  │ Task Executor │  │  Strategy   │  │  Prompt   │  │   Result    │  │
│  │               │  │  Selector   │  │  Manager  │  │ Aggregator  │  │
│  │ - Execute     │  │             │  │           │  │             │  │
│  │ - Timeout     │  │ - Research  │  │ - Copying │  │ - Merge     │  │
│  │ - Retry       │  │ - Auto      │  │ - Context │  │ - Stream    │  │
│  │ - Kill        │  │ - Base      │  │ - Format  │  │ - JSON      │  │
│  └───────────────┘  └─────────────┘  └───────────┘  └─────────────┘  │
│         │                                                              │
│  ┌──────▼──────────────────────────────────────────────────────────┐  │
│  │                    Resource Monitor                              │  │
│  │                                                                   │  │
│  │  - CPU usage tracking                                            │  │
│  │  - Memory usage monitoring                                       │  │
│  │  - Disk I/O tracking                                             │  │
│  │  - Network I/O monitoring                                        │  │
│  │  - Process pool management                                       │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                    Process Pool                                  │  │
│  │                                                                   │  │
│  │  Manages child processes for agent execution                    │  │
│  │  - Process spawning and cleanup                                  │  │
│  │  - Output capture (stdout/stderr)                               │  │
│  │  - Signal handling (SIGTERM, SIGKILL)                           │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘

Execution Flow:
1. Coordinator.executeSwarm(task)
2. StrategySelector.selectStrategy(task) → ResearchStrategy
3. TaskExecutor.execute(agentConfig)
4. ProcessPool.spawn(command)
5. ResourceMonitor.track(processId)
6. ResultAggregator.merge(results[])
```

---

## Level 3: Component Diagram - MCP Server

```
┌────────────────────────────────────────────────────────────────────────┐
│                         MCP Server Container                            │
│                     (src/mcp/server.ts)                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                      MCP Server Core                             │  │
│  │                                                                   │  │
│  │  Protocol: Model Context Protocol 2024-11-05                    │  │
│  │  Capabilities: tools, logging, resources, prompts               │  │
│  │                                                                   │  │
│  │  Methods:                                                         │  │
│  │  - initialize(): Set up server with capabilities                │  │
│  │  - tools/list: Return available tools                           │  │
│  │  - tools/call: Execute tool by name                             │  │
│  │  - resources/list: List available resources                     │  │
│  │  - prompts/list: List available prompts                         │  │
│  └──────────┬──────────────┬──────────────┬──────────────┬─────────┘  │
│             │              │              │              │             │
│  ┌──────────▼────┐  ┌──────▼────┐  ┌──────▼────┐  ┌─────▼────────┐  │
│  │  Tool         │  │ Transport  │  │  Session  │  │  Auth        │  │
│  │  Registry     │  │  Manager   │  │  Manager  │  │  Manager     │  │
│  │               │  │            │  │           │  │              │  │
│  │ - Register    │  │ - Stdio    │  │ - Create  │  │ - Validate   │  │
│  │ - Lookup      │  │ - HTTP     │  │ - Track   │  │ - Refresh    │  │
│  │ - Execute     │  │ - WS       │  │ - Cleanup │  │ - Revoke     │  │
│  └───────────────┘  └───────────┘  └───────────┘  └──────────────┘  │
│         │                                                              │
│  ┌──────▼──────────────────────────────────────────────────────────┐  │
│  │                      Tool Implementations                        │  │
│  │                                                                   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │  │
│  │  │Claude-Flow   │  │   Swarm      │  │  RuV-Swarm   │          │  │
│  │  │   Tools      │  │   Tools      │  │    Tools     │          │  │
│  │  │              │  │              │  │  (Optional)  │          │  │
│  │  │ - swarm_init │  │ - agent_spawn│  │ - consensus  │          │  │
│  │  │ - memory_ops │  │ - task_exec  │  │ - byzantine  │          │  │
│  │  │ - neural_ops │  │ - result_get │  │ - raft       │          │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘          │  │
│  │                                                                   │  │
│  │  Total: 100+ MCP tools available                                │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                    Request Router                                │  │
│  │                                                                   │  │
│  │  Routes MCP requests to appropriate handlers                    │  │
│  │  - Method resolution                                             │  │
│  │  - Parameter validation                                          │  │
│  │  - Error handling                                                │  │
│  │  - Response formatting                                           │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘

MCP Protocol Flow:
1. Client → Transport (stdio/http) → MCPServer
2. MCPServer.handleRequest(request)
3. RequestRouter.route(request) → ToolRegistry
4. ToolRegistry.execute(toolName, params)
5. Tool executes → returns result
6. MCPServer.sendResponse(result) → Transport → Client
```

---

## Level 3: Component Diagram - Memory System

```
┌────────────────────────────────────────────────────────────────────────┐
│                      Memory System Container                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                 Memory Manager (Hybrid)                          │  │
│  │                                                                   │  │
│  │  Unified interface for multiple memory backends                 │  │
│  │  - Automatic backend selection                                   │  │
│  │  - Graceful fallback                                             │  │
│  │  - Query routing                                                  │  │
│  └────────────┬─────────────────────────┬──────────────────────────┘  │
│               │                         │                             │
│  ┌────────────▼──────────┐  ┌───────────▼─────────────┐              │
│  │    ReasoningBank      │  │      AgentDB            │              │
│  │    (Legacy SQLite)    │  │   (Vector Database)     │              │
│  │                       │  │                         │              │
│  │  Storage:             │  │  Storage:               │              │
│  │  .swarm/memory.db     │  │  In-memory + optional   │              │
│  │                       │  │  persistence            │              │
│  │  Features:            │  │                         │              │
│  │  ✓ Pattern matching   │  │  Features:              │              │
│  │  ✓ Hash embeddings    │  │  ✓ Semantic search      │              │
│  │  ✓ 2-3ms latency      │  │  ✓ HNSW indexing        │              │
│  │  ✓ No API keys        │  │  ✓ 96x-164x faster      │              │
│  │  ✓ SQLite tables:     │  │  ✓ Quantization         │              │
│  │    - patterns         │  │  ✓ 9 RL algorithms      │              │
│  │    - embeddings       │  │  ✓ Reflexion memory     │              │
│  │    - trajectories     │  │  ✓ Causal reasoning     │              │
│  │    - links            │  │                         │              │
│  └───────────────────────┘  └─────────────────────────┘              │
│               │                         │                             │
│  ┌────────────▼─────────────────────────▼──────────────────────────┐  │
│  │                    Memory Operations                             │  │
│  │                                                                   │  │
│  │  store(key, value):       Save to backend                       │  │
│  │  retrieve(key):           Get from backend                      │  │
│  │  query(pattern):          Pattern search (ReasoningBank)        │  │
│  │  vectorSearch(query):     Semantic search (AgentDB)             │  │
│  │  list(namespace):         List all entries                      │  │
│  │  delete(key):             Remove entry                          │  │
│  │  stats():                 Get statistics                         │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                    Backend Selection Logic                       │  │
│  │                                                                   │  │
│  │  if (agentdb.available && operation.needsSemanticSearch)        │  │
│  │    → Use AgentDB                                                 │  │
│  │  else if (reasoningbank.available)                              │  │
│  │    → Use ReasoningBank                                           │  │
│  │  else                                                             │  │
│  │    → Use in-memory fallback                                      │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘

Performance Comparison:
┌─────────────────┬──────────────┬──────────────┬───────────────────┐
│ Operation       │ ReasoningBank│   AgentDB    │  Improvement      │
├─────────────────┼──────────────┼──────────────┼───────────────────┤
│ Simple query    │    2-3ms     │    <0.1ms    │  20-30x faster    │
│ Vector search   │    9.6ms     │    <0.1ms    │  96x faster       │
│ Batch ops       │    N/A       │    125x      │  New capability   │
│ Large queries   │    N/A       │    164x      │  New capability   │
│ Memory usage    │   100% base  │   4-32x less │  Via quantization │
└─────────────────┴──────────────┴──────────────┴───────────────────┘
```

---

## Level 4: Code Diagram - Session Management

```typescript
┌────────────────────────────────────────────────────────────────────────┐
│                    Session Management Code Flow                         │
│                                                                         │
│  // 1. Client requests agent spawn                                     │
│  orchestrator.spawnAgent(profile)                                      │
│         │                                                               │
│         ▼                                                               │
│  // 2. Orchestrator delegates to SessionManager                        │
│  sessionManager.createSession(profile)                                 │
│         │                                                               │
│         ├──▶ // 3a. Create terminal with retry                         │
│         │    const terminalId = await retry(                           │
│         │      () => terminalManager.spawnTerminal(profile),           │
│         │      { maxAttempts: 3, initialDelay: 1000 }                  │
│         │    );                                                         │
│         │                                                               │
│         ├──▶ // 3b. Create memory bank with retry                      │
│         │    const memoryBankId = await retry(                         │
│         │      () => memoryManager.createBank(profile.id),             │
│         │      { maxAttempts: 3, initialDelay: 1000 }                  │
│         │    );                                                         │
│         │                                                               │
│         ├──▶ // 3c. Create session object                              │
│         │    const session: AgentSession = {                           │
│         │      id: generateId(),                                       │
│         │      profile,                                                │
│         │      terminalId,                                             │
│         │      memoryBankId,                                           │
│         │      status: 'active',                                       │
│         │      createdAt: new Date(),                                  │
│         │      metrics: { ... }                                        │
│         │    };                                                         │
│         │                                                               │
│         ├──▶ // 3d. Store in sessions map                              │
│         │    this.sessions.set(session.id, session);                   │
│         │    this.sessionProfiles.set(session.id, profile);            │
│         │                                                               │
│         └──▶ // 3e. Emit event                                         │
│              eventBus.emit('session:created', {                        │
│                sessionId: session.id,                                  │
│                agentType: profile.type                                 │
│              });                                                        │
│                                                                         │
│  // 4. Return session to orchestrator                                  │
│  return session;                                                        │
│                                                                         │
│  // 5. Persist sessions periodically                                   │
│  setInterval(() => {                                                   │
│    sessionManager.persistSessions();                                   │
│  }, 60000); // Every 60 seconds                                        │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘

Error Handling:
┌────────────────────────────────────────────────────────────────────┐
│  try {                                                              │
│    const session = await sessionManager.createSession(profile);    │
│  } catch (error) {                                                 │
│    if (error instanceof TerminalSpawnError) {                      │
│      logger.error('Failed to spawn terminal', error);              │
│      // Cleanup and retry or fail gracefully                       │
│    } else if (error instanceof MemoryBackendError) {               │
│      logger.error('Memory backend unavailable', error);            │
│      // Use fallback memory or continue without memory             │
│    } else {                                                         │
│      throw new InitializationError(                                │
│        'Session creation failed',                                  │
│        error                                                        │
│      );                                                             │
│    }                                                                │
│  }                                                                  │
└────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagrams

### Request Flow: CLI → Orchestrator → Agents

```
┌─────────┐
│  User   │
└────┬────┘
     │ claude-flow swarm "build API"
     ▼
┌─────────────────────┐
│  CLI Parser         │
│  (Commander)        │
└────┬────────────────┘
     │ parseCommand()
     ▼
┌─────────────────────┐
│  Command Handler    │
│  (swarm.ts)         │
└────┬────────────────┘
     │ executeSwarm()
     ▼
┌─────────────────────────────────────┐
│  Orchestrator                       │
│  - validateInput()                  │
│  - selectTopology()                 │
│  - spawnParallelAgents([...])      │
└────┬────────────────────────────────┘
     │
     ├──────┬──────┬──────┬──────┐
     ▼      ▼      ▼      ▼      ▼
  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐
  │Agt1│ │Agt2│ │Agt3│ │Agt4│ │Agt5│
  │Res │ │Code│ │Test│ │Rev │ │Doc │
  └─┬──┘ └─┬──┘ └─┬──┘ └─┬──┘ └─┬──┘
    │      │      │      │      │
    │   Execute tasks in parallel   │
    │      │      │      │      │
    ▼      ▼      ▼      ▼      ▼
  ┌────────────────────────────────┐
  │   Result Aggregator            │
  │   - Merge outputs              │
  │   - Format results             │
  │   - Generate report            │
  └────┬───────────────────────────┘
       │
       ▼
  ┌─────────────────────┐
  │  CLI Output         │
  │  (Formatted)        │
  └─────────────────────┘
       │
       ▼
  ┌─────────┐
  │  User   │
  └─────────┘
```

### Event Flow: EventBus Propagation

```
┌────────────────────────────────────────────────────────────────┐
│                     Event Bus Flow                             │
│                                                                 │
│  Component A                Component B                        │
│  ┌─────────────┐           ┌─────────────┐                    │
│  │ Session Mgr │           │   Logger    │                    │
│  └──────┬──────┘           └──────▲──────┘                    │
│         │                         │                            │
│         │ emit('session:created') │                           │
│         │                         │                            │
│         ▼                         │                            │
│  ┌──────────────────────────────────────┐                     │
│  │         Event Bus (Central)          │                     │
│  │                                      │                     │
│  │  - Event registration                │                     │
│  │  - Event routing                     │                     │
│  │  - Async dispatch                    │                     │
│  └──────┬───────────────────┬───────────┘                     │
│         │                   │                                  │
│         │                   └──────────────┐                   │
│         │                                  │                   │
│         ▼                                  ▼                   │
│  ┌─────────────┐                   ┌─────────────┐           │
│  │ Metrics     │                   │  Monitoring │           │
│  │ Collector   │                   │   Service   │           │
│  └─────────────┘                   └─────────────┘           │
│                                                                 │
│  Event Types:                                                  │
│  - session:created, session:terminated                        │
│  - task:assigned, task:completed, task:failed                │
│  - agent:spawned, agent:terminated                           │
│  - memory:updated, memory:error                              │
│  - health:degraded, health:restored                          │
└────────────────────────────────────────────────────────────────┘
```

### Memory Flow: Storage → Retrieval

```
┌──────────────────────────────────────────────────────────────────┐
│                     Memory Flow                                   │
│                                                                   │
│  1. STORE OPERATION                                              │
│                                                                   │
│  Agent                                                            │
│  ┌─────┐                                                         │
│  │Code │ memoryManager.store(                                    │
│  │Agent│   "api_design",                                         │
│  └──┬──┘   "REST endpoints configuration",                      │
│     │      { namespace: "backend" }                              │
│     │    )                                                        │
│     ▼                                                             │
│  ┌──────────────────┐                                            │
│  │ Memory Manager   │ ── Route to backend ──┐                   │
│  └──────────────────┘                        │                   │
│     │                                         │                   │
│     ├─────────────────────┬─────────────────┴─────┐             │
│     │ AgentDB available?  │ ReasoningBank         │             │
│     │ Yes                 │ Fallback              │             │
│     ▼                     ▼                       │             │
│  ┌──────────┐      ┌─────────────┐              │             │
│  │ AgentDB  │      │ReasoningBank│              │             │
│  │          │      │             │              │             │
│  │ - Embed  │      │ - Hash embed│              │             │
│  │ - HNSW   │      │ - SQLite    │              │             │
│  │ - Store  │      │ - Store     │              │             │
│  └──────────┘      └─────────────┘              │             │
│                                                                   │
│  2. RETRIEVE OPERATION                                           │
│                                                                   │
│  Agent                                                            │
│  ┌─────┐                                                         │
│  │Test │ memoryManager.vectorSearch(                             │
│  │Agent│   "authentication API",                                 │
│  └──┬──┘   { k: 5, threshold: 0.7 }                             │
│     │    )                                                        │
│     ▼                                                             │
│  ┌──────────────────┐                                            │
│  │ Memory Manager   │ ── Route to backend ──┐                   │
│  └──────────────────┘                        │                   │
│     │                                         │                   │
│     ├─────────────────────┬─────────────────┴─────┐             │
│     │ Semantic search?    │ Pattern search        │             │
│     │ Use AgentDB         │ Use ReasoningBank     │             │
│     ▼                     ▼                       │             │
│  ┌──────────┐      ┌─────────────┐              │             │
│  │ AgentDB  │      │ReasoningBank│              │             │
│  │          │      │             │              │             │
│  │ - Embed  │      │ - LIKE      │              │             │
│  │ - HNSW   │      │ - Score     │              │             │
│  │ - Return │      │ - Return    │              │             │
│  └────┬─────┘      └──────┬──────┘              │             │
│       │                   │                                      │
│       └─────────┬─────────┘                                      │
│                 ▼                                                 │
│  Results: [                                                      │
│    { key: "api_design", value: "...", score: 0.92 },           │
│    { key: "auth_flow", value: "...", score: 0.85 }             │
│  ]                                                                │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

---

## Deployment Diagram

```
┌────────────────────────────────────────────────────────────────────────┐
│                         Deployment Architecture                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                    Developer Workstation                         │  │
│  │                                                                   │  │
│  │  ┌──────────────────────────────────────────────────────────┐   │  │
│  │  │  Claude-Flow CLI                                         │   │  │
│  │  │  - Installed via: npm install -g claude-flow@alpha       │   │  │
│  │  │  - Location: /usr/local/lib/node_modules/claude-flow     │   │  │
│  │  │  - Executable: /usr/local/bin/claude-flow                │   │  │
│  │  └──────────────────────────────────────────────────────────┘   │  │
│  │                                                                   │  │
│  │  ┌──────────────────────────────────────────────────────────┐   │  │
│  │  │  Local File System                                       │   │  │
│  │  │                                                           │   │  │
│  │  │  Project Directory/                                      │   │  │
│  │  │  ├── .swarm/                                             │   │  │
│  │  │  │   ├── memory.db          (ReasoningBank SQLite)       │   │  │
│  │  │  │   ├── sessions.json      (Session persistence)        │   │  │
│  │  │  │   └── metrics/           (Performance logs)           │   │  │
│  │  │  ├── .claude/                                            │   │  │
│  │  │  │   ├── commands/          (Slash commands)             │   │  │
│  │  │  │   └── hooks/             (Pre/post operation hooks)   │   │  │
│  │  │  └── .env                   (Configuration)              │   │  │
│  │  └──────────────────────────────────────────────────────────┘   │  │
│  │                                                                   │  │
│  └───────────────────────┬───────────────────────────────────────────┘  │
│                          │                                              │
│                          │ HTTPS                                        │
│                          │                                              │
│  ┌───────────────────────▼───────────────────────────────────────────┐  │
│  │                   External Services (Cloud)                        │  │
│  │                                                                     │  │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────────┐ │  │
│  │  │  Anthropic       │  │  GitHub API      │  │  Flow-Nexus     │ │  │
│  │  │  Claude API      │  │                  │  │  (Optional)     │ │  │
│  │  │                  │  │  - Repo access   │  │                 │ │  │
│  │  │  - Message API   │  │  - PR management │  │  - Cloud swarms │ │  │
│  │  │  - Streaming     │  │  - Issue track   │  │  - Sandboxes    │ │  │
│  │  └──────────────────┘  └──────────────────┘  └─────────────────┘ │  │
│  │                                                                     │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  Network Protocols:                                                    │
│  - CLI ←→ Claude API: HTTPS REST (JSON)                               │
│  - CLI ←→ GitHub API: HTTPS REST (JSON)                               │
│  - CLI ←→ Flow-Nexus: HTTPS REST (JSON) + WebSocket (streaming)       │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Security Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Security Architecture                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                    Authentication Layer                          │  │
│  │                                                                   │  │
│  │  - Environment variable based (ANTHROPIC_API_KEY, etc.)         │  │
│  │  - No hardcoded credentials                                      │  │
│  │  - Key redaction in logs (KeyRedactor utility)                  │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                  │                                     │
│  ┌───────────────────────────────▼─────────────────────────────────┐  │
│  │                    Permission Manager                            │  │
│  │                                                                   │  │
│  │  src/permissions/permission-manager.ts                          │  │
│  │  - File access permissions                                       │  │
│  │  - Command execution permissions                                 │  │
│  │  - Network access permissions                                    │  │
│  │  - Resource usage limits                                         │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                  │                                     │
│  ┌───────────────────────────────▼─────────────────────────────────┐  │
│  │                   Sandboxed Execution                            │  │
│  │                                                                   │  │
│  │  - Child process isolation                                       │  │
│  │  - Resource limits (CPU, memory, disk)                          │  │
│  │  - Timeout enforcement                                           │  │
│  │  - Signal handling (SIGTERM, SIGKILL)                           │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                  │                                     │
│  ┌───────────────────────────────▼─────────────────────────────────┐  │
│  │                     Audit Logging                                │  │
│  │                                                                   │  │
│  │  src/enterprise/audit-manager.ts                                │  │
│  │  - All API calls logged                                          │  │
│  │  - Agent spawning tracked                                        │  │
│  │  - Configuration changes recorded                                │  │
│  │  - Access violations logged                                      │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  Security Principles:                                                  │
│  ✓ Least privilege (minimal permissions by default)                   │
│  ✓ Defense in depth (multiple security layers)                        │
│  ✓ Fail secure (errors result in denial, not exposure)                │
│  ✓ Separation of duties (auth, permissions, execution separate)       │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Appendix: Diagram Tools

**Recommended tools for maintaining these diagrams:**

1. **PlantUML** - Text-based diagram generation
2. **Draw.io (diagrams.net)** - Visual diagramming
3. **Mermaid** - Markdown-based diagrams
4. **C4-PlantUML** - C4 model templates for PlantUML
5. **Structurizr** - C4 model tooling

**To generate diagrams from this documentation:**

```bash
# Install PlantUML
brew install plantuml

# Convert diagrams to images
plantuml diagrams/*.puml

# Or use online tools:
# - https://www.planttext.com
# - https://plantuml.com/plantuml
```

---

**Document Version:** 1.0
**Created:** 2025-11-23
**Maintained by:** Architecture Team
**Next Review:** 2026-02-23
