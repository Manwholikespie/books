# Fundamentals of Software Architecture — Operator's Manual

Extracted frameworks, processes, templates, decision tools, and mental models from *Fundamentals of Software Architecture* by Mark Richards & Neal Ford (O'Reilly, 2020).

---

## Core Definitions

**Software Architecture** = Structure + Architecture Characteristics + Architecture Decisions + Design Principles

**Architecture Decision** — a decision that affects structure, nonfunctional characteristics, dependencies, interfaces, or construction techniques (Nygard's *architecturally significant* criteria).

**Design Principle** — a guideline rather than a hard rule (e.g., "prefer async messaging between services where possible").

---

## The Laws of Software Architecture

**First Law:** Everything in software architecture is a trade-off.

*Corollary:* If an architect thinks they have found something that isn't a trade-off, they haven't identified the trade-off yet.

**Second Law:** Why is more important than how.

---

## The 8 Core Expectations of a Software Architect

| # | Expectation |
|---|-------------|
| 1 | Make architecture decisions |
| 2 | Continually analyze the architecture |
| 3 | Keep current with latest trends |
| 4 | Ensure compliance with decisions |
| 5 | Diverse exposure and experience |
| 6 | Have some business domain knowledge |
| 7 | Possess interpersonal skills |
| 8 | Understand and navigate politics |

---

## Technical Breadth vs. Depth Pyramid

```
        /\
       /  \  ← Stuff you KNOW (depth — shrinks as architect)
      /----\
     /      \ ← Stuff you KNOW YOU DON'T KNOW (breadth — grows as architect)
    /--------\
   /          \ ← Stuff you DON'T KNOW YOU DON'T KNOW (unknown unknowns)
  /____________\
```

**Architect priority:** Maximize the middle tier (breadth). The top tier (depth) necessarily shrinks as scope expands.

**Frozen Caveman Anti-Pattern** — an architect who reverts to outdated solutions because past traumas ("we tried that once and it failed") prevent rational evaluation of current options.

**Bottleneck Trap** — architect takes ownership of critical-path code, becoming the team bottleneck. Solution: stay on the critical path but do not own it; do proof-of-concept work, code reviews, and spikes instead.

---

## Architecture Characteristics ("-ilities")

### Three-Criteria Test for an Architecture Characteristic
A concern must meet all three to qualify:
1. Specifies a nondomain design consideration
2. Influences some structural aspect of the design
3. Is critical or important to application success

### Explicit vs. Implicit
- **Explicit** — appears in requirements documentation
- **Implicit** — rarely appears in requirements but is critical (e.g., availability, security, reliability)

### Operational Characteristics

| Characteristic | Definition |
|----------------|------------|
| Availability | How long the system needs to be up |
| Business continuity | Disaster recovery capability |
| Performance | Response time, throughput |
| Recoverability | RTO/RPO after a crash |
| Reliability/safety | Fail-safe behavior |
| Robustness | Handling error and boundary conditions |
| Scalability | Concurrent user/request growth |

### Structural Characteristics

| Characteristic | Definition |
|----------------|------------|
| Configurability | End-user change of software behavior |
| Extensibility | Importance of plugging in new functionality |
| Installability | Ease of installation across platforms |
| Leverageability/reuse | Ability to leverage common components |
| Localization | Multi-language, timezone support |
| Maintainability | Ease of applying changes |
| Portability | Running on multiple platforms |
| Supportability | Logging, debugging, monitoring capability |
| Upgradeability | Ease of upgrade from prior versions |

### Cross-Cutting Characteristics

| Characteristic | Definition |
|----------------|------------|
| Accessibility | Access for differently abled users |
| Archivability | Data deletion/archiving rules |
| Authentication | Identity verification |
| Authorization | Permission management |
| Legal | Legislative constraints |
| Privacy | Data protection |
| Security | Encryption, access control |
| Supportability | Logging, monitoring, debugging |
| Usability/achievability | Training, UI requirements |

**Generic Architecture Anti-Pattern** — designing a system to support every architecture characteristic. Every characteristic adds complexity. Choose the fewest required, then find the "least worst" combination.

---

## Domain Concern → Architecture Characteristic Translation

| Domain Concern (Stakeholder Language) | Architecture Characteristics |
|---------------------------------------|------------------------------|
| Mergers and acquisitions | Interoperability, scalability, adaptability, extensibility |
| Time to market | Agility, testability, deployability |
| User satisfaction | Performance, availability, fault tolerance, testability, deployability |
| Competitive advantage | Agility, testability, deployability, scalability, availability |
| Time and budget | Simplicity, feasibility |

**Buzzword → characteristic translation rules:**
- "We need zero downtime" → availability
- "Lightning fast" → performance
- "I needed it yesterday" → time to market → agility/testability/deployability

---

## Modularity Metrics

### Cohesion
**LCOM (Lack of Cohesion in Methods):** measures how disconnected a class's methods are from each other via shared fields. Lower LCOM = better cohesion.

### Coupling
- **Afferent coupling (Ca)** — number of incoming connections (how many things depend on this module)
- **Efferent coupling (Ce)** — number of outgoing connections (how many things this module depends on)

### Abstractness
```
A = Σma / Σmc
```
Where `ma` = abstract elements (abstract classes/interfaces), `mc` = concrete elements

### Instability
```
I = Ce / (Ce + Ca)
```
Range: 0 (maximally stable) to 1 (maximally unstable)

### Distance from Main Sequence
```
D = | A + I - 1 |
```
Range: 0 (on the main sequence) to 1 (maximally off)

**Zone of Uselessness** — high abstractness, low instability (useless abstract code nobody uses)

**Zone of Pain** — low abstractness, high instability (concrete utility classes everything depends on; hard to change)

---

## Connascence

Two components are connascent if a change in one requires a change in the other to maintain correctness.

### Static Connascence (compile-time)

| Type | Symbol | Description | Example |
|------|--------|-------------|---------|
| Connascence of Name | CoN | Same name for entity | Method name must match caller |
| Connascence of Type | CoT | Same type | Parameter types must match |
| Connascence of Meaning/Convention | CoM/CoC | Agreed meaning of values | `true` means "admin" |
| Connascence of Position | CoP | Same positional order | Positional parameters |
| Connascence of Algorithm | CoA | Same algorithm | Both sides use the same hash |

### Dynamic Connascence (runtime)

| Type | Symbol | Description |
|------|--------|-------------|
| Connascence of Execution | CoE | Order of execution matters |
| Connascence of Timing | CoT | Timing of execution matters |
| Connascence of Values | CoV | Several values must change together |
| Connascence of Identity | CoI | Two components must reference same entity |

### Connascence Properties

| Property | Description |
|----------|-------------|
| **Strength** | How easy it is to refactor. Prefer weaker (CoN > CoT > CoM > CoP > CoA, then dynamic) |
| **Locality** | How close the connascent elements are. Proximity reduces coupling cost. |
| **Degree** | Number of occurrences. Fewer is better. |

### Page-Jones Three Guidelines
1. Minimize overall connascence by breaking the system into encapsulated elements
2. Minimize any residual connascence that crosses encapsulation boundaries
3. Maximize the connascence within any encapsulation boundary

### Weirich's Rules
- **Rule of Degree:** convert strong forms of connascence to weaker forms
- **Rule of Locality:** as the distance between software elements increases, use weaker forms

---

## Architecture Quantum

**Definition:** An independently deployable artifact with high functional cohesion and synchronous connascence.

**Three requirements:**
1. **Independently deployable** — includes all necessary components to function independently
2. **High functional cohesion** — purposefully does something meaningful
3. **Synchronous connascence** — synchronous calls within a quantum or between quanta

**Why it matters:** Different quanta can (and should) have different architecture characteristics. Identify quanta before finalizing architecture style selection.

**Decision:** Does this system require a single set of architecture characteristics, or do different parts need different characteristics? Single set → monolith is viable. Different sets → distributed architecture.

---

## Cyclomatic Complexity

**For a single function:**
```
CC = E - N + 2
```

**General (with connected components P):**
```
CC = E - N + 2P
```

Where `E` = edges (decisions), `N` = nodes (code blocks), `P` = number of connected components

**Thresholds:**
- CC ≤ 10: well-structured, low complexity
- CC 11–20: moderate complexity
- CC > 10 on average across codebase: flag for refactoring

---

## Fitness Functions

**Definition:** Any mechanism that provides an objective integrity assessment of some architecture characteristic or combination of characteristics.

**Types:**

| Type | Triggered by | Example |
|------|-------------|---------|
| Atomic | Single criterion check | ArchUnit test for layering |
| Holistic | Multiple criteria together | Integration test suite |
| Triggered | On demand or event | CI/CD pipeline check |
| Continual | Real-time monitoring | Production monitoring alert |
| Static | Fixed outcome | Code metric threshold |
| Dynamic | Shifting outcome | Percentile-based performance |

**Fitness function for layering (Java — ArchUnit):**
```java
@Test
public void shared_services_should_reside_in_services_layer() {
    classes().that().areAnnotatedWith(SharedService.class)
        .should().resideInAPackage("..services..")
        .because("All shared services used by business objects should reside in the services layer")
        .check(myClasses);
}
```

---

## Architecture Katas Format

Use this template to practice architecture design:

| Section | Contents |
|---------|----------|
| **Description** | Short paragraph describing the company/system |
| **Users** | Expected number and type of users |
| **Requirements** | Functional requirements |
| **Additional Context** | Implicit requirements, constraints, concerns |

---

## Top-Level Partitioning Decision

### Technical Partitioning
Code organized by technical layer (presentation, business, persistence).

**When to use:**
- Workflow-driven systems
- Simple CRUD-heavy applications
- Teams organized by technical specialty

### Domain Partitioning
Code organized by domain (e.g., CatalogCheckout, UpdateInventory).

**When to use:**
- Domain Driven Design environments
- Teams organized by business capability (Conway's Law alignment)
- Systems likely to migrate to distributed

| Criterion | Technical | Domain |
|-----------|-----------|--------|
| Reflects how teams are built? | Often yes | Sometimes |
| Isolates domain complexity? | No | Yes |
| Aligns with bounded contexts? | No | Yes |
| Easy to convert to microservices? | No | Yes |
| Layer of isolation? | Yes | No |

---

## Conway's Law and Inverse Conway Maneuver

**Conway's Law:** Organizations that design systems are constrained to produce designs that are copies of the communication structures of those organizations.

**Inverse Conway Maneuver:** Structure the team to match the desired architecture (not the other way around). If you want microservices, form cross-functional teams aligned to bounded contexts.

---

## Component Identification Process

```
1. Identify initial components
        ↓
2. Assign requirements to components
        ↓
3. Analyze roles and responsibilities
        ↓
4. Analyze architecture characteristics
        ↓
5. Restructure components
        ↓
   (iterate until stable)
```

### Component Discovery Approaches

| Approach | Use When | Description |
|----------|----------|-------------|
| **Actor/Actions** | Traditional systems | Identify actors and what each does; map actions to components |
| **Event Storming** | DDD / microservices | Identify events, work backward to determine components |
| **Workflow Approach** | Business workflows | Identify workflows, then build components around them |

**Entity Trap Anti-Pattern** — creating one component per entity (UserManager, ProductManager, etc.). This models the database schema, not the domain workflows. Avoid.

---

## Architecture Styles: Characteristics Ratings

Star ratings 1 (weak) – 5 (strong). Use to compare candidate styles.

### Layered Architecture

| Characteristic | Rating | Notes |
|----------------|--------|-------|
| Partitioning type | Technical | — |
| Number of quanta | 1 | — |
| Deployability | ★☆☆☆☆ | Single deployment unit |
| Testability | ★★☆☆☆ | Broad test scope |
| Agility | ★★☆☆☆ | Change touches many layers |
| Fault tolerance | ★☆☆☆☆ | Single point of failure |
| Scalability | ★★☆☆☆ | Limited by monolith |
| Performance | ★★☆☆☆ | Each request traverses all layers |
| Simplicity | ★★★★★ | Easy to understand |
| Cost | ★★★★★ | Cheapest to build |

**Open layer** — requests may bypass the layer (acceptable to skip).
**Closed layer** — requests must pass through (no bypass).
**Layers of isolation** — insulates changes in one layer from affecting others.
**Sinkhole Anti-Pattern** — requests pass through layers doing nothing. Acceptable if < 20% of requests. If > 20%, consider open layers or restructure.

### Pipeline Architecture

| Characteristic | Rating | Notes |
|----------------|--------|-------|
| Partitioning type | Technical | — |
| Number of quanta | 1 | — |
| Deployability | ★☆☆☆☆ | — |
| Testability | ★★★☆☆ | Filters are independently testable |
| Agility | ★★★☆☆ | — |
| Simplicity | ★★★★★ | — |
| Cost | ★★★★★ | — |

**Filter types:**

| Filter Type | Description |
|-------------|-------------|
| Producer | Entry point; outbound only |
| Transformer | Transforms input to output |
| Tester | Tests criteria; discards if not met |
| Consumer | Final destination; inbound only |

Pipes are unidirectional. One pipe per filter output (no fan-out unless explicitly designed).

### Microkernel Architecture (Plug-in)

| Characteristic | Rating | Notes |
|----------------|--------|-------|
| Partitioning type | Domain + Technical | — |
| Number of quanta | 1 | Always single quantum |
| Deployability | ★★★☆☆ | — |
| Testability | ★★★★☆ | Core + plug-ins independently testable |
| Agility | ★★★★☆ | — |
| Extensibility | ★★★★★ | — |
| Simplicity | ★★★☆☆ | — |

**Components:**
- **Core system** — minimal functionality to run; stable
- **Plug-in components** — additional isolated functionality
- **Registry** — where core finds plug-ins (in-memory map, DB, discovery service)
- **Contracts** — interface/API between core and plug-in

**Plug-in naming convention:** `app.plug-in.<domain>.<context>`

**Domain/architecture isomorphism:** microkernel is well-suited to systems that require customization. The shape of the pattern matches the shape of the problem.

### Service-Based Architecture

| Characteristic | Rating | Notes |
|----------------|--------|-------|
| Partitioning type | Domain | — |
| Number of quanta | 1 to many | Typically 1 per domain service |
| Deployability | ★★★★☆ | Services deploy independently |
| Testability | ★★★★☆ | — |
| Agility | ★★★★☆ | — |
| Fault tolerance | ★★★★☆ | — |
| Reliability | ★★★★★ | ACID transactions still available |
| Scalability | ★★★☆☆ | Coarse-grained services limit fine scaling |
| Simplicity | ★★★★☆ | — |
| Cost | ★★★★☆ | — |

**Key characteristics:**
- 4–12 coarse-grained domain services (not micro)
- Single shared database (or logically partitioned) — ACID transactions preserved
- API layer optional (or thin)
- Services typically not containerized
- No distributed transaction problems

**Database partitioning technique:** shared library (JAR) with table ownership per service. Single deployment of schema.

### Event-Driven Architecture

| Characteristic | Rating | Notes |
|----------------|--------|-------|
| Partitioning type | Technical | — |
| Number of quanta | 1 to many | — |
| Deployability | ★★★☆☆ | — |
| Testability | ★★☆☆☆ | Hard to test async flows |
| Agility | ★★★☆☆ | — |
| Fault tolerance | ★★★★★ | — |
| Scalability | ★★★★★ | — |
| Performance | ★★★★★ | — |
| Simplicity | ★☆☆☆☆ | Complex by nature |

#### Broker Topology vs. Mediator Topology

| Criterion | Broker | Mediator |
|-----------|--------|----------|
| **Workflow control** | None — emergent | Explicit — mediator controls |
| **Error handling** | Difficult | Easier (mediator tracks state) |
| **Coupling** | Highly decoupled | Coupled to mediator |
| **Scalability** | Extremely high | High |
| **Performance** | Extremely high | Moderate |
| **Single point of failure** | None | Mediator can be SPOF |
| **Use when** | Simple, high-performance event flows | Complex workflow coordination |

#### Event-Driven vs. Request-Based

| Criterion | Event-Based | Request-Based |
|-----------|-------------|---------------|
| Best for | Complex, dynamic user processing | Simple, well-defined user processing |
| Data freshness | Eventual consistency | High consistency |
| Error handling | Complex | Simple |
| Processing | Event streams | Request/response |
| Scalability | High | Medium |
| Coupling | Loose | Moderate |

#### Data Loss Prevention in EDA

| Technique | Description |
|-----------|-------------|
| Persistent message queues | Messages survive broker restart |
| Client acknowledge mode | Broker retains message until client ACKs |
| Last-participant support (LPS) | Message not removed until last consumer ACKs |

#### Request-Reply in EDA

Two options for correlation:
1. **Correlation ID** — event includes a correlation ID; reply event carries same ID; caller polls or subscribes for responses with that ID
2. **Temporary queue** — create a temporary reply-to queue; include name in message; delete queue after response received

#### Workflow Event Pattern
For long-running processes in broker topology: use a **workflow processor** component that owns state and routes events until workflow completes.

#### Stamp Coupling
Problem: event passes entire data object when only a subset is needed, creating unnecessary coupling.

Solutions:
1. Create field contracts per event channel
2. Use internal messaging endpoints (internal events carry full objects; external carry minimal)
3. API layer transforms between internal and external

### Space-Based Architecture

| Characteristic | Rating | Notes |
|----------------|--------|-------|
| Partitioning type | Domain + Technical | — |
| Number of quanta | 1 to many | — |
| Deployability | ★★★☆☆ | — |
| Testability | ★☆☆☆☆ | Hard to test distributed caching |
| Agility | ★★★★☆ | — |
| Fault tolerance | ★★★★☆ | — |
| Scalability | ★★★★★ | — |
| Elasticity | ★★★★★ | — |
| Performance | ★★★★★ | — |
| Simplicity | ★☆☆☆☆ | Most complex style |
| Cost | ★☆☆☆☆ | Very expensive |

**Components:**
- **Processing units** — application logic + in-memory data grid
- **Virtualized middleware:**
  - Messaging grid — routes requests to processing units
  - Data grid — manages data synchronization between units
  - Processing grid — (optional) mediates multi-processing-unit workflows
  - Deployment manager — manages dynamic scaling
- **Data pumps** — async data updates from processing unit to database
- **Data writers** — write data pump changes to database
- **Data readers** — read database into memory on startup

**Collision Rate Formula:**
```
CollisionRate = N × (UR² / S) × RL
```
Where:
- `N` = number of processing units
- `UR` = update rate (updates per second per unit)
- `S` = cache size (records in cache)
- `RL` = record lock time (seconds)

**Near-cache vs. full replicated cache:** near-cache keeps a subset of data local to a processing unit (smaller memory footprint); full replicated cache holds all data in every unit (higher collision risk, faster reads).

#### Replicated vs. Distributed Caching Decision

| Criterion | Replicated | Distributed |
|-----------|------------|-------------|
| Optimization | Performance | Consistency |
| Cache size | Small (<100 MB typical) | Large (any size) |
| Type of data | Relatively static | Highly volatile |
| Update frequency | Low | High |
| Fault tolerance | High (copies everywhere) | Low (single shard) |

### Orchestration-Driven SOA (Historical Reference)

**Service taxonomy:**
1. **Business services** — coarse-grained, define domain operations (e.g., ExecuteTrade)
2. **Enterprise services** — implement business services; reusable across business services
3. **Application services** — single-application-context services; not shared
4. **Infrastructure services** — operational concerns (logging, monitoring, auth)
5. **Orchestration engine** — central coordinator for all service calls

**Why it failed:**
- Extreme technical partitioning created too many dependencies
- Shared nothing goal broken by shared databases and object models
- Reuse over all else led to impossible coupling
- Single orchestration engine = single point of failure and bottleneck

### Microservices Architecture

| Characteristic | Rating | Notes |
|----------------|--------|-------|
| Partitioning type | Domain | — |
| Number of quanta | Many | One per service (ideally) |
| Deployability | ★★★★★ | — |
| Testability | ★★★★★ | — |
| Agility | ★★★★★ | — |
| Fault tolerance | ★★★★☆ | — |
| Scalability | ★★★★★ | — |
| Elasticity | ★★★★★ | — |
| Performance | ★★☆☆☆ | Network overhead is costly |
| Simplicity | ★☆☆☆☆ | — |
| Cost | ★☆☆☆☆ | — |

**Core philosophy:** duplication over coupling. Prefer two copies of logic in separate services over coupling them together.

**Bounded context** — each service models a domain or subdomain; owns its own data store; no shared schemas; no shared databases as integration points.

#### Granularity Guidelines

Use these three factors to find the right service boundary:

| Factor | Question to ask |
|--------|----------------|
| **Purpose** | Does this service have a single, significant, cohesive behavior? |
| **Transactions** | Do entities in this service naturally participate in the same transactions? |
| **Choreography** | Does this service require heavy communication with others to function? (If yes, consider bundling back.) |

**Rule:** Don't do transactions across services — fix granularity instead. Cross-service transactions indicate services are too fine-grained.

#### Communication Styles

**Protocol-aware heterogeneous interoperability** — services know which protocol to use to call each other; polyglot platforms supported; services call each other directly.

- **Synchronous:** REST, gRPC — simpler, use by default
- **Asynchronous:** messaging/events — use when necessary (performance, different scale requirements)

**Rule:** Use synchronous by default, asynchronous when necessary.

#### Choreography vs. Orchestration

| Criterion | Choreography | Orchestration |
|-----------|-------------|---------------|
| Central coordinator | No | Yes (mediator service) |
| Coupling | Minimal | Coupled to mediator |
| Error handling | Complex | Easier (mediator tracks state) |
| Workflow complexity | Gets unwieldy for complex flows | Better for complex workflows |
| Architecture philosophy | Preserves bounded context | Pragmatic compromise |

**Front Controller Anti-Pattern** — a nominally choreographed service accumulates mediator responsibilities. Symptom: one service calls many others in sequence. Solution: extract a dedicated mediator/orchestrator service.

#### Operational Reuse: Sidecar Pattern

```
[Service A] + [Sidecar: logging, monitoring, circuit breaker]
[Service B] + [Sidecar: logging, monitoring, circuit breaker]
...
       ↓ connected via
   [Service Plane / Service Mesh]
       ↓ provides
   [Unified operational console]
```

Sidecar is owned by shared infrastructure team. Updates push to all services simultaneously.

#### Saga Pattern (Distributed Transactions)

Only when absolutely unavoidable — use sparingly.

```
Mediator
  ├─→ Service A (pending)
  ├─→ Service B (pending)
  └─→ Service C (pending)
        ↓ all succeed?
  Mediator → commit all
        ↓ one fails?
  Mediator → compensating transaction to all succeeded services
```

**Compensating transaction:** each operation has a corresponding undo. Complexity roughly doubles design/implementation/debugging effort.

**Rule:** "A few transactions across services is sometimes necessary; if it's the dominant feature of the architecture, mistakes were made."

#### Microservices Frontend Patterns

| Pattern | Description | Use when |
|---------|-------------|----------|
| Monolithic frontend | Single UI calls through API layer | Cost-constrained, simpler systems |
| Microfrontends | Each service emits its own UI component; frontend composes them | Full domain isolation desired; DDD teams |

---

## 8 Fallacies of Distributed Computing

| # | Fallacy |
|---|---------|
| 1 | The network is reliable |
| 2 | Latency is zero |
| 3 | Bandwidth is infinite |
| 4 | The network is secure |
| 5 | The topology never changes |
| 6 | There is one administrator |
| 7 | Transport cost is zero |
| 8 | The network is homogeneous |

---

## Architecture Style Selection Process

### Step 1: Determine Monolith vs. Distributed
Single set of architecture characteristics needed → monolith viable.
Multiple distinct sets needed for different parts → distributed required.

### Step 2: Where Should Data Live?
- Monolith: single or few relational databases
- Distributed: which services persist data? how does data flow?

### Step 3: Communication Style
- Default: synchronous
- Use async when: different scale requirements, reliability buffers needed, performance optimization required

### Decision Criteria Checklist

| Criterion | Questions to answer |
|-----------|-------------------|
| Domain | What are the major domain areas? How coupled are they? |
| Architecture characteristics | What "-ilities" are required? Do different parts need different characteristics? |
| Data architecture | Existing schemas? Shared DB requirements? |
| Organizational factors | Budget? Merger plans? Cloud vendor constraints? |
| Team/process factors | Agile maturity? Ops maturity? Team size? |
| Domain/architecture isomorphism | Does the problem domain's shape match an architecture style's shape? |

### Domain/Architecture Isomorphism Table

| Problem domain shape | Well-matched style |
|---------------------|--------------------|
| High customization requirement | Microkernel |
| Discrete, parallel processing units | Space-based |
| Simple pipe-and-filter data transformations | Pipeline |
| Highly decoupled domain events | Broker EDA / Microservices |
| Coarse domain services, ACID needed | Service-based |
| Tightly coupled multipage workflows | Layered / Service-based (not microservices) |

---

## Architecture Decision Records (ADR)

### Three Decision Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| **Covering Your Assets** | Deferring decisions out of fear of being wrong | Wait until the last responsible moment; collaborate continuously with dev teams |
| **Groundhog Day** | Decision keeps being re-debated because no one knows why it was made | Document both technical and business justification |
| **Email-Driven Architecture** | Decision gets lost in email threads | Single system of record (wiki/doc); email only context + link, not the decision itself |

### Email Communication Rule
Email body should say: "I've made an important decision regarding [context] that directly impacts you. Please see the decision at [link]."

Do not include the decision in the email body.

### ADR Template

```
Title: [Sequential number]. [Short phrase describing decision]

Status: [Proposed | Accepted | Superseded by ADR-NN | RFC, Deadline DD-MON-YYYY]

Context:
[Describe the situation forcing this decision. What problem needs solving?
What alternatives exist?]

Decision:
[State the decision in affirmative, commanding voice:
"We will use X because..."
Include both technical AND business justification.]

Consequences:
[Both positive and negative impacts.
Include trade-off analysis.
Reference any characteristics that improve or degrade.]

Compliance:
[How will this decision be measured and governed?
Manual or automated fitness function?
If automated: specify the test, location, and execution timing.]

Notes:
Original author:
Approval date:
Approved by:
Superseded date:        [if applicable]
Last modified date:
Modified by:
Last modification:
```

### ADR Status Lifecycle

```
Draft / RFC → Proposed → Accepted
                              ↓
                         Superseded by ADR-NN
```

**Superseded status rule:** always link both ways. ADR-42 says "Superseded by 68." ADR-68 says "Accepted, supersedes 42."

### ADR Approval Criteria (Self-Approval Gate)
Automatically require higher approval when any of these apply:
- Cost exceeds threshold (e.g., >€5,000 — set per organization)
- Cross-team impact
- Security implications

### ADR Storage Directory Structure

```
/architecture-decisions/
  /application/
    /common/          ← Applies to all applications
    /[app-name]/      ← Application-specific
  /integration/       ← Between systems/services
  /enterprise/        ← Global, all systems
```

### Architecturally Significant Decisions (Nygard's Five Factors)
A decision is architecturally significant if it affects:
1. **Structure** — patterns or styles of architecture
2. **Nonfunctional characteristics** — "-ilities" that matter
3. **Dependencies** — coupling points between components/services
4. **Interfaces** — how services are accessed, contracts, versioning
5. **Construction techniques** — platforms, frameworks, tools, processes

---

## Risk Analysis Framework

### Risk Matrix

```
                    IMPACT
                 Low(1) Med(2) High(3)
              ┌───────┬───────┬───────┐
LIKELIHOOD    │       │       │       │
  Low(1)      │   1   │   2   │   3   │
              ├───────┼───────┼───────┤
  Med(2)      │   2   │   4   │   6   │
              ├───────┼───────┼───────┤
  High(3)     │   3   │   6   │   9   │
              └───────┴───────┴───────┘

1-2: Low risk (green)
3-4: Medium risk (yellow)
6-9: High risk (red)
```

**Usage rule:** Consider impact dimension first, likelihood second.

**Unknown technology rule:** Always assign highest risk (9) for unproven or unknown technologies — the risk matrix cannot be applied.

### Risk Assessment Report Format

| Domain/Service | Availability | Scalability | Data Integrity | Performance | Total |
|----------------|-------------|-------------|----------------|-------------|-------|
| Service A | 3 | 6+ | 2 | 4 | 15↑ |
| Service B | 1 | 2 | 6- | 1 | 10↓ |

**Direction indicators:**
- `+` (green) = risk improving
- `-` (red) = risk worsening
- No sign = stable
- Arrow + trend number (e.g., `→4`) = clearest unambiguous direction

**Filtering:** Present only high-risk areas to executives. Full report for working sessions.

### Risk Storming Process

**Three activities:**

#### 1. Identification (individual, non-collaborative)
1. Architect sends invitation 1–2 days before with: architecture diagram, risk dimension being analyzed, date/location
2. Each participant individually analyzes architecture using risk matrix
3. Participants prepare color-coded Post-it notes (green=low, yellow=medium, red=high) with risk number

**Rule:** Restrict each session to one dimension. Multiple dimensions create confusion.

#### 2. Consensus (collaborative)
1. All participants place Post-it notes on architecture diagram
2. Areas of agreement need no discussion
3. Discuss disagreements — ask "why?" of outlier ratings
4. Reach consensus on final risk qualification

#### 3. Mitigation (collaborative)
1. Address each risk area collaboratively
2. Propose architecture changes/enhancements
3. Assess cost of mitigation
4. Negotiate with stakeholders: risk vs. cost
5. Document changes in updated architecture diagram

### Risk Storming Dimensions
Common risk dimensions to analyze (one per session):
- Availability
- Scalability / Elasticity
- Security
- Data integrity / Data loss
- Performance
- Single points of failure
- Unproven technology

### Agile Story Risk Analysis
Apply the same risk matrix to user stories:
- Impact dimension: impact if story is NOT completed in iteration
- Likelihood dimension: likelihood story will not be completed

---

## Diagramming Guidelines

### Diagram Tools — Required Feature Checklist
- [ ] Layer support (show/hide groups of elements)
- [ ] Stencil/template library
- [ ] Magnet-based line connections
- [ ] Export in multiple formats

### Diagramming Standards

| Standard | Best for | Limitations |
|----------|----------|-------------|
| UML | Class and sequence diagrams | Largely fallen out of use; committee-designed bloat |
| C4 | Monolithic architectures; container/component relationships | Less suited to distributed/microservices |
| ArchiMate | Enterprise architecture across business domains | "As small as possible" — may miss edge cases |

**C4 levels:** Context → Container → Component → Class

### Universal Diagram Conventions

| Element | Convention |
|---------|------------|
| Solid lines | Synchronous communication |
| Dotted lines | Asynchronous communication |
| 3D boxes | Deployable artifacts |
| Rectangles | Containership/grouping |
| Arrows | Direction of data/control flow |

### Diagram Quality Checklist
- [ ] All elements have titles
- [ ] Lines have directional arrows where flow matters
- [ ] Lines are thick enough to see
- [ ] Colors used consistently (include key if non-standard)
- [ ] Key present if any shapes are ambiguous
- [ ] Representational consistency: always show context before drill-down

**Representational consistency:** before showing a detailed view of any part of the architecture, first show the full topology with the zoomed-in area highlighted.

**Irrational Artifact Attachment Anti-Pattern** — the more time spent on a diagram, the more irrationally attached to it the creator becomes. Use low-fidelity artifacts early (whiteboards, tablets) to allow revision without attachment.

---

## Presentation Techniques

### Manipulating Time
- **Transitions** — between slides (use distinct transitions to signal topic changes)
- **Animations** — within slides (use dissolve transitions to hide slide boundaries within a single thought)
- **Incremental builds** — reveal portions of a diagram progressively; maintain suspense

### Anti-Patterns to Avoid

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| **Bullet-Riddled Corpse** | Every slide is speaker notes; audience reads ahead | Use graphics + incremental builds instead of bullets |
| **Cookie-Cutter** | Ideas padded to fill a slide | Ideas don't have a word count; use multi-slide story |

### Two Information Channels
Presenters have: (1) verbal channel, (2) visual channel.
Overloading one (text on screen + reading it aloud) starves the other.

**Invisibility pattern:** insert a blank black slide to redirect all attention to the speaker.

### Infodecks vs. Presentations

| Type | Used how | Time elements | Content |
|------|----------|---------------|---------|
| Infodeck | Emailed, self-read | None needed | Comprehensive; standalone |
| Presentation | Projected; live presenter | Animations + transitions | Half the story; presenter is the other half |

---

## Making Teams Effective

### Architect Personality Types

| Type | Boundary created | Behavior |
|------|-----------------|---------|
| **Control Freak** | Too tight | Dictates class design, method length, library choices; steals the art of programming from developers |
| **Armchair Architect** | Too loose | Never around; disconnected from team; architecture diagrams too high-level to be useful |
| **Effective Architect** | Just right | Appropriate constraints; mentors; guides; removes roadblocks |

### How Much Control? — Elastic Leadership Scoring

For each factor, score from –20 (armchair) to +20 (control freak). Sum for overall guidance.

| Factor | More Control (+20) | Less Control (–20) |
|--------|-------------------|-------------------|
| Team familiarity | New team members | Team knows each other well |
| Team size | Large (>12) | Small (≤4) |
| Overall experience | Mostly junior | All experienced |
| Project complexity | High complexity | Relatively simple |
| Project duration | Long (>1 year) | Short (<3 months) |

**Accumulated score interpretation:**
- Large positive: act as closer to control freak (mentor/coach heavily)
- Large negative: act closer to armchair architect (let team self-organize)
- Near zero: balanced involvement

**Note on duration:** longer projects need more control because teams become complacent. Shorter projects need less — urgency self-governs.

### Team Warning Signs (Team Too Large)

| Warning Sign | Description |
|-------------|-------------|
| **Process loss (Brook's Law)** | Adding people slows the project. Symptom: frequent merge conflicts. |
| **Pluralistic ignorance** | Everyone agrees to (but privately rejects) a norm. Symptom: no one speaks up during decisions. |
| **Diffusion of responsibility** | Confusion about who owns what. Things get dropped. |

**Optimal team size:** 4–12 developers. Under 4 = possibly under-resourced. Over 12 = look for process loss, pluralistic ignorance, diffusion of responsibility.

### Developer Code Completion Checklist

Good candidates for inclusion:
- [ ] Coding and formatting standards not covered by automated tools
- [ ] Frequently overlooked items (absorbed/swallowed exceptions)
- [ ] Project-specific annotations applied (e.g., `@SharedService`, `@ServiceEntrypoint`)
- [ ] Code cleanup and formatting run from IDE
- [ ] Verify public methods only call `setFailure()` (or equivalent project rule)

**Remove items that can be automated.** Checklists grow to uselessness if not pruned.

### Unit and Functional Testing Checklist

Good candidates for inclusion:
- [ ] Special characters in text and numeric fields
- [ ] Minimum and maximum value ranges
- [ ] Unusual and extreme test cases
- [ ] Missing or null fields
- [ ] Negative values where only positive expected
- [ ] [Add each bug found in QA that wasn't caught by tests]

**Remove items that have been converted to automated tests.**

### Software Release Checklist

Good candidates for inclusion:
- [ ] Configuration changes in servers or external config servers
- [ ] Third-party libraries added to project (JAR, DLL, etc.)
- [ ] Database updates and corresponding migration scripts
- [ ] [Add one entry for each failed deployment's root cause]

**Update after every failed deployment.** This checklist should be the most volatile artifact on the project.

### Checklist Rules
1. Only use for processes that are: non-procedural (no dependent ordering), error-prone, frequently missed
2. Don't create checklists for everything (law of diminishing returns)
3. Keep them as small as possible
4. State the obvious — obvious items are most often skipped
5. Automate anything automatable, then remove from checklist
6. Use the **Hawthorne Effect**: inform team that checklists will be spot-checked

### Library Governance Framework

Three-tier classification for third-party libraries:

| Category | Examples | Decision authority |
|----------|----------|-------------------|
| Special purpose | PDF rendering, barcode scanning | Developer can decide |
| General purpose | Apache Commons, Guava | Developer recommends; architect approves |
| Framework | Hibernate, Spring | Architect decision only |

**Gate questions developers must answer for any new library:**
1. Are there any overlaps with existing functionality?
2. What is the justification (technical AND business)?

---

## Negotiation and Leadership

### Negotiation Techniques

#### With Business Stakeholders

| Technique | When to use |
|-----------|-------------|
| **Translate buzzwords** | "Zero downtime" = availability; "lightning fast" = performance; "I needed it yesterday" = time to market |
| **Gather information before negotiating** | Know the specifics; translate "five nines" into "5 min 35 sec downtime/year" |
| **Divide and conquer** | Does the entire system need five nines, or just one component? Reduce scope of requirement |
| **State cost and time last** | Lead with technical justification; use cost only as final persuader |

#### Availability Nines Reference Table

| Availability | Downtime/year | Downtime/day |
|-------------|--------------|-------------|
| 90% (1 nine) | 36 days 12 hrs | 2.4 hrs |
| 99% (2 nines) | 87 hrs 46 min | 14 min |
| 99.9% (3 nines) | 8 hrs 46 min | 86 sec |
| 99.99% (4 nines) | 52 min 33 sec | 7 sec |
| 99.999% (5 nines) | 5 min 35 sec | 1 sec |
| 99.9999% (6 nines) | 31.5 sec | 86 ms |

#### With Other Architects
- **Demonstration defeats discussion** — run a comparison in a production-like environment rather than arguing
- **Calm leadership wins** — stop negotiations that get too personal; reengage later

#### With Developers
- **Justify before demanding:** state the reason first; developer will hear it before their defensive response
- **Collaborative language:** "Have you considered X?" instead of "You must do X"
- **Have them arrive at the solution themselves:** propose trying their approach; either they discover the flaw or they find a better solution (both are wins)
- **Turn requests into favors:** "I'm in a bind, could you help me out?" + use their name

**Ivory Tower Architect Anti-Pattern** — dictates decisions from on high without engaging with developers. Leads to loss of respect and team breakdown.

### The 4 C's of Architecture (Leadership Framework)

| C | Description |
|---|-------------|
| **Communication** | Clear, concise, intentional messaging |
| **Collaboration** | Working with developers and stakeholders to form solutions together |
| **Clarity** | Avoid accidental complexity; make the complex understandable |
| **Conciseness** | Say what needs to be said; no more |

**Accidental complexity** — complexity introduced unnecessarily to prove an architect's value or ensure job security. Essential complexity is unavoidable; accidental complexity is the architect's failure.

### Pragmatic + Visionary Balance

```
Visionary ←────────────────→ Pragmatic

         ↑
  Find this balance
```

**Visionary:** planning for the future with imagination; strategic thinking.

**Pragmatic:** account for budget, timeline, team skill set, trade-offs, technical limitations.

**Test:** if a solution is theoretically elegant but the team cannot implement it within constraints, it fails the pragmatic test.

### Leading by Example (Not by Title)

| Behavior | Effect |
|----------|--------|
| Ask "have you considered X?" | Collaborative; invites input |
| Use developer's name | Familiarity and respect |
| Take meetings for tech leads | Protects developer flow |
| Host brown-bag lunches | Demonstrates expertise; builds respect |
| Sit with the team | Signals availability and team membership |
| Walk around if separate floor | Visibility builds trust |
| Ask meeting organizer "why am I needed?" | Filters unnecessary attendance |

**Developer flow:** state of maximum creativity and engagement. Schedule meetings at day-start, post-lunch, or end-of-day. Never interrupt peak flow hours.

**Meeting types:**
- Imposed upon (invited) — ask for agenda; attend only relevant portions; be selective
- Imposed by (architect calls) — always ask: is this more important than pulling people away from their work? Use email first.

---

## Career Development Frameworks

### The 20-Minute Rule

Spend at least 20 minutes every working day on technical breadth.
Best time: first thing in the morning, before checking email.
Do not save it for lunch or evenings — it won't happen.

**Resources to rotate through:**
- InfoQ, DZone, ThoughtWorks Technology Radar
- Conference talks and podcasts
- Google unfamiliar buzzwords (move "don't know you don't know" → "know you don't know")

### Technology Radar Framework

**Four quadrants:**
1. Tools (IDEs, integration tools)
2. Languages and frameworks
3. Techniques (practices, engineering processes)
4. Platforms (databases, cloud, OS)

**Four rings (outer to inner):**

| Ring | Meaning for organization | Personal radar meaning |
|------|--------------------------|----------------------|
| **Hold** | Don't start new work with this | Stop this habit/technology; avoid for new projects |
| **Assess** | Worth exploring; understand impact | Promising; haven't assessed yet; in staging queue |
| **Trial** | Worth pursuing; pilot it | Actively researching; running spike experiments |
| **Adopt** | ThoughtWorks strongly recommends | Most excited about; best practice for this problem |

**Treat technology portfolio like a financial portfolio: diversify.**

### Social Network Strategy for Technical Breadth

| Link type | Description | Value |
|-----------|-------------|-------|
| **Strong links** | Family, coworkers, daily contacts | Know everything you know — limited new signal |
| **Weak links** | Occasional acquaintances | Novel ideas, new job opportunities, emerging technologies |
| **Potential links** | People not yet met | Greatest discovery potential |

Follow technologists whose judgment you respect on social media. This builds weak links at scale — the highest-signal source for new technologies to assess.

---

## Architecture Style Quick-Reference Comparison

| Style | Quanta | Partitioning | Best for | Weakest at |
|-------|--------|-------------|----------|------------|
| Layered | 1 | Technical | Simple CRUD apps, cost-constrained | Agility, testability |
| Pipeline | 1 | Technical | ETL, transformations, data flows | Fault tolerance |
| Microkernel | 1 | Domain + Technical | Customizable products, plug-in ecosystems | Scalability |
| Service-Based | 1–many | Domain | ACID needs + some agility; coarse services | Elasticity |
| Event-Driven | 1–many | Technical | High throughput, async workflows | Testability, simplicity |
| Space-Based | 1–many | Domain + Technical | Extreme scalability/elasticity, variable load | Cost, testability, simplicity |
| SOA (legacy) | 1 | Technical | (historical only — enterprise reuse) | Everything (avoid) |
| Microservices | Many | Domain | Highest agility/scalability; team autonomy | Performance, cost, complexity |

---

## Key Rules and Formulas Quick Reference

| Name | Formula / Rule |
|------|---------------|
| Abstractness | `A = Σma / Σmc` |
| Instability | `I = Ce / (Ce + Ca)` |
| Distance from Main Sequence | `D = |A + I - 1|` |
| Cyclomatic Complexity (single) | `CC = E - N + 2` |
| Cyclomatic Complexity (general) | `CC = E - N + 2P` |
| Space-based collision rate | `CollisionRate = N × (UR² / S) × RL` |
| First Law | Everything is a trade-off |
| Second Law | Why > How |
| Sinkhole threshold | < 20% of requests are pure pass-through = acceptable |
| Service-Based service count | 4–12 domain services |
| Microservices transaction rule | Don't do transactions across services — fix granularity instead |
| Communication default | Synchronous; async only when necessary |
| Team size (warning) | > 12 = watch for process loss, pluralistic ignorance, diffusion of responsibility |
| Complexity threshold | CC > 10 on average = flag for refactoring |
| Risk: unknown tech | Always assign 9 (highest risk) |
| ADR justification | Must include both technical AND business justification |
| Architecture max characteristics | Choose fewest required; find "least worst" combination |

---

## Anti-Patterns Master List

| Anti-Pattern | Chapter | Description |
|-------------|---------|-------------|
| Frozen Caveman | 2 | Reverting to outdated solutions due to past traumas |
| Bottleneck Trap | 2 | Architect takes critical-path code ownership |
| Generic Architecture | 4 | Designing to support every architecture characteristic |
| Entity Trap | 8 | One component per database entity — models schema not domain |
| Big Ball of Mud | 9 | No structure; ad hoc growth; the absent architecture |
| Sinkhole | 10 | Requests passing through layers doing nothing (>20% = problem) |
| Covering Your Assets | 19 | Deferring decisions out of fear |
| Groundhog Day | 19 | Decision re-debated because justification was never documented |
| Email-Driven Architecture | 19 | Decisions lost in email threads |
| Irrational Artifact Attachment | 21 | Over-attachment to a polished artifact; prevents revision |
| Bullet-Riddled Corpse | 21 | Slide decks that are just speaker notes |
| Cookie-Cutter | 21 | Ideas padded to fill exactly one slide |
| Control Freak | 22 | Too many constraints; steals programming from developers |
| Armchair Architect | 22 | Disconnected from team; too-high-level diagrams |
| Ivory Tower Architect | 23 | Dictates decisions without engaging with developers |
| Front Controller | 17 | Choreographed service becomes de facto mediator for complex flow |
| Accidental Complexity | 23 | Unnecessary complexity to prove value or ensure job security |
