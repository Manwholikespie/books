# Clean Code, Second Edition — Templates, Frameworks & Processes

---

## Core Principles at a Glance

| Principle | One-Line Statement |
|---|---|
| **Boy Scout Rule** | Check the code in cleaner than you checked it out. |
| **Beck's Law** | First make it work; then make it right. |
| **Newspaper Metaphor** | High-level summary first; details farther down. |
| **DRY** | Don't Repeat Yourself. |
| **YAGNI** | You Aren't Gonna Need It. |
| **CQS** | A function either answers a question or performs a command — never both. |
| **One Thing Rule** | A function does one thing if you cannot meaningfully extract another function from it. |
| **Stepdown Rule** | Every function should be followed by functions at the next level of abstraction. |
| **Tell the Other Guy** | Tell objects what to do; don't ask them for data to act on yourself. |

---

## Chapter 1–3: Names, Functions, and the Basics

### Naming Rules

| Situation | Rule |
|---|---|
| Variable in a short scope (loop index) | Short name is fine |
| Variable in a long scope (field, parameter) | Long, descriptive name required |
| Public function | Short name — used from many call sites |
| Private / small-scope function | Long, precise name — called from few places |
| Boolean variable or function | Use `is…`, `has…`, `should…` prefix |
| Single-letter variable | Only inside a very tight loop body |

**Name length ∝ scope size** for variables.
**Name length ∝ inverse of scope size** for functions.

### Naming Anti-Patterns

| Anti-Pattern | Problem | Fix |
|---|---|---|
| `d`, `tmp`, `data` | No meaning | Use intention-revealing names |
| `accountList` (not a List) | Disinformation | Use `accounts` or `accountGroup` |
| `XYZControllerForEfficientStorageOfStrings` | Noise words | Remove redundant qualifiers |
| `getActiveAccount()` + `getActiveAccounts()` + `getActiveAccountInfo()` | Undistinguishable | Pick one meaningful distinction |
| Single-letter names outside loops | Unsearchable | Name by role |
| Hungarian notation (`strName`) | Type encoding in name | Modern IDEs make this unnecessary |
| Member prefix (`m_desc`) | Noise | Class structure makes this clear |

### Function Design — PINCH Framework

| Letter | Property | What it means |
|---|---|---|
| **P** | Pure | No side effects; output depends only on input |
| **I** | Insulated | Doesn't expose internals; hides implementation |
| **N** | Nameable | Can receive a clear, intention-revealing name |
| **C** | Contextual | Makes sense at its level of abstraction |
| **H** | Homogenous | All statements at the same level of abstraction |

### Function Checklist

- [ ] Does it do exactly one thing?
- [ ] Can I extract another meaningful function from it? (If yes → it does more than one thing)
- [ ] Does the name accurately describe what it does?
- [ ] Are all statements at the same level of abstraction?
- [ ] Are there fewer than three parameters? (Zero is ideal; three is a maximum)
- [ ] Does it avoid output arguments? (Prefer return values)
- [ ] Does it avoid flag arguments? (Boolean parameters are a sign the function does two things)
- [ ] Does it obey CQS? (Query or command — not both)
- [ ] Is it free of side effects?
- [ ] Does it avoid switch statements? (If needed, bury in an Abstract Factory, used once)

### Function Parameter Count Guidance

| Count | Assessment |
|---|---|
| 0 (niladic) | Ideal |
| 1 (monadic) | Very good |
| 2 (dyadic) | Acceptable — order must be natural |
| 3 (triadic) | Warning — consider wrapping parameters |
| 4+ (polyadic) | Almost always wrong; wrap in an object |

### Extract Till You Drop

```
While you can meaningfully extract a function from a function:
  → Give it a descriptive name
  → Extract it
  → Repeat

Stop when: no meaningful extraction remains.
```

---

## Chapter 4: Comments

### Good Comments (Worth Keeping)

| Type | Example |
|---|---|
| Legal / copyright | `// Copyright (C) 2024 Acme Corp.` |
| Informative / clarifying | `// Returns an instance of the Responder being tested.` |
| Explanation of intent | `// We tried this the other way — it was slower.` |
| Warning of consequence | `// Don't run unless you have time — takes hours.` |
| TODO (actionable) | `// TODO: revisit when API is stable` |
| Amplification | `// This trim is important because…` |
| Public API Javadoc | Required for external consumers |

### Bad Comments (Delete or Rewrite)

| Type | Problem |
|---|---|
| Mumbling | Confuses more than clarifies |
| Redundant (restates code) | `i++; // increment i` |
| Misleading | Wrong description of what code does |
| Journal / change-log | Use source control instead |
| Noise | `// Default constructor` |
| Position markers | `// //////// Actions ////////` |
| Closing brace comments | `} // end of while` |
| Commented-out code | Delete it; source control has history |
| Too-long Javadoc for private code | Overkill |

**Decision rule:** Every comment is a failure to express intent in code. Before writing a comment, ask: can I rename something or restructure to eliminate the need?

---

## Chapter 5: Formatting

### Vertical Formatting Rules

| Rule | Detail |
|---|---|
| File length | Typically ~200 lines; hard max 500 lines |
| Vertical openness | Blank line between each concept/section |
| Vertical density | Related lines kept together (no blank lines between) |
| Variable declarations | Declare close to first use |
| Instance variables | Top of class |
| Caller above callee | Functions that call others appear above the functions they call |
| Dependent functions | Kept vertically close to each other |
| Conceptual affinity | Conceptually related code placed near each other |

