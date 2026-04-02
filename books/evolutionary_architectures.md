# Building Evolutionary Architectures (2nd Ed.) — Templates, Frameworks & Processes

---

## Part I: Core Definition and Framework

### The Central Definition

> An **evolutionary software architecture** supports *guided*, *incremental* change across *multiple dimensions*.

Three required properties:

| Property | What it means |
|---|---|
| **Guided** | Changes are constrained by objective fitness functions that protect important architectural characteristics |
| **Incremental** | Both development and deployment happen in small steps; scope of change is small |
| **Multiple Dimensions** | Technical, data, security, and operational concerns all evolve together |

### Architectural Dimensions

Every project must identify which dimensions it wants to protect. Common dimensions:

| Dimension | Scope |
|---|---|
| **Technical** | Frameworks, libraries, implementation languages |
| **Data** | Database schemas, table layouts, optimization |
| **Security** | Security policies, guidelines, vulnerability tooling |
| **Operational/System** | Mapping to physical/virtual infrastructure: servers, clusters, cloud resources |

---

## Part II: Fitness Functions

### Definition

> An **architectural fitness function** is any mechanism that provides an objective integrity assessment of some architectural characteristic(s).

Fitness functions are to architecture characteristics as unit tests are to the domain. They do not form a single framework — they encompass monitors, code metrics, chaos engineering tools, architecture testing frameworks, and security scanners.

**Key rule:** A measurement only becomes a fitness function when an *objective measure* is defined and fast feedback is provided for violations. Simply using a monitor is not a fitness function; attaching an alert to a specific threshold converts it into one.

### Fitness Function Categories

#### Category 1: Scope

| Type | Definition | Example |
|---|---|---|
| **Atomic** | Runs against a singular context; tests one architectural aspect | ArchUnit cycle check on a single package |
| **Holistic** | Runs against shared context; tests combinations of architectural aspects | Caching + security staleness test run together |

#### Category 2: Cadence

| Type | Definition | When to use |
|---|---|---|
| **Triggered** | Runs on a specific event (commit, deployment, QA run) | Standard testing; most governance checks |
| **Continual** | Executes constant verification (e.g., using synthetic transactions) | Transaction speed, real-world behavior monitoring |
| **Temporal** | Fires based on time elapsed | Encryption library update reminders; break-upon-upgrade tests for back-ported features |

**Synthetic transactions:** Requests tagged with a flag that follow normal processing paths but do not commit as real transactions. Used to measure real-world behavior while production traffic runs.

#### Category 3: Result

| Type | Definition |
|---|---|
| **Static** | Fixed result — binary pass/fail, number range, set membership |
| **Dynamic** | Result depends on runtime context (e.g., allowable latency scales with concurrent user count) |

Note: *dynamic* and *objective* are not mutually exclusive — a fitness function can use dynamic inputs and still produce an objective outcome.

#### Category 4: Invocation

| Type | When appropriate |
|---|---|
| **Automated** | Default; wire into CI/deployment pipeline |
| **Manual** | Required for legal compliance, exploratory testing, or regulatory audit stages |

#### Category 5: Proactivity

| Type | Definition |
|---|---|
| **Intentional** | Written at project inception as part of formal governance |
| **Emergent** | Added during development when new architectural stress points appear |

### Who Writes and Maintains Fitness Functions

- Architects define fitness functions for architecture characteristics
- Both architects and developers maintain them
- Passing fitness functions are an objective measure of architecture fitness
- Developers must understand the *purpose* of each function so they can repair violations
- Post results visibly so the team keeps them in mind during daily work

### Fitness Function Decision Guide: Triggered vs. Continuous

```
Is the governance concern a security issue or something requiring
immediate detection?
├── YES → Use CONTINUOUS (real-time monitors + alerts)
└── NO → Is the overhead of runtime monitoring acceptable?
          ├── YES → CONTINUOUS is fine
          └── NO → Use TRIGGERED (harvest logs on a schedule)
```

**Trade-off summary:**

| | Triggered (log-based) | Continuous (monitor-based) |
|---|---|---|
| Runtime overhead | None | Small |
| Detection lag | Up to cadence interval | Immediate |
| Best for | Structural governance | Security, critical correctness |

### System-Wide Fitness Function

A **system-wide fitness function** is the collection of all individual fitness functions. It does not produce a single numeric score but provides a unified language for comparing and prioritizing trade-offs between competing architectural characteristics (e.g., performance vs. security).

### Converting a Metric into a Fitness Function

To convert an existing measurement into a fitness function:
1. Define a specific objective threshold (not just a measurement)
2. Attach fast feedback — a build failure or alert — when the threshold is violated
3. Wire the check into continuous verification (deployment pipeline, monitor alert, etc.)

---

## Part III: Deployment Pipelines and Incremental Change

### Deployment Pipeline Stages (General Pattern)

A deployment pipeline listens for changes and runs increasingly sophisticated verification steps:

