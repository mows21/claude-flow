# Claude-Flow Architecture Documentation

**Version:** 2.7.34
**Last Updated:** 2025-11-23
**Status:** Active Maintenance

---

## 📋 Overview

This directory contains comprehensive architectural documentation for Claude-Flow, an enterprise-grade AI orchestration platform.

**Quick Stats:**
- **TypeScript Files:** 375
- **Top-Level Modules:** 44
- **Interface Definitions:** 1,270
- **Class Hierarchies:** 163
- **Documentation Files:** 212
- **MCP Tools:** 100+

---

## 📚 Documentation Index

### 1. Architecture Review
**File:** [`ARCHITECTURAL_REVIEW.md`](./ARCHITECTURAL_REVIEW.md)
**Purpose:** Comprehensive analysis of system architecture

**Contents:**
- Executive summary with critical findings
- Architecture patterns analysis (layered, SOA, event-driven)
- Design principles review (SOLID)
- Cohesion and coupling analysis
- Scalability and performance architecture
- Error handling strategy
- Maintainability assessment
- Security architecture
- Quality attributes analysis

**Key Findings:**
- 🔴 **Critical:** Files exceeding 3000 lines
- 🔴 **High:** 44 modules indicating poor cohesion
- ✅ **Strength:** Excellent error hierarchy
- ✅ **Strength:** Strong TypeScript adoption

**Recommendations:**
- Refactor god objects (P0 - Immediate)
- Consolidate module structure (P0 - Immediate)
- Reduce coupling with Mediator pattern (P1 - Next Quarter)
- Add comprehensive testing (P1 - Next Quarter)

---

### 2. C4 Architecture Diagrams
**File:** [`C4_DIAGRAMS.md`](./C4_DIAGRAMS.md)
**Purpose:** Visual architecture documentation using C4 model

**Diagram Levels:**

#### Level 1: System Context
- Shows Claude-Flow in ecosystem context
- External actors (Developer, Claude Code)
- External systems (Anthropic API, GitHub, Flow-Nexus)

#### Level 2: Container Diagram
- CLI Container (entry point)
- Core Orchestrator Container (coordination)
- MCP Server, Swarm Engine, Hive-Mind, Memory System
- Infrastructure Container (terminal, memory, coordination)
- Data Storage Container (ReasoningBank, AgentDB)

#### Level 3: Component Diagrams
- **Core Orchestrator:** Session Manager, Health Monitor, Metrics Collector
- **Swarm Execution:** Coordinator, Task Executor, Resource Monitor
- **MCP Server:** Tool Registry, Transport Manager, Request Router
- **Memory System:** ReasoningBank (SQLite), AgentDB (Vector DB)

#### Level 4: Code Diagrams
- Session management flow
- Error handling patterns
- Request/response flows

**Additional Diagrams:**
- Data flow diagrams (request flow, event flow, memory flow)
- Deployment diagram
- Security architecture

---

### 3. Architecture Decision Records (ADRs)

**Directory:** [`decisions/`](./decisions/)
**Purpose:** Document significant architectural decisions

**Current ADRs:**

#### ADR-0001: Record Architecture Decisions
**Status:** Accepted
**Date:** 2025-11-23

Documents the decision to use ADRs for architectural documentation.

**Key Points:**
- Use Michael Nygard's ADR format
- Store in `docs/architecture/decisions/`
- Create ADRs for decisions that impact multiple modules
- Lifecycle: Proposed → Accepted → Deprecated/Superseded

---

#### ADR-0002: Use TypeScript for Type Safety
**Status:** Accepted (Implemented)
**Date:** 2025-11-23 (Retroactive)

Documents the decision to use TypeScript as the primary language.

**Key Points:**
- Strict mode enabled for maximum type safety
- 375 TypeScript files, 1270 interfaces
- Compile-time error detection
- Superior IDE support and refactoring safety
- Build with swc for performance

**Metrics:**
- Type coverage: ~95%
- Compilation time: 5-10 seconds (full), 1-2 seconds (incremental)

---

#### ADR-0003: Adopt Model Context Protocol (MCP)
**Status:** Accepted (Implemented)
**Date:** 2025-11-23 (Retroactive)

Documents the decision to adopt MCP for tool integration.

**Key Points:**
- MCP 2024-11-05 protocol version
- @modelcontextprotocol/sdk@1.0.4
- 100+ tools across 3 MCP servers
- stdio transport (primary), HTTP (secondary)
- Native Claude Code integration

**Tool Categories:**
- Swarm Coordination: 20 tools
- Memory & Neural: 15 tools
- GitHub Integration: 12 tools
- System & Monitoring: 10 tools
- Flow-Nexus: 43 tools (optional)