### Horizontal Formatting Rules

| Rule | Detail |
|---|---|
| Line width | 80–120 characters; hard max 120 |
| Alignment | Avoid aligning variable names in columns (obscures changes) |
| Indentation | Always indent — never collapse to single line for brevity |
| Whitespace | Use to show operator precedence and grouping |

---

## Chapter 6: Objects vs. Data Structures

### Antisymmetry Decision Matrix

| You need to… | Use… | Because… |
|---|---|---|
| Add new **types** (without changing functions) | **Objects (OO)** | Polymorphism handles new types automatically |
| Add new **functions** (without changing types) | **Data Structures (Procedural)** | Functions operate on all types without modification |

**Objects** hide data; expose behavior.
**Data Structures** expose data; have no significant behavior.

### Law of Demeter / Tell the Other Guy

**Rule:** A method `f` of class `C` should only call methods on:
1. `C` itself
2. Objects created by `f`
3. Objects passed as arguments to `f`
4. Objects held in instance variables of `C`

Do not call methods on objects returned by those calls.

```
// NOT THIS:
final String outputDir = ctxt.getOptions().getScratchDir().getAbsolutePath();

// THIS (train wreck → tell):
BufferedOutputStream bos = ctxt.createScratchFileStream(classFileName);
```

### Data Transfer Object (DTO) Rules

- Pure data structure: public fields, no behavior.
- No business logic; no queries.
- Used at system boundaries (DB rows, API payloads, socket messages).
- Keep separate from domain objects.

---

## Chapter 7: Error Handling

### Error Handling Checklist

- [ ] Use exceptions, not return codes
- [ ] Write the `try-catch-finally` block first when code can throw
- [ ] Each exception class has exactly one meaning
- [ ] Never return `null` from a function — throw or use Special Case object
- [ ] Never pass `null` to a function
- [ ] Catch exceptions at the right level (not too early, not too late)
- [ ] Use unchecked exceptions (checked exceptions violate OCP)
- [ ] Error messages are informative (what happened, where, why)

### Special Case Pattern (Alternative to Null Returns)

```
Instead of:         Return a Special Case object that:
  if (x == null)      implements the same interface
    handle null       has safe/neutral behavior
  else                eliminates null checks at call site
    use x
```

---

## Chapter 8: Third-Party Code

### Boundary / Adapter Pattern

```
Step 1: Define the interface YOU WISH EXISTED.
Step 2: Implement an Adapter that wraps the third-party code.
Step 3: Your code depends only on your interface — never on the third-party directly.
Step 4: Write Learning Tests against the third-party library.
Step 5: When the third-party library is upgraded, run Learning Tests to detect regressions.
```

### Learning Test Process

1. Write a test that exercises the third-party API for one specific use.
2. Run it — confirm it does what you expect.
3. Add to the test suite; keep forever.
4. On library upgrade → re-run learning tests.
5. Failures = API changed; update usage before deploying.

---

## Chapter 9–10: Classes

### Class Organization Order

1. Static public constants
2. Static private constants / variables
3. Private instance variables
4. Public functions
5. Private functions (immediately after the public function that uses them)

### Single Responsibility Principle (SRP) Diagnostic

**SRP-compliant class** = can be described in one sentence without using "and," "or," "but."

**Test:** How many reasons can this class change? (Answer should be: one.)