1. **Build / Unit tests** — replicate CI behavior; run unit and functional tests
2. **Containerize and deploy** — build container images; deploy to dynamic test environment
3. **Atomic fitness functions** — scalability tests, security scans, code metrics, audit flags
4. **Holistic fitness functions** — consumer-driven contracts, cross-service integration tests
5. **Manual stages (if required)** — security review, regulatory audit, legal approval
6. **Deploy to production** — automated only after all upstream stages succeed

### Fan-Out / Fan-In Pattern

Use when a change must be verified against multiple contexts in parallel:

```
                  ┌─ Test: current production state ─┐
Change committed → FORK                              JOIN → Deploy
                  └─ Test: future state changes ─────┘
```

Benefits: saves time; detects regressions in production while validating new behavior.

### Feature Toggles

A **feature toggle** is a conditional in code (environment variable or config value) that enables or disables a feature, or switches between two implementations. Used to:
- Deploy to production without exposing changes to users prematurely
- Enable QA in production (route toggle access to QA team only)
- Perform canary releases (route to a small subset of users)
- Make decisions reversible

**Warning:** Remove feature toggles aggressively once their purpose is fulfilled. Reusing old toggles for new purposes is a documented failure mode.

### Consumer-Driven Contracts

A **consumer-driven contract** is a fitness function pattern for integration architecture:

1. Consumer team writes a test suite covering what they need from the provider
2. Consumer hands these tests to the provider
3. Provider runs consumer tests in their pipeline at all times
4. Provider can change anything that does not break the consumer tests