---

## 🎯 Architecture Principles

### Core Principles

1. **Modularity**
   - Single Responsibility Principle
   - High cohesion, low coupling
   - Clear module boundaries

2. **Type Safety**
   - TypeScript strict mode
   - Interface-driven design
   - Compile-time error detection

3. **Extensibility**
   - Plugin architecture (MCP tools, agents, hooks)
   - Open/Closed Principle
   - Strategy pattern for algorithms

4. **Resilience**
   - Circuit breaker pattern
   - Retry with exponential backoff
   - Graceful degradation

5. **Observability**
   - Comprehensive logging
   - Metrics collection
   - Health monitoring

### Design Patterns

**Implemented:**
- ✅ Layered Architecture (Presentation → Business → Data)
- ✅ Service-Oriented Architecture (44 modules)
- ✅ Event-Driven Architecture (EventBus, MessageBus)
- ✅ Plugin Architecture (MCP, agents, hooks)
- ✅ Repository Pattern (agent registry, memory backends)
- ✅ Circuit Breaker (resilience)
- ✅ Strategy Pattern (swarm strategies)

**Planned:**
- 🔄 Mediator Pattern (reduce coupling)
- 🔄 CQRS (command/query separation)
- 🔄 Saga Pattern (distributed transactions)

---

## 🏗️ System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLI Layer                             │
│  bin/claude-flow.js → src/cli/main.ts                   │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│              Orchestration Layer                         │
│   Commands → Orchestrator → Coordinators                │
└─────────────────────────────────────────────────────────┘
                            ↓