**SRP violation symptoms:**
- Feature envy (methods using another class's data extensively)
- Class name is vague (`Manager`, `Processor`, `Handler`, `Super`)
- Class has both policy logic and implementation detail

**Fix:** Split into:
- **Policy class** — orchestrates, delegates, coordinates (no implementation detail)
- **Implementation class** — does the specific work (no orchestration)

### OCP Compliance via Strategy Pattern

```
Step 1: Identify the "thing that varies" (the algorithm or behavior).
Step 2: Extract an interface for that behavior.
Step 3: Make the context class depend on the interface.
Step 4: Create concrete implementations for each variant.
Step 5: The context class never changes when new variants are added.
```

---

## Chapter 13: SRP Deep Dive

### Feature Envy Detection and Fix

**Detection:** A method accesses data or calls methods of another class more than its own.

**Fix:**
1. Identify the class whose data the method envies.
2. Move the method to that class (or extract and move).
3. Re-check: does the moved method now envy a different class? Repeat if needed.

### SRP Compliance Checklist

- [ ] The class has exactly one actor it is responsible to.
- [ ] Policy logic is not mixed with implementation detail.
- [ ] Every method belongs to the same "reason to change."
- [ ] You can describe the class in one sentence without conjunctions.

---

## Chapter 14: Testing Disciplines

### Three Testing Disciplines (Choose One or Combine)

| Discipline | Description | Cycle |
|---|---|---|
| **TDD** (Test-Driven Development) | Write failing test → write code to pass → refactor | Seconds–minutes |
| **TCR** (Test && Commit \|\| Revert) | Tests pass → commit automatically; tests fail → revert automatically | Minutes |
| **Small Bundles** | Write a coherent bundle of code → write tests for it immediately | Hours |

### TDD Three Laws

1. You are not allowed to write any production code until you have first written a unit test that fails because that code does not exist.
2. You are not allowed to write more of a unit test than is sufficient to fail (failing to compile counts as failing).
3. You are not allowed to write more production code than is sufficient to make the currently failing test pass.

### Red-Green-Refactor Cycle

```
RED    → Write a failing test (describes desired behavior)
GREEN  → Write minimum code to make it pass
REFACTOR → Clean the code; improve design; run tests after every change
REPEAT
```

### Humble Object Pattern

**Problem:** Untestable code (GUI, hardware, database boundary) is mixed with logic.

**Solution:**
1. Split the class at the boundary.
2. **Humble Object** — thin wrapper around the untestable boundary (minimal logic; not tested).
3. **Logic Object** — all real behavior extracted; fully testable.

**When to apply:** Anything directly touching hardware, UI rendering, or external I/O.

---

## Chapter 15: Clean Tests

### AAA Pattern (Arrange-Act-Assert)

```
ARRANGE → Set up all test data and collaborators
ACT     → Execute exactly ONE action (the thing under test)
ASSERT  → Verify the result
```

**Single Act Rule:** Each test has exactly one `act` (one call to production code).
Multiple assertions on the result of that one act are acceptable.

### F.I.R.S.T. Test Properties

| Letter | Property | Meaning |
|---|---|---|
| **F** | Fast | Runs in milliseconds; large suites run in seconds |
| **I** | Isolated | No dependency on other tests; any order is fine |
| **R** | Repeatable | Same result every run, any environment |
| **S** | Self-Validating | Pass or fail — no human inspection required |
| **T** | Timely | Written before/alongside production code, not after the fact |

### Dual Standard

| Environment | Standard |
|---|---|
| Production code | Efficient, performant, robust |
| Test code | Clear, readable, expressive — performance is secondary |

### Domain-Specific Testing Language (DSTL)

Build test helper functions that speak the language of the domain being tested. These are not tested themselves; they exist to make tests read naturally.

```
// Instead of:
assertEquals(new Order(ITEM_A, 2, ITEM_B, 1), orders.get(0));

// Build a DSTL function:
assertOrderContains(orders.get(0), ITEM_A, 2, ITEM_B, 1);
```

---

## Chapter 16: Acceptance Testing

### Roles in Acceptance Testing

| Role | Responsibility |
|---|---|
| Business Analyst (BA) | Writes happy-path acceptance tests |
| QA | Writes failure-scenario acceptance tests |
| Developers | Automate both; ensure they pass |

### Given-When-Then (BDD) Template

```
GIVEN  [a specific context / starting state]
WHEN   [an action is taken]
THEN   [a specific outcome is expected]
```

### Acceptance Testing Rules

- Acceptance tests ARE the definition of done.
- They go into the **Continuous Build** immediately.
- A failing acceptance test = **red alert** → fix before any other work.
- Never let the Continuous Build stay broken.

---

## Chapter 17: AI / LLMs

### Prompt Specification Principle

LLMs do not reason or infer in real-time. Prompts must be:
- **Formally complete** — no ambiguity in specification
- **Overloaded** (double-entry bookkeeping) — specify the same intent multiple ways (like BDD scenarios alongside formal rules)
- **Redundant** — the same constraint expressed as a rule AND as examples AND as counterexamples

---

## Chapter 18: Simple Design

### Kent Beck's 4 Rules of Simple Design (Priority Order)

| Priority | Rule | How to apply |
|---|---|---|
| 1 | **Covered by tests** | Every behavior is proven by a test; untestable = bad design |
| 2 | **Reveals intent** | Names, structure, and organization make purpose obvious |
| 3 | **Minimize duplication** | Eliminate essential duplication; accept accidental duplication only when removal increases coupling |
| 4 | **Minimize size** | Remove dead code, unnecessary classes, methods, and variables |

### YAGNI Decision Gate

Before adding any abstraction, generalization, or feature:

```
Ask: "What if I'm NOT gonna need it?"
If you are not certain you need it now → do NOT add it.
```

**Essential vs. Accidental Duplication:**

| Type | Description | Action |
|---|---|---|
| Essential | Same structure, different meaning | Leave it — removing creates wrong coupling |
| Accidental | Same structure AND same meaning | Remove it — DRY applies |

---

## Chapter 19: SOLID Principles

### SRP — Single Responsibility Principle

**Definition:** A module/class should be responsible to one and only one actor.

| Question | Test |
|---|---|
| Who can ask for this to change? | Should be exactly one actor/stakeholder |
| Does it mix layers? | Policy and detail must be separate |

### OCP — Open/Closed Principle

**Definition:** Software entities should be open for extension but closed for modification.

**Dependency hierarchy:** Higher-level components must not depend on lower-level. New behavior is added by creating new lower-level components.

```
Business Rules (high level, stable)
    ↑ depends on
Interface / Abstraction
    ↑ implemented by
Concrete Implementation (low level, volatile)
```

### LSP — Liskov Substitution Principle

**Definition:** Subtypes must be substitutable for their base types without altering correctness.

**Classic violation:** `Square extends Rectangle` — setting width on a Square also changes height, breaking Rectangle's contract.

**Rule:** Every LSP violation is a latent OCP violation. If substitution breaks behavior, you need a conditional check — which means the abstraction is wrong.

### ISP — Interface Segregation Principle

**Definition:** Don't depend on things you don't use.

| Smell | Fix |
|---|---|
| Class implements interface with methods it doesn't need | Split the interface into role-specific interfaces |
| Module imports a class just for one method | Extract that method into a smaller interface |

### DIP — Dependency Inversion Principle

**Definition:** Depend on abstractions; never on concretions.

**4 DIP Coding Rules:**

1. Do not refer to volatile concrete classes (use abstract interfaces instead).
2. Do not derive from volatile concrete classes.
3. Do not override concrete functions (override abstract methods instead).
4. Never mention the name of anything concrete and volatile.

**Abstract Factory Pattern for DIP:**

```
Application → uses → AbstractFactory interface
                          ↑ implemented by
                     ConcreteFactory → creates → ConcreteObject
```

Application never names `ConcreteObject` or `ConcreteFactory` directly.

### SOLID Quick-Reference

| Principle | One-line rule | Primary smell it cures |
|---|---|---|
| SRP | One actor, one responsibility | God class |
| OCP | Extend without modifying | Fragile base class |
| LSP | Subtypes work everywhere base does | Surprise behavior in subclasses |
| ISP | Don't depend on unused interfaces | Fat interfaces |
| DIP | Depend on abstractions, not concretions | Hard-coded dependencies |

---

## Chapter 20: Component Principles

### Cohesion Principles (What goes into a component)

| Principle | Rule | Analogy |
|---|---|---|
| **REP** (Reuse/Release Equivalence) | Granule of reuse = granule of release | What you version together, you release together |
| **CCP** (Common Closure Principle) | Group things that change together | SRP for components |
| **CRP** (Common Reuse Principle) | Don't force users to depend on unused things | ISP for components |

### Cohesion Tension Triangle

```
          REP + CCP
         (too few, large components)
              /\
             /  \
            /    \
           /      \
          /  IDEAL \
         /          \
        /____________\
      REP+CRP      CCP+CRP
  (too many,        (hard to
   small comps)      reuse)
```

Move toward center based on project phase: early projects lean CCP; mature/library projects lean REP+CRP.

### Coupling Principles

| Principle | Rule | Violation consequence |
|---|---|---|
| **ADP** (Acyclic Dependencies) | Component dependency graph must be a DAG (no cycles) | Changes ripple unpredictably |
| **SDP** (Stable Dependencies) | Depend in direction of stability | Volatile component depended-upon by stable = problem |
| **SAP** (Stable Abstractions) | Stable components should be abstract; abstract components should be stable | Concrete stable = hard to change |

### Breaking Dependency Cycles

```
Option A: Apply DIP — extract interface; invert dependency direction.
Option B: Extract new component containing the shared dependency.
```

### Stability and Abstraction Metrics

**Instability (I):**
```
I = Fan-out / (Fan-in + Fan-out)

Fan-out = # of components this component depends on
Fan-in  = # of components that depend on this component
I = 0 → maximally stable
I = 1 → maximally unstable
```

**Abstractness (A):**
```
A = Number of abstract classes/interfaces / Total number of classes
A = 0 → completely concrete
A = 1 → completely abstract
```

**Main Sequence (ideal):**
```
D = |A + I - 1|
D = 0 → on the main sequence (ideal)
D > 0.1 → needs attention
```

### Zone Descriptions

| Zone | A | I | Problem |
|---|---|---|---|
| Zone of Pain | ~0 | ~0 | Stable but concrete — impossible to change |
| Zone of Uselessness | ~1 | ~1 | Abstract but unstable — nobody depends on it |
| **Main Sequence** | varies | varies | **Target zone** |

---

## Chapter 21: Continuous Design — Four Cs

| C | Principle | Practice |
|---|---|---|
| **Clarity** | Declare intent explicitly | Extract named functions; avoid inline lambdas in pipelines |
| **Conciseness** | Balance with clarity; eliminate duplication | Remove everything that can be removed without losing meaning |
| **Confirmability** | Tests alongside code | Unit tests written alongside every unit of behavior |
| **Cohesion** | SRP alignment | Every class/function has one reason to exist |

### Design at Every Phase

| Phase | Design activity |
|---|---|
| Up-front planning | Identify major components; draw dependency boundaries |
| Readying (backlog refinement) | Clarify acceptance tests; identify interfaces |
| Starting (sprint planning) | Identify which classes/functions change |
| Doing (implementation) | Continuous refactoring; apply Four Cs |

### Named Functions in Pipelines

```
// NOT THIS (inline lambda in pipeline):
orders.stream()
  .filter(o -> o.getStatus() == PENDING && o.getAmount() > 1000)
  .map(o -> new Invoice(o.getId(), o.getAmount() * TAX_RATE))
  .collect(toList());

// THIS (named function in pipeline):
orders.stream()
  .filter(this::isLargeOrderPendingApproval)
  .map(this::toTaxedInvoice)
  .collect(toList());
```

---

## Chapter 22: Concurrency

### Concurrency Defense Principles

| Principle | Rule |
|---|---|
| **SRP for threads** | Concurrency code lives in its own classes/modules — separate from business logic |
| **Limit data scope** | Encapsulate shared data; minimize the number of places it can be modified |
| **Use copies of data** | Copy data into threads; avoid sharing mutable state |
| **Thread independence** | Each thread should work with its own local data if possible |

### Concurrency Execution Models

| Model | Description | Classic problem |
|---|---|---|
| **Producer-Consumer** | One thread creates work items; another processes them | Signaling deadlock; starvation |
| **Readers-Writers** | Many readers; occasional exclusive writers | Writer starvation; stale reads |
| **Dining Philosophers** | Multiple threads competing for shared limited resources | Deadlock; livelock; starvation |

### Synchronized Method Strategies

| Strategy | Who manages locking | When to use |
|---|---|---|
| **Client-based locking** | Client locks before calling server methods | When you cannot change the server |
| **Server-based locking** | Server locks internally | Preferred — hides lock from client |
| **Adapted server** | Adapter wraps server to add locking | When server is third-party and cannot be changed |

### Concurrency Testing Checklist

- [ ] Treat spurious test failures as threading bugs — never ignore them.
- [ ] Make threaded code pluggable (can run with 1 thread, N threads, or swapped implementations).
- [ ] Make thread counts tunable at runtime.
- [ ] Run on multiple platforms (threading behavior differs by OS/JVM).
- [ ] Add jiggling: randomly insert `sleep()`, `yield()`, or `Thread.sleep(0)` to expose race conditions.
- [ ] Use automated jiggling tools (e.g., CGLIB proxy) to increase test exposure.

---

## Chapter 23: Two Values

### Behavior vs. Structure

| Value | Urgency | Importance | Owner |
|---|---|---|---|
| **Behavior** (makes software work) | Urgent | Less important | Business stakeholders |
| **Structure** (makes software changeable) | Not urgent | Most important | Developers |

**Eisenhower's Matrix Applied:**

```
              URGENT          NOT URGENT
IMPORTANT   | Behavior crises | STRUCTURE ← developers' job
NOT IMPORT. | Most meetings   | Trivia
```

**"The urgent are not important, and the important are never urgent."**

**Principle:** A good architecture maximizes the number of decisions NOT yet made. Delay irreversible detail decisions as long as possible.

---

## Chapter 24–25: Architecture

### Architectural Independence Requirements

Good architecture must support:
1. **Use cases** — the system's intent must be obvious from the architecture.
2. **Operation** — the architecture must not constrain operational needs (throughput, scale).
3. **Development** — teams can work independently.
4. **Deployment** — system can be deployed with minimal friction.

### Dependency Rule of Architecture

**"Dependencies that cross architectural boundaries must always point toward the higher-level side."**

```
Higher-level (more abstract, more stable, more valuable)
      ↑  all arrows point this direction
Lower-level (more concrete, more volatile, more detail)
```

### Plug-in Architecture

```
BusinessRules (core; high-level)
      ↑               ↑
  GUI Plugin      Database Plugin
(low-level)       (low-level)
```

GUI and Database are details. BusinessRules knows nothing about them. Both depend on (plug into) the BusinessRules.

---

## Chapter 26: Clean Boundaries

### Third-Party Code Strategy

| Approach | When |
|---|---|
| **Wrap with Adapter** | Always — never let third-party API leak into domain code |
| **Define your own interface** | For code that doesn't exist yet; design what you wish existed |
| **Learning tests** | For any third-party library — validate and detect regressions |
| **Boundary tests** | Tests that verify the boundary between your code and theirs |

**Rule:** You own your boundary interfaces. Third-party code is a plug-in to your interface — not the other way around.

---

## Chapter 27: Clean Architecture

### Concentric Circle Model

```
            ┌─────────────────────────────┐
            │  Frameworks & Drivers       │  (outermost — most volatile)
            │  ┌───────────────────────┐  │
            │  │  Interface Adapters   │  │
            │  │  ┌─────────────────┐  │  │
            │  │  │   Use Cases     │  │  │
            │  │  │  ┌───────────┐  │  │  │
            │  │  │  │ Entities  │  │  │  │  (innermost — most stable)
            │  │  │  └───────────┘  │  │  │
            │  │  └─────────────────┘  │  │
            │  └───────────────────────┘  │
            └─────────────────────────────┘

All source code dependencies point INWARD.
```

### Layer Responsibilities

| Layer | Contains | May depend on |
|---|---|---|
| **Entities** | Enterprise-wide business rules | Nothing |
| **Use Cases** | Application-specific business rules | Entities |
| **Interface Adapters** | Controllers, Presenters, Gateways | Use Cases, Entities |
| **Frameworks & Drivers** | DB, UI, Web frameworks, devices | Interface Adapters |

### Data Crossing Boundaries

| Direction | Data format |
|---|---|
| Inward (toward use case) | Simple structs / Input DTOs — never raw DB rows |
| Outward (toward presenter) | Output DTOs / View Models |
| Never | Domain Entities crossing architectural boundaries |

### Typical Request Flow

```
HTTP Request
  → Controller (Interface Adapter)
    → InputBoundary interface
      → UseCaseInteractor (Use Case)
        → Entities + DataAccessInterface
      → OutputBoundary interface
        → Presenter (Interface Adapter)
          → ViewModel (simple struct)
            → View (UI)
```

---

## Chapter 28–29: The Professional's Oath and Harm

### The Software Professional's Oath (10 Promises)

| # | Promise |
|---|---|
| 1 | I will not produce harmful code — to society or to my employer. |
| 2 | The code I produce will always be my best work. I will not knowingly ship defective code. |
| 3 | I will produce, with every release, a quick, sure, and repeatable proof that every element of the code works as it should. |
| 4 | I will make frequent, small releases so as not to impede the progress of others. |
| 5 | I will fearlessly and relentlessly improve my creations at every opportunity. |
| 6 | I will do all I can to maintain the productivity of myself and others. |
| 7 | I will continuously ensure that others can cover for me, and I can cover for them. |
| 8 | I will produce estimates that are honest in both magnitude and precision. |
| 9 | I will never stop learning and improving my craft. |
| 10 | I will respect my fellow programmers and accept their critique of my work. |

### Design Smells (Code Health Signals)

| Smell | Meaning | Root cause |
|---|---|---|
| **Rigidity** | Change is hard; one change triggers many other changes | Tight coupling; no abstractions |
| **Fragility** | Changes break things that seem unrelated | Side effects; shared mutable state |
| **Immobility** | Can't reuse code from other parts of the system | Poor module boundaries; entanglement |

**Fix:** Apply SOLID principles; separate concerns; write tests.

---

## Chapter 30: Repeatable Proof (Structured Programming)

### Dijkstra's Structured Programming

**Three permitted control structures** (eliminating all GOTOs):

| Structure | Constructs |
|---|---|
| **Sequence** | Statements in order |
| **Selection** | `if`, `switch`, `case` |
| **Iteration** | `while`, `for`, `do` |

**Principle:** Any program can be written using only these three structures. No GOTO needed.

### TDD as Scientific Proof

| Science | TDD |
|---|---|
| Hypothesis | Test (specifies expected behavior) |
| Experiment | Run the code |
| Observation | Green = behavior confirmed; Red = behavior refuted |
| Publication | Test suite = reproducible proof |

**Tests must be:**
- **Quick** — run in seconds
- **Sure** — deterministic; same result every run
- **Repeatable** — run by anyone, anywhere, anytime

---

## Chapter 31: Small Cycles (Source Control & CI/CD)

### Source Code Control Timeline

| Era | Technology |
|---|---|
| 1950s | Punched cards — physical order |
| 1960s–70s | Magnetic tapes |
| 1972 | SCCS (Source Code Control System) |
| 1982 | RCS (Revision Control System) |
| 1986 | CVS |
| 2000 | Subversion |
| 2005 | Git |

### Continuous Integration Rules

| Rule | Detail |
|---|---|
| Commit frequency | Every few minutes to a few hours |
| Build must pass | Never let CI build stay broken |
| Broken build = red alert | Fix immediately; everything else stops |
| Partial features | Use feature toggles, not long-lived branches |

### Continuous Deployment Pipeline

```
Developer commits
  → Automated tests (unit + integration)
    → Acceptance tests
      → Build artifact
        → Staging deploy
          → Production deploy (if all green)
```

**Goal:** The system is always in a deployable state.

---

## Chapter 32: Relentless Improvement

### Boy Scout Rule

**"Check the code in cleaner than you checked it out."**

Improvement does not require a big refactoring session. Every time you touch a file:
- Rename one unclear variable
- Extract one function
- Remove one dead code path
- Add one missing test

### Test Coverage Philosophy

| Metric | Treatment |
|---|---|
| Test coverage % | Developer tool — not a management metric |
| 100% coverage | Asymptotic goal; pursue but don't mandate |
| Surviving mutations | Real gaps in test quality (see below) |

### Mutation Testing

```
Process:
1. Tool makes small code changes (mutations): flip >, change +, etc.
2. Run tests against mutated code.
3. If tests PASS on mutated code → tests did not detect the change → gap in coverage.
4. These "surviving mutations" reveal missing tests.

Goal: Zero surviving mutations = semantically complete test suite.
```

---

## Chapter 33: Maintain High Productivity

### Viscosity Factors and Fixes

| Factor | Symptom | Fix |
|---|---|---|
| **Build speed** | Build takes minutes → discourage frequent commits | Use incremental builds; modularize |
| **Test speed** | Tests take too long → skip them | Mock external deps; avoid DB/network in unit tests; avoid repeated login in test setup |
| **Debug time** | Long debugging sessions | Adopt TDD; eliminate debugging with tests |
| **Deploy difficulty** | Manual deploys → rare releases | Automate deployment pipeline |

### Managing Distractions

| Distraction | Guidance |
|---|---|
| Meetings | Decline most; leave when you stop contributing; one team member in a meeting suffices |
| Music | Lyrics impede deep work; instrumental may be fine; experiment |
| Mood | Don't code when emotionally dysregulated — address root cause first |
| The Flow state | Be suspicious — flow often produces clever-but-unmaintainable code |

### Pomodoro Technique

```
1. Choose a task.
2. Set timer for 25 minutes (one "tomato").
3. Work without interruption until timer rings.
4. Record one completed tomato.
5. Take 5-minute break.
6. After 4 tomatoes → take 30-minute break.

Defend each tomato: no interruptions, no task-switching.
Use completed tomato count as productivity signal.
```

---

## Chapter 34: Work as a Team

### Knowledge Sharing Practices

| Practice | Benefit |
|---|---|
| **Pair programming** | Continuous knowledge transfer; real-time review |
| **Mob programming** | Whole team on one problem; fastest knowledge transfer |
| **Open/virtual office** | Cameras and audio always on; low barrier to communication |
| **In-person meetups** | Several times per year — builds trust and cohesion |

**Windscreen Effect:** Remote work creates isolation. Deliberate practices are needed to maintain team cohesion.

---

## Chapter 35: Estimate Honestly

### PERT Estimation Method

**For each task, collect three estimates:**

| Estimate | Confidence |
|---|---|
| **Best case (B)** | 5% probability — nearly impossible to beat |
| **Normal case (N)** | 50% probability — most likely outcome |
| **Worst case (W)** | 95% probability — almost certainly won't exceed |

**Task Expected Duration (Mu):**
```
Mu = (2N + (B + W) / 2) / 3
```

**Task Standard Deviation (Sigma):**
```
Sigma = (W - B) / 6
```

**Project Total Mu:**
```
Project Mu = Sum of all task Mus
```

**Project Total Sigma:**
```
Project Sigma = √(Sum of all task Sigma²)
```

**Confidence ranges:**
```
50% confidence: Project Mu ± 0
84% confidence: Project Mu + 1 × Project Sigma
97% confidence: Project Mu + 2 × Project Sigma
```

### Estimation vs. Commitment

| Concept | Definition |
|---|---|
| **Estimate** | Probability distribution; a range with confidence levels |
| **Commitment** | A firm promise with professional consequences |
| **"Try"** | Never say it unless you can change your behavior. "I'll try" = "I've been holding back, and I will now try harder." |

**Rules:**
- Never say yes unless you have reasonable certainty you can deliver.
- Never say "I'll try" as a way to avoid saying no.
- Give estimates as ranges, not point dates.
- Estimates do not become commitments just because the business wants them to.

---

## Chapter 36: Respect

**Programmers are evaluated solely on:** ethics, standards, disciplines, and skill — not on hours worked, personality, or seniority.

---

## Chapter 37: Never Stop Learning

### Learning Priorities

| Area | Target |
|---|---|
| New languages | Learn one from a different paradigm every year |
| Time investment | 10–20 hours per week on your own development |
| Employer dependence | Do not rely on employer for training — own your career |
| Language families to explore | OO, Functional, Logic, Concurrent, Dynamic, Systems |

---

## Appendix: The Clean Code Debate — Key Agreements and Disagreements

This records the structured debate between Robert C. Martin (Uncle Bob) and John Ousterhout (author of *A Philosophy of Software Design*).

### Method Length: Agreed and Disagreed

| Point | Martin | Ousterhout |
|---|---|---|
| Modular design is good | Agree | Agree |
| Over-decomposition is possible | Agree | Agree |
| Ideal granularity | Very small methods; extract until you can't | Larger methods with clear internal sections |
| One Thing rule | Valid — apply with judgment | Vague; lacks guardrails; leads to over-decomposition |
| Entanglement between methods | Acceptable cost of decomposition | Red flag — means methods should be merged |
| Method ordering compensates for entanglement | Helps | Does not help |

**Ousterhout's Deep vs. Shallow distinction:**

| Type | Characteristic | Preferred by |
|---|---|---|
| **Deep module** | Simple interface; rich implementation | Ousterhout |
| **Shallow module** | Complex interface relative to implementation | Neither — avoid |

**Ousterhout's Entanglement test:** If understanding method A requires reading method B, they are entangled and should probably be merged.

### Method Length Decision Guide

```
Should I extract a method?

Can I give it a descriptive name that is abstract
relative to its implementation (not redundant)?
      |
      YES → Extract it
      |
      NO  → Do NOT extract (over-decomposition)

Is the extracted method independent of its callers,
or must callers understand its internals to use it safely?
      |
      INDEPENDENT → Extraction is valid
      |
      ENTANGLED   → Reconsider; merging may be better
```

### Comments: Agreed and Disagreed

| Point | Martin | Ousterhout |
|---|---|---|
| Some comments are necessary | Agree | Agree |
| Relative frequency needed | ~1× | ~5–10× more than Martin |
| Comments as documentation | Low trust; verify against code | High trust; avoids re-reading code |
| Long method names vs. comments | Prefer long names | Prefer shorter names + comments |
| Interface comments | Needed for public APIs | Needed for all non-trivial interfaces |
| Implementation comments | Rare; only for surprising behavior | Common; any non-obvious logic |

**Ousterhout's Two Reasons Comments Are Necessary:**
1. **Abstraction** — the only way to define an interface without requiring callers to read the implementation.
2. **Important non-obvious information** — rationale, constraints, invariants that cannot be expressed in code.

**Martin's Comment Trust Model:**
- Read every comment as potential misinformation.
- The best comments tell you something surprising AND verifiable.
- Comments that merely restate code have no value.

### TDD vs. Bundling: Agreed and Disagreed

| Point | Martin | Ousterhout |
|---|---|---|
| Unit tests essential | Agree | Agree |
| Tests enable fearless refactoring | Agree | Agree |
| TDD accurately described as test-first | Agree | Mistakenly described it as write-all-tests-first; corrected |
| TDD discourages design | No | Yes — too tactical |
| TDD produces less coupling | Sometimes (mocks force abstractions) | Rarely in practice |
| TDD vs. bundling quality | About the same | Bundling likely better design outcomes |
| Preferred alternative to "all code then all tests" | TDD | Bundling (coherent unit of code → immediate tests) |

**Ousterhout's Advice If You Use TDD:**
1. Your primary goal must be a clean design, not just passing tests.
2. Do significant and continuous refactoring.
3. Ask: "If I knew then what I know now, would I choose this structure?" If no → refactor.
4. Plan ahead; think about overall design — don't just make the next test pass.
5. Be prepared to throw away and rewrite bad code.

---

## Anti-Patterns Reference

### Code-Level Anti-Patterns

| Anti-Pattern | Symptom | Fix |
|---|---|---|
| **Train wreck** | `a.getB().getC().doThing()` | Apply Law of Demeter; add Tell method |
| **Flag argument** | `doWork(true)` — what does true mean? | Split into two explicit functions |
| **Output argument** | `appendFooter(report)` — modifies argument | Return value instead; or use method on object |
| **Selector argument** | Argument selects behavior | Split into separate functions |
| **Switch statement** | Multiple switch on same type | Polymorphism; bury in Abstract Factory |
| **Side effects** | Function named as query has hidden actions | Name the side effect or separate functions |
| **Null return** | Caller must check for null everywhere | Throw exception or return Special Case object |
| **Null argument** | Passing null to functions | Validate and throw; redesign interface |
| **Dead code** | Code that is never executed | Delete it |
| **Inappropriate intimacy** | Class accesses another's private data | Move behavior; apply encapsulation |
| **Feature envy** | Method uses another class's data more than own | Move method to the class it envies |
| **Speculative generality** | Abstract infrastructure for imaginary future needs | YAGNI — delete it |
| **Primitive obsession** | Using raw strings/ints for domain concepts | Introduce domain types/value objects |
| **Data clump** | Same group of data appears together repeatedly | Extract into a class |
| **Message chain / train wreck** | Long chains of `.get()` calls | Apply Law of Demeter |

### Architecture-Level Anti-Patterns

| Anti-Pattern | Symptom | Fix |
|---|---|---|
| **Dependency cycle** | A depends on B depends on A | DIP or extract new component |
| **Zone of Pain** | Stable + concrete (hard to change) | Add abstractions; apply OCP |
| **Zone of Uselessness** | Unstable + abstract (nobody uses it) | Make concrete or delete |
| **Wrong-direction dependency** | High-level depends on low-level | Invert with interface |
| **Leaking abstraction** | Third-party API types appear in domain code | Wrap with Adapter |
| **Anemic domain model** | Domain objects are just data bags; all logic in services | Move behavior to domain objects |

---

## Key Terminology Reference

| Term | Definition |
|---|---|
| **Actor** (SRP) | A person or group of people who cares about a set of changes — the one stakeholder a class is responsible to |
| **Abstraction** | A simplified way of thinking about something that omits unimportant details |
| **Acceptance test** | Automated test that defines done; written before coding begins |
| **Acyclic Dependencies Principle (ADP)** | Component dependency graph must have no cycles |
| **Anemic domain model** | Domain objects with no behavior; all logic externalized |
| **Boy Scout Rule** | Always leave code cleaner than you found it |
| **Bundling** | Write a coherent unit of code; immediately write tests for it |
| **CCP** | Common Closure Principle — group things that change together |
| **CQS** | Command-Query Separation — a function either queries or commands, never both |
| **CRP** | Common Reuse Principle — don't force users to depend on unused things |
| **Deep module** | Module with simple interface and rich implementation |
| **Dependency Inversion** | High-level modules and low-level modules both depend on abstractions |
| **DTO** | Data Transfer Object — simple struct for moving data across boundaries |
| **DRY** | Don't Repeat Yourself |
| **Entanglement** | When understanding one method requires understanding others — a sign of over-decomposition |
| **Essential duplication** | Same code structure, different meaning — removing it creates wrong coupling |
| **Humble Object** | Thin wrapper at a system boundary; minimal logic; tested via its Logic Object counterpart |
| **Instability (I)** | Fan-out / (Fan-in + Fan-out); 0 = stable, 1 = unstable |
| **Law of Demeter** | Only call methods on objects you own, created, received as argument, or hold as field |
| **Learning test** | Test written to explore and validate third-party library behavior |
| **Main Sequence** | The ideal line in A-I space: D = \|A + I − 1\| = 0 |
| **Mutation testing** | Automated injection of code mutations; surviving mutations = test gaps |
| **PERT** | Program Evaluation and Review Technique — three-point estimation |
| **Plug-in architecture** | High-level core; UI and DB are plug-ins depending on core |
| **REP** | Reuse/Release Equivalence Principle — release and reuse at the same granularity |
| **SAP** | Stable Abstractions Principle — stable components should be abstract |
| **SDP** | Stable Dependencies Principle — depend in the direction of stability |
| **Shallow module** | Module with complex interface relative to its implementation |
| **Special Case pattern** | Return a neutral object instead of null |
| **TCR** | Test && Commit \|\| Revert — automated commit on green, revert on red |
| **TDD** | Test-Driven Development — three laws; red-green-refactor cycle |
| **Tell the Other Guy** | Tell objects what to do; don't ask for data and do it yourself |
| **Viscosity** | Friction in the development process (build, test, debug, deploy speed) |
| **YAGNI** | You Aren't Gonna Need It — don't add abstraction for imagined future needs |
| **Zone of Pain** | Stable + concrete — very hard to change |
| **Zone of Uselessness** | Unstable + abstract — useless because nobody depends on it |

---

## Master Checklist: Code Review

### Naming
- [ ] Names reveal intent
- [ ] No disinformation or noise words
- [ ] Boolean names use `is`/`has`/`should`
- [ ] Name length matches scope

### Functions
- [ ] Does one thing
- [ ] Fewer than 3 parameters
- [ ] No flag/selector arguments
- [ ] No output arguments (use return values)
- [ ] No side effects (or side effects are named)
- [ ] Obeys CQS

### Comments
- [ ] No redundant/noise comments
- [ ] No commented-out code
- [ ] Remaining comments add genuine value
- [ ] API methods have interface documentation

### Formatting
- [ ] Files under 200 lines (500 hard max)
- [ ] Blank lines between concepts
- [ ] Callers above callees
- [ ] No line > 120 characters

### Error Handling
- [ ] No null returns
- [ ] No null arguments
- [ ] Exceptions used (not return codes)
- [ ] Exceptions have one clear meaning

### Classes
- [ ] One actor / one reason to change
- [ ] Policy separated from detail
- [ ] No feature envy
- [ ] SOLID compliant

### Tests
- [ ] F.I.R.S.T. compliant
- [ ] AAA structure
- [ ] One act per test
- [ ] Tests are readable as documentation
- [ ] No dead tests; no ignored tests

### Architecture
- [ ] Dependencies point inward / toward stability
- [ ] No dependency cycles
- [ ] Third-party code wrapped in adapters
- [ ] Data crosses boundaries as simple structs/DTOs