Tools: [Pact](https://docs.pact.io), Spectral + OpenAPI.Tools

### Canary Releases

Deploy new behavior to a small subset of users (e.g., 1%) while monitoring for problems. If behavior is acceptable, gradually increase the percentage. If not, revert via feature toggle or routing change.

### Blue/Green Deployments

Maintain two identical production-like environments (*blue* = current production, *green* = staging). When *green* passes all verification, promote it to production. *Blue* becomes the new staging area. Enables rapid rollback.

---

## Part IV: Code-Level Fitness Functions and Metrics

### Afferent and Efferent Coupling

| Metric | Definition | High value means |
|---|---|---|
| **Afferent coupling (Ca)** | Number of *incoming* connections to a component | Many things depend on this component |
| **Efferent coupling (Ce)** | Number of *outgoing* connections from a component | This component depends on many things |

### Abstractness, Instability, and Distance from the Main Sequence

**Abstractness (A):**

```
A = Σ(abstract elements) / [Σ(concrete elements) + Σ(abstract elements)]
```

Range 0–1. Near 0 = all implementation; near 1 = all abstraction.

**Instability (I):**

```
I = Ce / (Ce + Ca)
```

Range 0–1. Near 0 = stable (many dependents, few dependencies). Near 1 = unstable (few dependents, many dependencies).

**Normalized Distance from the Main Sequence (D):**

```
D = |A + I - 1|
```

Range 0–1. Near 0 = healthy balance. The "main sequence" is the ideal line A + I = 1.

**Zones to avoid:**

| Zone | Location on graph | Problem |
|---|---|---|
| **Zone of Uselessness** | Upper-right (high A, high I) | Too abstract — hard to use |
| **Zone of Pain** | Lower-left (low A, low I) | Too concrete, too stable — brittle and hard to maintain |

### Cyclomatic Complexity (CC)

**Formula:**
```
CC = E - N + 2P
```
Where E = edges (decision points), N = nodes (lines of code), P = connected components. For a single function, P = 1, so CC = E - N + 2.

**Thresholds:**

| CC value | Assessment |
|---|---|
| ≤ 5 | Preferred — cohesive, well-factored |
| ≤ 10 | Industry-acceptable upper bound |
| > 10 | Warning zone |
| > 50 | No amount of test coverage compensates |

**Herding governance:** If existing code exceeds the target, use a cascading fitness function — issue warnings first, then escalate to errors over time. This gives teams a controlled path to reduce technical debt without immediately failing all builds.

### Lack of Cohesion in Methods (LCOM)

A metric that measures *lack* of structural cohesion in a class or component. High LCOM score = the component could be split into smaller, more cohesive parts. Use before decomposing a monolith to determine whether shared components should be split, shared as a library, or duplicated.

### Connascence

**Definition:** Two components are connascent if a change in one would require the other to be modified to maintain correctness.

#### Static Connascence (source-code level — easier to detect and fix)

| Type | Abbreviation | Description |
|---|---|---|
| Connascence of Name | CoN | Components must agree on the name of an entity |
| Connascence of Type | CoT | Components must agree on the type of an entity |
| Connascence of Meaning | CoM / CoC | Components must agree on the meaning of specific values (e.g., magic numbers) |
| Connascence of Position | CoP | Components must agree on the order of values (parameter order) |
| Connascence of Algorithm | CoA | Components must agree on a specific algorithm (e.g., shared hashing) |

#### Dynamic Connascence (runtime level — harder to detect)

| Type | Abbreviation | Description |
|---|---|---|
| Connascence of Execution | CoE | Order of execution matters |
| Connascence of Timing | CoT | Timing of execution matters (race conditions) |
| Connascence of Values | CoV | Related values must change together (e.g., distributed transactions) |
| Connascence of Identity | CoI | Multiple components must reference the same entity |

#### Connascence Strength (weakest to strongest — refactor toward weaker forms)

```
CoN → CoT → CoM/CoC → CoP → CoA → CoE → CoT → CoV → CoI
←────── weaker / preferred ──────────── stronger / avoid ──────────►
```

#### Connascence Properties

| Property | Description | Implication |
|---|---|---|
| **Strength** | How hard the coupling is to refactor | Prefer static over dynamic; refactor toward weaker forms |
| **Locality** | How close the coupled elements are in the codebase | Stronger forms are acceptable within a module; unacceptable across module boundaries |
| **Degree** | How many classes/modules are impacted | Lesser degree = less damage |

#### Page-Jones' Three Rules for Using Connascence

1. Minimize overall connascence by breaking the system into encapsulated elements
2. Minimize any remaining connascence that crosses encapsulation boundaries
3. Maximize the connascence within encapsulation boundaries

#### Weirich's Two Rules

- **Rule of Degree:** Convert strong forms of connascence into weaker forms
- **Rule of Locality:** As distance between software elements increases, use weaker forms of connascence

---

## Part V: Architectural Quanta and Structure

### Architectural Quantum Definition

> An **architectural quantum** is an independently deployable artifact with high functional cohesion, high static coupling, and synchronous dynamic coupling.

Three required characteristics:

| Characteristic | Definition |
|---|---|
| **Independently deployable** | Can be deployed without requiring other quanta to deploy simultaneously |
| **High functional cohesion** | Implements a single domain/workflow (bounded context); not just technical partitioning |
| **High static coupling** | All elements the quantum needs to operate are included (e.g., its own database) |

**Rule:** Quantum size determines the lower bound of incremental change. Smaller quanta allow faster evolution because of smaller scope.

### Static Coupling and Quantum Count

| Architecture style | Typical quantum count |
|---|---|
| Monolithic (any flavor) | 1 — single deployment unit |
| Mediated event-driven (central orchestrator) | 1 — orchestrator is a coupling point |
| Broker event-driven with shared database | 1 — shared database is coupling point |
| Broker event-driven with separate databases | Multiple (one per isolated service cluster) |
| Microservices with shared database | 1 — shared database collapses quanta |
| Microservices with per-service databases | Multiple (one per service) |
| Microservices with monolithic UI | 1 — tight UI coupling collapses quanta |
| Microservices with micro-frontends | Multiple (service + its UI component = one quantum) |

### Dynamic Quantum Coupling: Three Dimensions

When two quanta communicate, three forces interact simultaneously:

| Dimension | Options |
|---|---|
| **Communication** | Synchronous vs. asynchronous |
| **Consistency** | Atomic (all-or-nothing) vs. eventual consistency |
| **Coordination** | Orchestration (central coordinator owns state) vs. choreography (services coordinate via events) |

These three dimensions are interdependent — changing one affects the others. Examples:
- Transactionality is easier with synchronous + orchestration
- Higher scale is easier with async + eventual consistency + choreography

### Contracts: Spectrum from Strict to Loose

| Contract type | Examples | Coupling level | Best for |
|---|---|---|---|
| Strict | RMI, gRPC, remote method calls | Highest | Situations requiring exact semantic match |
| Moderate strict | JSON with schema (JSON Schema) | High | Validated structured data |
| Loose | REST (resource-based), GraphQL | Moderate | Evolvable integration points |
| Very loose | Name/value pairs (JSON, YAML) | Lowest | Maximally decoupled microservices |

**Postel's Law applied to contracts:**
- **Be conservative in what you send** — send only what the collaborator needs; extra fields tighten contracts unnecessarily
- **Be liberal in what you accept** — consume only what you need; validate only the fields you use
- **Use versioning when breaking a contract** — honor integration contracts; use consumer-driven contracts to automate this

**Stamp Coupling antipattern:** Passing a large data structure to a collaborator that only needs one field. Every change to the structure becomes a potential breaking change.

---

## Part VI: Microservices as Evolutionary Architecture

### Seven Principles of Microservices

| Principle | What it means for evolution |
|---|---|
| **Modeled around business domain** | Quantum = bounded context (a workflow like `CatalogCheckout`, not an entity like `Customer`) |
| **Hide implementation details** | Database schemas, internal structure never exposed; integration via messages/resources only |
| **Culture of automation** | Continuous Delivery, deployment pipelines, automated machine provisioning |
| **Highly decentralized** | Shared-nothing architecture; duplication is preferred over coupling |
| **Deployed independently** | Each service deploys without affecting others |
| **Isolate failure** | Circuit breakers, bulkheads, Reactive Manifesto principles |
| **Highly observable** | Monitoring and logging are first-class concerns |

**Rule:** In microservices, *prefer duplication to coupling*. Two services that share a class must coordinate every time that class changes. Two services with their own copy of the same concept are independent.

**Exception:** Operational concerns (monitoring, logging, auth, circuit breakers) that *benefit* from standardization use the Sidecar pattern instead.

### Sidecar Pattern and Service Mesh

**Sidecar:** Extract operational capabilities (monitoring, logging, auth) from each service into a separate co-deployed component. All sidecars connect to form a **service mesh** — a consistent operational plane across heterogeneous services.

Benefits:
- Governance groups can enforce operational standards without touching domain code
- Enables unified upgrades across the ecosystem (update the sidecar, not every service)
- Provides consistent dashboards and control across polyglot environments

### Data Product Quantum (Data Mesh)

For analytical/reporting needs, add a **data product quantum (DPQ)** adjacent to each operational service. The DPQ is a *cooperative quantum* — operationally independent but tightly contract-coupled to its service.

**DPQ types:**

| Type | Definition |
|---|---|
| **Source-aligned (native)** | Provides analytical data on behalf of its cooperating microservice |
| **Aggregate** | Aggregates data from multiple inputs synchronously or asynchronously |
| **Fit-for-purpose** | Custom DPQ for a specific reporting, BI, or ML requirement |

**Data Mesh founding principles:**
1. **Domain ownership of data** — domains own and share their own data
2. **Data as a product** — data must be discoverable, understandable, timely, and high-quality
3. **Self-serve data platform** — tooling enables domain teams to build and publish data products
4. **Computational federated governance** — policies are automated and embedded in each DPQ

---

## Part VII: Evolutionary Data Design

### Three Requirements for Evolvable Database Schemas

| Requirement | What it means |
|---|---|
| **Tested** | Schema changes verified; ORM mappings tested to stay in sync with schema |
| **Versioned** | Schema lives in version control alongside the code that uses it |
| **Incremental** | Changes accumulate as small migration scripts applied by a migration tool |

### Database Migration Rules

1. Write migration scripts as small, incremental SQL changes
2. Once a migration has been applied to any environment, treat it as **immutable** — never modify it, create a new migration instead
3. Model removals as forward migrations (create a new migration that drops the column/table)
4. *Undo* capabilities are optional and often not worth the testing overhead

### Expand/Contract Pattern

Use when schema changes affect other systems that cannot migrate simultaneously.

**Three phases:**

| Phase | Action |
|---|---|
| **Start state** | Original schema in production |
| **Expand (transition)** | Add new columns/tables; add trigger to synchronize old and new structures; both old and new APIs work |
| **Contract (end)** | Remove old columns/tables and trigger once all consumers have migrated |

**Three scenarios:**

| Scenario | Approach |
|---|---|
| No integration points, no legacy data | Simple: add new columns, drop old |
| Legacy data, no integrators | Add new columns, run data migration function, drop old |
| Legacy data AND active integrators | Add new columns, migrate data, add synchronization trigger, wait for all integrators to migrate, drop old column |

### Data Ownership in Distributed Architectures

| Access type | Pattern |
|---|---|
| **Write** | Only the owning service may write to its data |
| **Read (cached)** | Interested services cache read-only data on startup; request updates via the owning service |
| **Read (direct)** | Model shared data as a service (risk: excessive inter-service communication) |

**Coupling hierarchy (most to least harmful):**
1. Shared database schema (all services couple to same tables)
2. Shared service with tight contract
3. Service call with loose contract
4. In-process cache with async update

---

## Part VIII: Three-Step Process for Building Evolutionary Architecture

### Step 1: Identify Dimensions Affected by Evolution

Involve all stakeholders: business, operations, security, data teams, and architects. Identify which dimensions the architecture must protect as it evolves. At minimum: technical architecture. Typically also: data, security, scalability, and other "-ilities" critical to the system.

### Step 2: Define Fitness Function(s) for Each Dimension

For each identified dimension:
- Determine what behaviors would be undesirable as the system evolves
- Define objective, measurable criteria (not subjective descriptions)
- Decide whether the fitness function should be automated or manual
- Assign responsibility for writing and maintaining each function
- Document decisions (e.g., in an Architectural Decision Record)

### Step 3: Use Deployment Pipelines to Automate Fitness Functions

- Build a deployment pipeline at project inception
- Wire fitness functions into pipeline stages
- Maintain good **cycle time** — the elapsed time from developer starting work to feature running in production
- Treat cycle time as a fitness function candidate: if it creeps beyond a threshold, investigate and rebalance

**Formula:** Evolution speed ∝ cycle time (v ∝ c)

Faster cycle time = faster ability to evolve. The architecture cannot evolve faster than its cycle time allows.

---

## Part IX: Guidelines for Evolvable Architecture

### Principle: Last Responsible Moment

Delay decisions as long as possible, but no longer. Early decisions are made with less information, tend toward over-engineering, and are harder to reverse. Decide early only what is *required* early; defer everything else until you have more information.

### Principle: Architect for Evolvability

Treat evolvability as a first-class architectural characteristic. This implies:
- Thinking about objective measures for all architectural characteristics
- Minimizing inappropriate coupling
- Considering data and integration points as first-class design concerns (not afterthoughts)
- Choosing tools and processes that minimize friction and maximize feedback

### Principle: Postel's Law

- Send only what the receiver needs
- Accept more than you strictly need (do not over-validate incoming data)
- Version contracts when breaking changes are unavoidable

### Principle: Architect for Testability

If an architecture is hard to test, it is usually also hard to maintain and evolve. Design systems so parts can be tested in isolation. Avoid mixing business logic with infrastructure (e.g., do not put business rules in an ESB).

### Principle: Conway's Law

> Organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations.

**Inverse Conway Maneuver:** Deliberately structure teams to resemble the *target* architecture, not the current one. Team structure should match the architecture you want to achieve.

### Remove Needless Variability

Use **immutable infrastructure** — define all infrastructure declaratively in code. No manual changes to running systems; rebuild from scratch every time.

Benefits:
- Eliminates unexpected variability as a source of architectural failure
- Makes fitness functions more reliable (known foundation)
- Enables consistent developer environments ("works on my machine" problems disappear)

### Make Decisions Reversible

Mechanisms for reversibility:
- **Blue/green deployments** — two production-like environments; switch back if problems arise
- **Feature toggles** — deploy changes but do not expose them until validated; disable on failure
- **Canary releases** — expose new behavior to a small percentage of users first
- **Service routing** — route a percentage of requests to a new service version

### Build Anticorruption Layers

Wrap external libraries behind an interface (API). Do not allow the library's API to permeate your codebase. This enables:
- Swapping the library without touching domain code
- Just-in-time interface extraction when a replacement becomes necessary

Avoid premature abstraction — extract interfaces when the need is clear, not speculatively.

**Decision rule for external libraries:**
- **Frameworks** (call your code): update aggressively — treat as push updates; never fall more than one major version behind
- **Libraries** (your code calls them): update passively — update when new functionality is needed (pull model)

### Version Services Internally

When a service must change its contract, prefer internal versioning (same endpoint, logic routes callers to correct version) over endpoint version numbering (new URL per version).

Limit concurrent supported versions to **two** at any time. Remove old versions as soon as they are no longer needed.

### Build Sacrificial Architectures

For new markets or unproven concepts, build a simple, disposable first version. Accept that it will be replaced if successful. Minimize the cost of replacement with anticorruption layers and incremental engineering practices.

---

## Part X: Migration from Monolith to Services

### Migration Steps

1. **Identify service boundaries** using one or more of these partitioning strategies:
   - Business functionality groups (mirrors existing communication structures)
   - Transactional boundaries (respect existing transactional coupling — do not split what must be atomic)
   - Deployment goals (different release cadences or operational characteristics)

2. **Start with larger services** — coarser granularity avoids complex transactional coordination. Refine downward iteratively.

3. **Separate UI from business layers** early — create a mapping proxy between UI components and backend services to act as an anticorruption layer.

4. **Build service discovery** — implement a proxy or registry so services can find one another. Introduce before fully decoupling.

5. **Manage shared libraries** using one of three approaches:

| Shared code situation | Approach |
|---|---|
| High LCOM (low cohesion) | Split into separate components owned by the relevant service |
| Low LCOM (high cohesion), microservices | Duplicate (prefer over coupling) |
| Low LCOM, service-based or modular monolith | Extract to shared library (JAR/DLL/gem) |

6. **Migrate database schemas** using Expand/Contract pattern as each service is separated.

7. **Wire in fitness functions** — add consumer-driven contracts to all new integration points before decoupling.

### Strangler Fig Pattern

Replace legacy functionality one discrete behavior at a time:
1. Build the replacement alongside the legacy code
2. Route a small percentage of traffic to the new behavior (using feature toggle or routing proxy)
3. Monitor for equivalence using a fidelity fitness function
4. Gradually increase percentage; remove legacy code when 100% migrated

### Fidelity Fitness Function

A **fidelity fitness function** validates that a new system replicates the behavior of the system it is replacing:
- Both old and new implementations run in parallel
- A proxy calls `old`, `new`, or `both` depending on experiment configuration
- Results are compared; differences are logged (but the old result is always returned to callers)
- Old code is removed only after differences drop to zero over a sustained period

Implementation options: GitHub's Scientist library (Ruby); any comparable A/B testing wrapper.

---

## Part XI: Pitfalls and Antipatterns

### Antipatterns (initially look good, turn out to be problems)

| Antipattern | Description | Remedy |
|---|---|---|
| **Last 10% Trap** | Low-code/no-code/4GL tools cover 80–90% of needs easily but cannot complete the last 10%, leaving every project unfinished | Evaluate the hardest problems *first* when assessing a tool, not the easiest |
| **Vendor King** | Architecture built entirely around a vendor's product; organization becomes hostage to vendor's limitations | Treat vendor products as integration points behind anticorruption layers; never center the architecture on them |
| **Inappropriate Governance** | Governance model designed for expensive shared resources (standardize-everything) applied in a world of cheap, isolated infrastructure | Use "just enough" governance: define 3 tiers (small/medium/large) and let service requirements drive stack choice |
| **Reporting Atop the System of Record** | Report designers couple directly to domain database schemas, bypassing architectural layers and freezing the schema | Use event streaming to populate a separate denormalized reporting database optimized for reads; use eventual consistency |
| **Frozen Caveman** | Architect always defaults to an irrational pet concern (usually from a past traumatic failure) regardless of context | Distinguish genuine from perceived technical risk; assess objectively with fitness functions |

### Pitfalls (obviously bad on closer inspection)

| Pitfall | Description | Remedy |
|---|---|---|
| **Leaky Abstractions** | Abstractions in the technology stack break in surprising ways, propagating errors through many layers | Instrument fragile abstraction join points with fitness functions; understand at least one layer below the one you normally work in |
| **Resume-Driven Development** | Choosing frameworks and tools to expand resume rather than to solve the problem | Understand the problem domain before choosing an architecture; use fitness functions to objectively evaluate new technology choices |
| **Lack of Speed to Release** | Manual, infrequent releases create long cycle times; slows evolution speed proportionally | Apply Continuous Delivery practices; treat cycle time as a fitness function |
| **Product Customization** | Unlimited customization via unique builds, permanent toggles, or UI configuration multiplies testing burden and impedes evolution | Assess the testing and fitness function burden created by each customization dimension before committing |
| **Excessively Long Planning Horizons** | Long planning cycles force irreversible decisions made with minimum information; sunk cost fallacy makes architects defend outdated decisions | Break large programs into small early deliverables; prefer evolvable architecture over predicted architecture; avoid irrational artifact attachment |

### Metawork Trap

**Metawork** is more interesting than work. Symptoms:
- Writing a framework instead of using one
- Reusing an old feature flag for a new purpose
- Implementing elaborate infrastructure because it sounds fun

Remedy: Make sure the decision to build something custom has been evaluated against real trade-offs. If open-source alternatives exist, use them.

---

## Part XII: Organizational Patterns

### Inverse Conway Maneuver

Deliberately organize teams to match the *desired* architecture, not the current one. If you want microservices, form cross-functional domain teams before you build microservices.

**Layered teams + microservices architecture = failure** — any change to a domain concept requires coordination across all technical layer teams, creating overhead that negates microservices benefits.

### Cross-Functional Team Roles

A domain-centric cross-functional team includes all roles needed to design, implement, and deploy without depending on other teams:

| Role | Responsibility in cross-functional context |
|---|---|
| Architecture | Design to eliminate inappropriate coupling |
| Business analysts | Co-located; fast feedback on proposed changes |
| Data | Handle granularity, transaction, and system-of-record issues |
| Developers | T-shaped or full-stack; work across their domain's technical layers |
| Designers | Work closely with team; coordinate with other designers for UI consistency |
| Operations | Automate machine provisioning, deployment; run services ("you build it, you run it") |
| Product managers | Own end-to-end product outcomes; no cross-team coordination required for their product area |
| Testing | Handle integration testing across domain boundaries |

### Team Size

Use Hackman's formula to determine connection overhead:

```
connections = n(n - 1) / 2
```

| Team size | Connections |
|---|---|
| 5 | 10 |
| 8 | 28 |
| 14 | 91 |
| 50 | 1,225 |

**Guideline:** Keep teams small enough to minimize coordination links. Amazon's "two-pizza" rule (≤ 8–10 people) is grounded in this math.

### Team Topologies (from Pais and Skelton)

| Team type | Definition |
|---|---|
| **Stream-aligned** | Aligned to a flow of work from a business domain segment — the primary team type |
| **Enabling** | Helps stream-aligned teams acquire new capabilities or overcome obstacles |
| **Complicated subsystem** | Owns a domain that requires significant specialist expertise (e.g., a specific payment scheme) |
| **Platform** | Provides an internal product to accelerate delivery by stream-aligned teams |

**Cognitive load caveat:** A stream-aligned team with excessive domain or technical complexity will underperform. Split the domain or add a complicated subsystem team when load exceeds capacity.

### Project vs. Product Mindset

| | Project mentality | Product mentality |
|---|---|---|
| Lifespan | Ends at delivery | Lives indefinitely |
| Ownership | Team dissolves; operations takes over | Cross-functional team retains ownership |
| Quality incentives | Low (team moves on) | High (team lives with their decisions) |
| Long-term vision | Absent | Built into team culture |

### "Just Enough" Governance Model

Rather than enforcing a single technology stack or full polyglot freedom, define three tiers:

| Tier | Use when |
|---|---|
| **Small** (e.g., Ruby/Rails + MySQL) | Simple services; no stringent scale or performance needs |
| **Medium** (e.g., Go + Cassandra/MongoDB) | Moderate complexity or data requirements |
| **Large** (e.g., Java + Oracle) | Complex architecture characteristics or high throughput |

Individual service requirements drive tier selection.

### Engineering Culture Diagnostic Questions

Ask these about a team to assess evolutionary architecture readiness:

- Do all team members know what fitness functions are and consider their impact when choosing new tools?
- Are teams measuring how well the system meets its defined fitness functions?
- Do engineers understand cohesion, coupling, and connascence?
- Are there active conversations about what domain and technical concepts belong together?
- Do teams choose solutions based on ability to accommodate change, not on desired learning opportunities?
- How does the team respond to business changes — struggling or adaptive?

### Culture of Experimentation: Enabling Practices

| Practice | Description |
|---|---|
| **Spike and stabilize** | Build throwaway solutions to learn; discard and rebuild with proper engineering |
| **Set-based development** | Prototype 2–3 competing approaches simultaneously over a few days before committing |
| **A/B testing** | Route users to different implementations; use data to decide which to keep |
| **Hypothesis-driven development** | State new features as testable hypotheses (e.g., "If we do X, we hypothesize Y% improvement in Z metric"); run experiments before committing |
| **Innovation time** | Dedicated time (e.g., 20% time, hackathons) for team-driven experiments |

---

## Part XIII: Hypothesis-Driven Development Process

Replace requirement-driven development with experimentally validated feature decisions:

1. **Identify the question:** What business outcome do you want to improve?
2. **State the hypothesis:** "If we change [X], we hypothesize it will lead to [measurable outcome Y]"
3. **Design the experiment:** A/B test, canary release, or user behavior analysis
4. **Define validation criteria:** What metrics determine the hypothesis is confirmed or rejected?
5. **Run the experiment:** Route a subset of users to the changed behavior
6. **Measure and decide:** Let data drive whether to adopt, reject, or refine the change

**Prerequisites:** Evolutionary architecture, modern DevOps, ability to run multiple service versions simultaneously, fitness functions to monitor outcomes.

---

## Part XIV: Where to Start — Decision Guide

```
Is the architecture a hopeless Big Ball of Mud with no modularity?
├── YES → Start with modularity first: find existing seams,
│         add coarse-grained functional tests, then restructure
│         (or evaluate whether rewrite is cheaper than restructuring)
└── NO → Is the data schema heavily coupled and unrefactorable?
          ├── YES → Start with data: apply Expand/Contract,
          │         establish incremental migration practices
          └── NO → Choose a starting strategy:

              ┌─ EASIEST FIRST (Low-Hanging Fruit) ─────────────────┐
              │ Best for: skeptical organizations, proof of concept  │
              │ Find a decoupled, non-critical part of the system    │
              │ Add modularity, fitness functions, deployment pipeline│
              │ Measure before/after metrics                         │
              └──────────────────────────────────────────────────────┘

              ┌─ HIGHEST VALUE FIRST ───────────────────────────────┐
              │ Best for: committed organizations, convincing others  │
              │ Find the most critical part of the system            │
              │ Build evolutionary behavior there first              │
              │ Provides strongest business case                     │
              └──────────────────────────────────────────────────────┘

              ┌─ TESTING FIRST ─────────────────────────────────────┐
              │ Best for: codebases with anemic or no tests          │
              │ Wrap existing behavior with coarse functional tests  │
              │ Then restructure safely                              │
              └──────────────────────────────────────────────────────┘

              ┌─ INFRASTRUCTURE FIRST ──────────────────────────────┐
              │ Best for: dysfunctional operations (outsourced ops,  │
              │ no deployment automation, siloed DevOps)             │
              │ Fix ops / automate provisioning / establish pipelines│
              │ Then build fitness functions atop stable foundation  │
              └──────────────────────────────────────────────────────┘
```

---

## Part XV: When NOT to Use Evolutionary Architecture

| Situation | Reason to avoid or defer |
|---|---|
| **Big Ball of Mud with no modularity** | Restructuring cost may exceed rewrite cost; assess feasibility first |
| **Other architecture characteristics dominate** | If performance, security, or domain-specific optimization is the only goal, evolvability trade-offs may not be worthwhile |
| **Sacrificial/MVP architecture** | Built to be thrown away; invest in evolvability only if the market proves viable |
| **Short business lifespan** | If the business will close before the architecture needs to adapt, evolvability investment has no payback |
| **COTS/package software with opaque internals** | Fitness functions are limited to black-box integration tests; coupling cannot be properly controlled |

---

## Part XVI: Fitness Function Implementation Reference

### Fitness Function Catalog by Concern

| Architectural concern | Fitness function type | Tools / approach |
|---|---|---|
| Component dependency cycles | Atomic, triggered | ArchUnit (`beFreeOfCycles()`), JDepend |
| Package import directionality | Atomic, triggered | JDepend, ArchUnit package dependency rules |
| Layer access violations | Atomic, triggered | ArchUnit `layeredArchitecture()` checks |
| Class inheritance governance | Atomic, triggered | ArchUnit inheritance checks |
| Annotation usage correctness | Atomic, triggered | ArchUnit annotation checks |
| Cyclomatic complexity | Atomic, triggered | Crap4j, SonarQube, IDE plugins |
| Distance from main sequence | Atomic, triggered | NDepend, JDepend, JArchitect |
| Service communication governance | Atomic OR continual, triggered OR continuous | Log harvesting script; real-time message queue monitor |
| Performance / response time | Continual or triggered | Monitors + objective threshold alert; load testing in pipeline |
| Scalability | Triggered | Automated load tests in pipeline |
| Security vulnerabilities | Continual + triggered | Snyk, Dependabot, Black Duck; CI pipeline scan |
| Open source license compliance | Triggered | Black Duck; custom license hash checker |
| API consistency / contract validation | Triggered | Pact (consumer-driven contracts), Spectral + OpenAPI.Tools |
| Availability (legacy integration) | Triggered | Stress test + monitor against uptime threshold |
| Referential integrity (distributed) | Continual | Event-based synchronization with fitness function on tombstone propagation |
| Message reliability | Atomic (count matching) OR holistic (correlation IDs) | Container instrumentation; correlation ID tracker |
| Service communication compliance | Triggered | Log file harvester + scripted governance check |
| Canary release health | Continual | Monitoring on subset of users; feature toggle rollback |
| Fidelity (new vs. old system) | Continual | Scientist-style side-by-side comparison wrapper |
| Cycle time | Atomic, triggered | Pipeline stage timing; alert on threshold breach |
| Accessibility (A11y) | Triggered | Pa11y command-line scanner |

### Documenting Fitness Functions: Options

| Method | Pros | Cons |
|---|---|---|
| The test code itself | Always honest (executable) | Hard for nontechnologists to read |
| Architectural Decision Records (ADRs) | Structured; explains rationale; versioned | Requires discipline to maintain |
| BDD framework (Cucumber) | Plain language + executable | Impedance mismatch between requirements and governance |
| Jupyter notebooks | Documentation and execution in one artifact | Requires setup; best for complex analysis-style checks |

---

## Part XVII: Key Formulas Summary

| Formula | Name | Use |
|---|---|---|
| `A = Σma / (Σmc + Σma)` | Abstractness | Measure abstract vs. concrete ratio in a codebase |
| `I = Ce / (Ce + Ca)` | Instability | Measure coupling volatility of a component |
| `D = \|A + I - 1\|` | Normalized distance from main sequence | Measure how far a component is from the ideal balance |
| `CC = E - N + 2P` | Cyclomatic complexity | Measure method/function complexity |
| `connections = n(n-1) / 2` | Team connection count | Estimate coordination overhead for a team of size n |
| `v ∝ c` | Evolution velocity | Evolution speed is proportional to cycle time |

---

## Part XVIII: Quick-Reference Decision Tables

### Contract Strictness Selection

| Situation | Recommended contract strictness |
|---|---|
| Internal monolith components | Can use strict (same codebase) |
| Services that rarely change | Moderate — JSON with schema |
| Services that evolve frequently | Loose — REST or GraphQL |
| Maximum decoupling required | Very loose — name/value pairs |
| High-performance RPC between stable services | Strict — gRPC |

### Architecture Style Evolvability Assessment

| Architecture style | Quantum count | Incremental change | Fitness function ease | Data isolation |
|---|---|---|---|---|
| Monolith (layered) | 1 | Hard | Moderate | None (shared DB) |
| Modular monolith | 1 | Moderate | Good | Partial |
| Service-based | Few (3–12) | Good | Good | Partial |
| Event-driven (mediated) | 1 | Moderate | Moderate | None |
| Event-driven (broker) | 1–multiple | Good | Moderate | Partial |
| Microservices | Many | Excellent | Excellent | Full (per-service DB) |

### Reuse vs. Duplication Decision

| Context | Recommendation |
|---|---|
| Within a bounded context | Reuse freely — locality makes coupling acceptable |
| Across bounded contexts, low volatility | Shared library is acceptable |
| Across bounded contexts, high volatility | Duplicate — coupling cost exceeds duplication cost |
| Operational concerns (monitoring, logging, auth) across services | Use Sidecar pattern — orthogonal reuse |
| Analytical/reporting data across services | Use Data Mesh / Data Product Quantum |

### Upgrade Strategy by Dependency Type

| Dependency type | Update strategy | Rationale |
|---|---|---|
| Core framework (high afferent coupling) | Aggressive — push model; apply when stable | Framework changes propagate everywhere; delay compounds cost |
| Library (low-level utility) | Passive — pull model; update when needed | Less pervasive coupling; new functionality drives timing |
| Third-party external dependencies | Pull model via internal repository with pipeline | Prevent surprise removals or license changes from destabilizing builds |