┌──────────────┬──────────────┬──────────────┬────────────┐
│  MCP Server  │ Swarm Engine │  Hive-Mind   │  Memory    │
│  (Protocol)  │  (Executor)  │  (Queen-led) │ (AgentDB)  │
└──────────────┴──────────────┴──────────────┴────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                  Infrastructure                          │
│    Terminal │ Memory │ Coordination │ Communication     │
└─────────────────────────────────────────────────────────┘
```

### Key Subsystems

1. **CLI Layer**
   - Command parsing (Commander.js)
   - User interaction (Inquirer)
   - Output formatting (Chalk, cli-table3)

2. **Core Orchestrator**
   - Agent lifecycle management
   - Task assignment and scheduling
   - Health monitoring and metrics
   - Session persistence

3. **MCP Server**
   - Tool registry (100+ tools)
   - Transport layer (stdio, HTTP)
   - Request routing
   - Session management

4. **Swarm Engine**
   - Multi-agent coordination
   - Task execution
   - Result aggregation
   - Resource monitoring

5. **Memory System**
   - ReasoningBank (SQLite, pattern matching)
   - AgentDB (Vector DB, semantic search)
   - Hybrid backend selection
   - 96x-164x performance improvement

6. **Infrastructure**
   - Terminal manager (process execution)
   - Memory backends (persistence)
   - Coordination manager (agent sync)
   - Message bus (event propagation)

---

## 📊 Quality Metrics

### Code Quality

| Metric | Current | Target | Status |
|--------|---------|--------|--------|
| Max file size | 3305 lines | 500 lines | 🔴 FAIL |
| Average file size | 512 lines | 300 lines | 🟡 WARNING |
| Module count | 44 | 15 | 🟡 WARNING |
| Type coverage | ~95% | >95% | ✅ GOOD |
| TODO/FIXME | 19 | 0 | 🟡 WARNING |
| Test coverage | Unknown | >80% | ⚠️ UNKNOWN |

### Performance

| Metric | Value | Benchmark |
|--------|-------|-----------|
| AgentDB vector search | <0.1ms | 96x faster |
| ReasoningBank query | 2-3ms | Pattern matching |
| Batch operations | 125x faster | AgentDB |
| Memory usage | 4-32x less | With quantization |
| Compilation time | 5-10s | Full build |

### Architecture

| Quality Attribute | Score | Notes |
|-------------------|-------|-------|
| Performance | ⭐⭐⭐⭐ (4/5) | Fast, needs caching |
| Reliability | ⭐⭐⭐ (3/5) | Circuit breakers, needs distributed reliability |
| Scalability | ⭐⭐⭐ (3/5) | Good vertical, limited horizontal |
| Maintainability | ⭐⭐ (2/5) | Large files, too many modules |
| Security | ⭐⭐⭐ (3/5) | Good patterns, needs secrets management |
| Testability | ⭐⭐ (2/5) | Unknown coverage, large files |

**Overall Grade:** B- (70/100)

---

## 🚀 Improvement Roadmap

### Phase 1: Foundation (Month 1-2)
**Priority:** P0 - Critical

**Goals:**
- Fix critical architectural issues
- Reduce technical debt
- Improve maintainability

**Tasks:**
- [ ] Break down god objects (3000+ line files → 500 line files)
- [ ] Consolidate module structure (44 → 15 modules)
- [ ] Implement centralized configuration
- [ ] Replace scattered process.env calls (136 occurrences)
- [ ] Add comprehensive testing (80% coverage goal)

**Deliverables:**
- No file exceeds 500 lines
- 15 focused modules
- Configuration service
- Test suite with >60% coverage

---

### Phase 2: Improvement (Month 3-4)
**Priority:** P1 - High

**Goals:**
- Reduce coupling
- Improve documentation
- Enhance testability

**Tasks:**
- [ ] Implement Mediator pattern to reduce coupling
- [ ] Generate TypeDoc API documentation
- [ ] Create data flow diagrams
- [ ] Write integration guides
- [ ] Achieve 80% test coverage
- [ ] Add performance benchmarks

**Deliverables:**
- Mediator pattern implementation
- Complete API documentation
- Integration test suite
- Performance baseline

---

### Phase 3: Scale (Month 5-6)
**Priority:** P2 - Medium

**Goals:**
- Prepare for production scale
- Add observability
- Improve horizontal scalability

**Tasks:**
- [ ] Add distributed tracing (OpenTelemetry)
- [ ] Implement metrics dashboard (Prometheus + Grafana)
- [ ] Add Redis for distributed events
- [ ] Multi-process architecture
- [ ] Horizontal scaling support
- [ ] Production deployment guides

**Deliverables:**
- Observability stack
- Multi-instance support
- Production playbooks

---

## 🔍 How to Use This Documentation

### For New Contributors

1. **Start with:** ARCHITECTURAL_REVIEW.md (Executive Summary)
2. **Then read:** C4_DIAGRAMS.md (Level 1 & 2)
3. **Review:** ADRs in decisions/ (understand key decisions)
4. **Deep dive:** C4_DIAGRAMS.md (Level 3 & 4 for your area)

### For Architects

1. **Review:** ARCHITECTURAL_REVIEW.md (full document)
2. **Study:** All ADRs in decisions/
3. **Analyze:** Quality metrics and improvement roadmap
4. **Plan:** Create new ADRs for upcoming decisions

### For Developers

1. **Understand:** C4_DIAGRAMS.md for your subsystem
2. **Check:** Relevant ADRs for context
3. **Follow:** Architecture principles in code
4. **Propose:** New ADRs for significant changes

### For Project Managers

1. **Review:** ARCHITECTURAL_REVIEW.md (sections 1, 9, 12)
2. **Track:** Improvement roadmap progress
3. **Monitor:** Quality metrics
4. **Assess:** Risk assessment (section 11)

---

## 📝 Maintaining Architecture Documentation

### When to Update

**Immediately:**
- New ADRs for significant decisions
- Architecture changes
- New subsystems added
- Major refactorings

**Quarterly:**
- Review and update metrics
- Update roadmap progress
- Review ADR status
- Refresh diagrams

**Annually:**
- Comprehensive architecture review
- Update quality attributes
- Revise improvement roadmap
- Archive deprecated ADRs

### How to Contribute

1. **For new decisions:**
   ```bash
   # Create new ADR
   cp decisions/0001-record-architecture-decisions.md \
      decisions/NNNN-your-decision-title.md

   # Edit with your decision
   # Submit PR with ADR
   ```

2. **For diagram updates:**
   - Update C4_DIAGRAMS.md
   - Regenerate images if using PlantUML/Mermaid
   - Submit PR

3. **For architecture review updates:**
   - Update ARCHITECTURAL_REVIEW.md
   - Include metrics and evidence
   - Submit PR

---

## 📚 Additional Resources

### External References

- [C4 Model](https://c4model.com/)
- [Architecture Decision Records](https://adr.github.io/)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Model Context Protocol](https://spec.modelcontextprotocol.io/)

### Internal Documentation

- [Installation Guide](../INSTALLATION.md)
- [Memory System Guide](../MEMORY-SYSTEM.md)
- [MCP Tools Reference](../MCP-TOOLS.md)
- [Agent System](../AGENT-SYSTEM.md)
- [Skills Tutorial](../guides/skills-tutorial.md)

---

## 🤝 Contact

**Architecture Team:**
- Review discussions in GitHub Issues
- Propose ADRs via Pull Requests
- Join architecture discussions in Discord

**Questions?**
- Create an issue with label: `architecture`
- Tag: @architecture-team

---

**Document Revision:** 1.0
**Next Review:** 2026-02-23
**Maintained by:** Architecture Team
