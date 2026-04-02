# A Philosophy of Software Design — Templates, Frameworks & Processes

---

## Core Model: Complexity

**Complexity** is anything related to the structure of a software system that makes it hard to understand and modify. It is determined by what developers experience when trying to achieve goals — not by system size.

**Formula:**

```
C = Σ (cp × tp)
```

Overall system complexity (C) = sum of each part's complexity (cp) weighted by the fraction of developer time spent on that part (tp). Isolating complexity where it is rarely touched is nearly as good as eliminating it.

### Symptoms of Complexity

| Symptom | Definition | Primary Cause |
|---|---|---|
| **Change amplification** | A seemingly simple change requires modifications in many different places | Dependencies |
| **Cognitive load** | A developer must accumulate a large amount of information to complete a task | Dependencies + Obscurity |
| **Unknown unknowns** | It is not obvious which code must be modified, or what information is needed | Obscurity |

Unknown unknowns are the worst symptom. Change amplification is annoying but manageable. Cognitive load is costly but survivable. Unknown unknowns produce silent bugs.

### Causes of Complexity

| Cause | Definition | What It Produces |
|---|---|---|
| **Dependencies** | Code cannot be understood or modified in isolation; other code must be considered | Change amplification, cognitive load |
| **Obscurity** | Important information is not obvious | Unknown unknowns, cognitive load |

**Complexity is incremental.** No single decision makes a system complex. Hundreds of small dependencies and obscurities accumulate. This requires a zero-tolerance philosophy.

---

## Framework: Tactical vs. Strategic Programming

### Tactical Programming (Anti-Pattern)

- Primary goal: get the current task working as fast as possible
- Each task contributes small bits of complexity ("just a small kludge")
- Complexity accumulates rapidly across many tasks
- Results in a **tactical tornado**: a fast coder who leaves a wake of complexity for others to manage
- **Technical debt** analogy: borrowing time from the future at interest; unlike financial debt, most technical debt is never fully repaid

### Strategic Programming

- Primary goal: produce a great system design that also works
- Treat design as an investment: spend 10–20% of total development time on improvements
- Two types of investment:
  - **Proactive**: try two or three designs before committing; write good documentation now
  - **Reactive**: when a design problem is discovered, fix it instead of patching around it

### Investment Threshold Rule

| Approach | Short-term speed | Long-term speed | Payback period |
|---|---|---|---|
| Tactical | Faster (by ~10–20%) | Slower (by ~10–20%+) | Never recovers |
| Strategic | Slower (by ~10–20%) | Faster | ~6–18 months |

---

## Framework: Deep vs. Shallow Modules

A **module** is any unit of code with an interface and an implementation (class, method, subsystem, service).

**Depth metaphor:** imagine each module as a rectangle. Area = functionality. Top edge = interface complexity. Deep modules have large area and a short top edge.

| Module Type | Interface | Functionality | Value |
|---|---|---|---|
| **Deep** | Simple | Substantial | High: hides complexity, easy to use |
| **Shallow** | Complex relative to what it does | Minimal | Low: adds interface overhead without hiding much |

**Module depth = benefit / cost.** Benefit = functionality. Cost = interface complexity.

**Classitis**: the syndrome of making classes as small as possible, resulting in large numbers of shallow classes with complex collective interfaces. More classes is not better design.

### Interface Components

| Component | Type | Description |
|---|---|---|
| Method signatures | Formal | Names, parameter types, return type, declared exceptions |
| High-level behavior | Informal | What the module does (not how); must be in comments |
| Usage constraints | Informal | Which method must be called first, valid argument ranges, etc. |
| Side effects | Informal | Anything the module does that affects future behavior beyond its return value |

Informal aspects are typically larger and more complex than formal aspects. They can only be captured in comments.

---

## Principle: Information Hiding

Each module should encapsulate design decisions — knowledge embedded in the implementation that does not appear in the interface.

### What to Hide

- Data structures and algorithms (B-tree structure, block layout on disk)
- Protocol implementations (TCP internals)
- Scheduling and resource management
- Format parsers (JSON, HTTP)
- Lower-level constants (page size)
- Higher-level assumptions (most files are small)

### Information Leakage (Anti-Pattern)

**Information leakage** occurs when a design decision is reflected in multiple modules. Both modules now depend on that decision; changing it requires changing both.

| Leakage Type | Description | How to Fix |
|---|---|---|
| Interface leakage | Knowledge appears in the module's public API | Redesign the API to hide the detail |
| Back-door leakage | Two classes independently understand the same format or structure, without exposing it in their interfaces | Merge the classes, or extract a shared encapsulating class |

**Temporal decomposition** is the most common source of leakage: structuring code around the time-order of operations (read-then-parse, open-then-process-then-close) instead of around information. Different execution phases share knowledge of the same data format, so that knowledge leaks across class boundaries. Fix: group code by the knowledge it requires, not the order it executes.

### Information Hiding Checklist

- [ ] Does the module's interface reflect only what callers need, or does it expose internal representation?
- [ ] If two classes share knowledge of a format or structure, should they be merged?
- [ ] Are configuration parameters exposed that could be computed automatically?
- [ ] Is information hidden at multiple levels (class-level AND within-class for private methods and instance variables)?
- [ ] Are defaults provided so callers can ignore unimportant details?

---

## Principle: General-Purpose Modules Are Deeper

**The sweet spot**: implement modules in a *somewhat* general-purpose fashion. Functionality should reflect current needs; the interface should be general enough to support multiple uses.

### Self-Assessment Questions for API Design

1. **What is the simplest interface that covers all my current needs?** Fewer methods serving the same total capability = more general-purpose. Reducing methods only makes sense if each individual method stays simple.
2. **In how many situations will this method be used?** A method designed for exactly one use is a red flag for over-specialization.
3. **Is this API easy to use for my current needs?** If you must write a lot of extra code to use the class, the interface may be too general or too abstract.

### Specialization Placement

| Location | When to use |
|---|---|
| Push specialization **upward** | When lower-level classes provide general mechanisms; keep special-purpose logic in the top-level application layer |
| Push specialization **downward** | When a general interface must be implemented for many specific devices or backends (e.g., device drivers) |

### Eliminating Special Cases in Code

Special cases (if-statements handling edge conditions differently) make code harder to understand and introduce bugs. Design the normal case so it automatically handles edge cases:

- Represent "no selection" as an empty selection (start == end) rather than a boolean flag
- Define operations so they produce correct results on empty or zero inputs without special checks
- Use a single test at the top of the critical path that handles all edge cases at once; branch to separate handling only when needed

---

## Principle: Different Layer, Different Abstraction

Each layer in a software stack should provide a *different* abstraction from the layers above and below it. If adjacent layers provide the same abstraction, the decomposition is wrong.

### Pass-Through Methods (Anti-Pattern)

A **pass-through method** does nothing except call another method with the same or nearly identical signature. It adds interface complexity without adding functionality and signals confused responsibility.

**Fixes for pass-through methods:**

| Option | When to use |
|---|---|
| Expose the lower-level class directly to callers | When the higher level adds no value |
| Redistribute functionality between classes | When responsibilities overlap |
| Merge the classes | When they cannot be cleanly disentangled |

**When interface duplication is acceptable:**
- **Dispatchers**: a method that selects among several implementations based on arguments — it contributes real functionality even with a shared signature
- **Multiple implementations of one interface**: disk drivers, stream adapters — they reduce cognitive load once you know one implementation

### Decorators (Use Sparingly)

A **decorator** extends an existing object with new functionality while providing the same API. Decorators create shallow classes and pass-through methods. Before creating a decorator:

1. Can the new functionality be added directly to the underlying class?
2. Can it be merged with the use case that needs it?
3. Can it be merged with an existing decorator?
4. Can it be implemented as a stand-alone class that does not wrap the base class?

### Pass-Through Variables (Anti-Pattern)

A **pass-through variable** is passed through a long chain of methods even though intermediate methods have no use for it. It forces all intermediate methods to know about its existence.

**Solutions:**

| Solution | Description | Tradeoff |
|---|---|---|
| Store in a shared object | If top and bottom methods both access an existing shared object, store it there | Only works if a suitable object exists |
| Global variable | Eliminates passing; accessible everywhere | Prevents multiple independent instances; usually bad |
| **Context object** | A single object holding all application-global state; passed to constructors and stored as instance variables | Preferred solution; enables multiple instances; easy to test |

A **context object** unifies global state, eliminates pass-through variables, and makes testing easier (test code modifies context fields). Variables in a context should ideally be immutable to avoid thread-safety issues.

---

## Principle: Pull Complexity Downward

When unavoidable complexity exists in a module, the developer should absorb it rather than passing it to callers. More users than developers means user simplicity takes priority.

**Pull complexity down when:**
- (a) The complexity is closely related to the class's existing functionality
- (b) Pulling it down simplifies callers elsewhere
- (c) Pulling it down simplifies the class's interface

**Do not pull complexity down when:**
- The complexity belongs to a different concern (information leakage)
- Doing so makes the class's interface more complex, not simpler

### Configuration Parameters (Anti-Pattern Warning)

Configuration parameters move complexity upward to users and administrators. Prefer computing configuration automatically. Before exposing a parameter, ask: *Will users or higher-level modules be able to determine a better value than we can here?* If no, compute it internally. If yes, provide a sensible default so the parameter is only needed in exceptional cases.

---

## Decision Guide: Combine or Separate?

### Signals to Bring Code Together

| Signal | Explanation |
|---|---|
| They share information | Both depend on the same format, structure, or knowledge |
| They are always used together (bidirectionally) | Using one always implies using the other |
| They overlap conceptually | A simple higher-level category contains both |
| You cannot understand one without reading the other | Strong dependency between them |
| Combining would simplify the interface | Merging could eliminate an intermediate data-passing step |
| Combining eliminates duplication | The same code pattern would otherwise appear in both |

### Signals to Keep Code Separate

| Signal | Explanation |
|---|---|
| They are truly independent | Separating lets developers focus on one without the other |
| Combining would create an overly complex class | One class for the entire application is obviously wrong |
| The relationship is one-directional | A disk block cache always uses a hash table, but hash tables serve many other purposes — keep them separate |
| They serve different general-purpose vs. special-purpose roles | General mechanisms belong in one place, special-purpose use-case code in another |

### Method Splitting Decision Tree

```
Should I split this method?
├── Is there a cleanly separable subtask?
│   ├── Yes → Can someone read the child without knowing the parent?
│   │          AND can someone read the parent without knowing the child's implementation?
│   │   ├── Yes → Extract the subtask (child method). Safe split.
│   │   └── No → Do NOT split (Conjoined Methods red flag)
│   └── No → Does the method do multiple unrelated things with an overly complex interface?
│       ├── Yes → Split into separate methods, each visible to callers.
│       │         Good only if: each result is simpler; most callers need only one of the new methods.
│       └── No → Keep the method as-is. Length alone is not a reason to split.
└── Would joining two existing methods produce a deeper, simpler result?
    └── Yes → Join them.
```

**Key rule**: depth is more important than length. A 200-line method with a simple interface and simple signature is better than five 40-line shallow methods.

---

## Framework: Defining Errors Out of Existence

Exception handling is one of the largest sources of complexity. The goal is to reduce the number of places where exceptions must be handled.

### Four Techniques (in order of preference)

| Technique | Description | When to use |
|---|---|---|
| **1. Define errors out of existence** | Redefine the operation's semantics so the problematic condition is no longer an error | When the caller gains little from knowing about the condition; when a broader definition of "success" is natural |
| **2. Mask exceptions** | Detect and handle the exception at a low level; higher levels never see it | When the exception is transient or retryable (e.g., lost network packet); when the low-level handler is used by many callers |
| **3. Aggregate exceptions** | Let exceptions propagate to a single high-level handler that covers many cases | When many methods throw the same type of exception for the same class of problem (e.g., missing HTTP parameter) |
| **4. Just crash** | Print diagnostics and abort | When the error is unrecoverable, extremely rare, and handling code would add more complexity than value (e.g., out-of-memory in a non-replicated system) |

### Decision Guide: Which Technique?

```
Can the operation's semantics be redefined so this condition is no longer an error?
├── Yes → Define it out of existence.
└── No → Can the exception be handled entirely within a low-level module?
    ├── Yes → Mask it.
    └── No → Is this the same class of error that many other methods produce?
        ├── Yes → Aggregate: let it propagate to a single top-level handler.
        └── No → Is recovery impossible / pointless?
            ├── Yes → Crash with a clear message.
            └── No → Handle it, but only where the information is actually needed.
```

### Exception Aggregation Pattern

When a system processes a series of requests, define a single exception type that aborts the current request, cleans up state, and allows the next request to proceed. Catch it in one place near the top of the request-handling loop. Different subclasses encode different error messages; the top-level handler formats and returns the error. This keeps error-formatting logic close to where errors are detected, and error-response logic in one place.

### What Not to Do with Exceptions

| Anti-Pattern | Problem |
|---|---|
| Throw an exception for every suspicious condition | Proliferates handlers; callers often don't know what to do either |
| Catch exceptions at every call site separately | Creates duplicated handlers; use aggregation instead |
| Put error details only in the commit log | Developers won't find it there; put it in the code |
| Expose exceptions that callers have no way to recover from | Forces complexity on callers for no benefit |

---

## Process: Design It Twice

Before committing to an implementation, design at least two substantially different alternatives.

### Steps

1. **Rough out two or more approaches** — make them radically different (line-oriented vs. character-oriented vs. range-oriented; linked list vs. array vs. gap buffer)
2. **For each alternative, list pros and cons** across these dimensions:
   - Simplicity of interface for higher-level code
   - Generality / reusability
   - Efficiency of implementation
   - Information hiding quality
3. **Compare** — the best choice may be one alternative, or a synthesis of features from multiple alternatives
4. **If none is attractive**, use the identified weaknesses to drive new designs
5. **Apply at multiple levels**: interface design first, then implementation design, then high-level system decomposition

**Time investment**: for a class-sized module, 1–2 hours. Small relative to implementation time. The mental habit also improves design skills over time.

---

## Framework: Comments as Design Tools

### Four Comment Categories

| Category | Location | Content | Priority |
|---|---|---|---|
| **Interface** | Before class or method declaration | What it does, arguments, return value, side effects, exceptions, preconditions | Highest — write every class and method |
| **Data structure member** | Next to field declaration | What the variable represents, units, boundary conditions, null meaning, ownership, invariants | High — write for every field |
| **Implementation** | Inside method bodies | What a block does (not how) and *why* it exists | Moderate — only where non-obvious |
| **Cross-module** | Central designNotes file + short references at use sites | Design decisions that affect multiple modules | Rare but critical when needed |

### Write Comments First Process

1. Write the **class interface comment** before any implementation
2. Write **interface comments and signatures** for the most important public methods (leave bodies empty)
3. Iterate on these comments until the structure feels right
4. Write **declarations and comments for important instance variables**
5. Fill in **method bodies**, adding implementation comments as needed
6. For each new method discovered during implementation, write its interface comment before its body

When code is done, comments are done. No backlog.

### Comment Quality Test

After writing a comment, ask: *Could someone who has never seen the code write this comment just by looking at the code next to it?* If yes, the comment adds no value — it repeats the code. Delete it or rewrite it to add information that is not in the code.

### What Interface Comments Must Cover (Method)

- [ ] One or two sentences describing overall behavior as perceived by callers
- [ ] Each argument: meaning, units, valid range, constraints, relationships between arguments
- [ ] Return value: meaning, units, edge cases
- [ ] Side effects: anything the method does beyond returning a value that affects future behavior
- [ ] Exceptions that can be thrown
- [ ] Preconditions: what must be true before this method is called

### What Interface Comments Must Cover (Class)

- [ ] Overall abstraction: what does an instance of this class represent?
- [ ] Capabilities provided
- [ ] Limitations (threading model, maximum size, etc.)
- [ ] High-level usage pattern if non-obvious

### Lower-Level Comment Precision: Questions to Answer for Variables

- What are the units?
- Are boundary conditions inclusive or exclusive?
- If null is permitted, what does it mean?
- Who is responsible for freeing/closing this resource?
- What invariants always hold for this variable?

### Higher-Level Comment Questions

- What is this code trying to do?
- What is the simplest thing I can say that explains everything in this block?
- What is the most important thing about this code?
- How did we get here? (What conditions led to this code being executed?)

---

## Framework: Choosing Names

### Name Quality Criteria

| Criterion | Test |
|---|---|
| **Precision** | If someone sees this name without its declaration, documentation, or usage context, can they guess what it refers to? |
| **Consistency** | Is the same name always used for the same concept, and never for any other concept? |
| **No extra words** | Does every word carry useful information, or are some words generic filler (Object, Field, Data)? |
| **Creates an image** | Does the name focus on what is most important about the entity? |

### Naming Rules

1. **Boolean variables should always be predicates** — a name like `cursorVisible` is clearer than `blinkStatus`
2. **Focus on what a variable represents, not how it is manipulated** — write nouns, not verbs
3. **When the same concept appears with variants, use a common name plus a distinguishing prefix** — `srcFileBlock` and `dstFileBlock`, not `block1` and `block2`
4. **Loop variable length should scale with loop length** — `i` and `j` are fine for short loops; use descriptive names for long loops or nested loops where the iteration variable is accessed in complex ways
5. **Never use the same name for two different purposes** — this was the root cause of a six-month bug hunt
6. **The greater the distance between declaration and use, the longer the name should be**
7. **If you cannot find a precise, intuitive, short name, the variable may not have a clean design** — consider refactoring

### "Not This / This" Name Examples

| Bad Name | Problem | Better Name |
|---|---|---|
| `getCount()` | Too generic — count of what? | `numActiveIndexlets()` |
| `x`, `y` (for file position) | Could mean pixel coordinates | `charIndex`, `lineIndex` |
| `blinkStatus` | "Status" is vague for a boolean; "blink" is vague | `cursorVisible` |
| `result` (when method has no return value) | Misleading; tells you nothing about contents | `mergedLine`, `totalChars` |
| `VOTED_FOR_SENTINEL_VALUE` | Says it's special but not what special means | `NOT_YET_VOTED` |
| `block` (for two different concepts) | Ambiguous; caused a 6-month bug | `fileBlock`, `diskBlock` |
| `selection` (as argument to `delete`) | Too specific to UI context; method accepts any range | `range` |

---

## Process: Modifying Existing Code Strategically

### The Strategic Modification Mindset

When making a change, ask: *If I had designed this system from scratch with this change in mind, what would the design look like?* Work toward that design. Do not take the minimum change that makes the feature work.

### Comment Maintenance Rules

| Rule | Rationale |
|---|---|
| Keep comments physically close to the code they describe | Developers will see them when changing the code |
| Put implementation comments at the narrowest scope that includes all referenced code | Keeps comments near what they describe |
| Place interface comments in the code file next to the method body, not in the header | Developers are in the code file when they make changes |
| Do not put design rationale only in commit messages | Developers won't look there; put it in the code |
| Document each design decision exactly once | Duplication means some copies go stale |
| Use `// See "X" in designNotes` for cross-module decisions | Single authoritative copy; clear pointer from each use site |
| Scan diffs before committing; verify each code change is reflected in comments | Pre-commit check catches stale documentation |
| Higher-level comments are easier to maintain | They describe intent rather than mechanics; only major behavior changes invalidate them |

---

## Framework: Consistency

### Forms of Consistency to Establish

| Form | What it covers |
|---|---|
| Names | Use the same name for the same concept everywhere; never use the same name for different concepts |
| Coding style | Indentation, brace placement, declaration order, commenting format |
| Interface patterns | Multiple implementations of the same interface; once you know one, you know all |
| Design patterns | Use standard solutions for standard problems (model-view-controller, etc.) |
| Invariants | Properties of variables or structures that always hold; document them; make them the basis of code reasoning |

### Ensuring Consistency: Mechanisms

1. **Document** — write down conventions; place them where developers will see them (project Wiki, README); review on boarding
2. **Enforce** — automated checkers run before commits; linters; compiler flags
3. **Code reviews** — reviewers enforce conventions and educate new developers
4. **When in Rome** — when working in a new file, look at existing code and follow what you see; do not introduce inconsistency for a "better idea" unless the team agrees the old convention should be fully replaced everywhere

### Do Not Change Conventions Unless

- You have significant new information that wasn't available when the old convention was established, AND
- The new approach is so much better that it is worth updating all existing uses

When upgrading, eliminate the old convention completely — leave no trace.

---

## Checklist: Making Code Obvious

### Things That Make Code More Obvious

- [ ] Precise, meaningful names (Chapter 14)
- [ ] Consistent patterns (Chapter 17)
- [ ] Judicious white space: blank lines between major blocks; space within statements to show structure; indented parameter documentation
- [ ] Comments that add information not present in the code (not repeating it)
- [ ] Interface comments for event-handler functions that state when they are invoked
- [ ] Specific container types rather than generic pairs/tuples
- [ ] Matching declaration type to allocation type (avoid `List<X> x = new ArrayList<X>()` where `ArrayList` properties matter)
- [ ] Code that conforms to reader expectations; when it must diverge, document why

### Things That Make Code Less Obvious

| Pattern | Problem | Fix |
|---|---|---|
| **Event-driven code** | Control flow cannot be traced statically; which function is called depends on runtime registration | Add interface comment to each handler stating when it is invoked |
| **Generic containers** (`Pair`, `std::pair`) | Elements have generic names (`getKey()`, `getValue()`) that reveal nothing | Define a specific class or struct with meaningful field names |
| **Declaration type ≠ allocation type** | `List<X> x = new ArrayList<X>()` — performance and threading properties of ArrayList may matter, but declaration hides this | Match declaration to allocation type |
| **Code that violates reader expectations** | A `main()` that does not exit when it returns; a constructor that starts background threads | Document the non-obvious behavior explicitly at the point of divergence |

---

## Framework: Performance Design

### Phase 1 — Design for Natural Efficiency

Develop awareness of operations that are fundamentally expensive:

| Operation | Approximate Cost |
|---|---|
| Network round-trip (datacenter) | 10–50 µs = tens of thousands of instructions |
| Network round-trip (wide area) | 10–100 ms |
| Disk I/O | 5–10 ms = millions of instructions |
| Flash storage | 10–100 µs |
| Dynamic memory allocation (malloc/new) | Significant overhead for allocation, freeing, GC |
| Cache miss (DRAM fetch) | ~200–300 instruction times |

Choose naturally efficient approaches when they are equally clean: hash table over ordered map when ordering is not needed; array-of-structs over array-of-pointers; sequential-access defaults over random-access APIs.

**Simpler code is usually faster**: fewer special cases, fewer layer crossings, fewer redundant operations.

### Phase 2 — Measure Before Optimizing

1. Measure the system's existing behavior in detail (not just top-level performance)
2. Identify a small number of specific hot spots
3. Form a hypothesis about the fix
4. Implement the fix
5. Re-measure to confirm improvement
6. If no measurable improvement, revert the change

### Phase 3 — Design Around the Critical Path

When a fundamental fix (cache, different algorithm) is not available:

1. **Identify the critical path**: the minimum code that must execute for the most common case
2. **Ignore existing structure**: imagine writing a new method that handles only the critical path with ideal data structures
3. **Minimize special-case checks on the critical path**: ideally one `if` at the top that handles all edge cases together; branch to separate handling only when the test fails
4. **Design the class around this ideal**: apply clean design principles while keeping the critical path intact
5. **Move special-case handling off the critical path**: performance is less important for edge cases; optimize clarity there instead

---

## Framework: Decide What Matters

**Good taste** is the ability to distinguish what matters from what does not. Structure the system around things that matter; minimize the footprint of things that do not.

### How to Identify What Matters

- Look for **leverage**: does solving this problem also solve many others? Does knowing this fact make many other facts easy to understand?
- Prefer general-purpose interfaces: they handle more situations and provide more leverage than special-purpose ones
- Invariants are high-leverage: once established, they allow reasoning across many situations
- When in doubt, form a hypothesis, commit to it, build under that assumption, and learn from the result

### Emphasis Techniques

| Technique | How |
|---|---|
| **Prominence** | Put important things in interface documentation, names, parameters of heavily used methods |
| **Repetition** | Key ideas appear in multiple places (interface comment, variable name, high-level comment) |
| **Centrality** | The things that matter most determine the structure around them (e.g., the device driver interface shapes all of OS I/O) |

### Two Mistakes in Deciding What Matters

| Mistake | Result |
|---|---|
| Treat too many things as important | Clutter; too many arguments; shallow classes; forced awareness of irrelevant distinctions (buffered vs. unbuffered I/O) |
| Fail to recognize something is important | Important information is hidden; important functionality is unavailable; developers recreate it repeatedly; unknown unknowns |

---

## Red Flags Reference

The presence of any of these symptoms suggests a design problem.

| Red Flag | Description | Chapter |
|---|---|---|
| **Shallow Module** | Interface is not much simpler than the implementation | 4 |
| **Information Leakage** | A design decision is reflected in multiple modules | 5 |
| **Temporal Decomposition** | Code structure mirrors execution order rather than information hiding | 5 |
| **Overexposure** | An API forces callers to be aware of rarely used features in order to use common ones | 5 |
| **Pass-Through Method** | A method does almost nothing except call another method with a similar signature | 7 |
| **Repetition** | A non-trivial code pattern is repeated over and over | 9 |
| **Special-General Mixture** | Special-purpose code is not cleanly separated from general-purpose code | 9 |
| **Conjoined Methods** | Two methods have so many dependencies that you cannot understand one without understanding the other | 9 |
| **Comment Repeats Code** | All information in a comment is immediately obvious from the adjacent code | 13 |
| **Implementation Documentation Contaminates Interface** | Interface comment describes implementation details that users do not need | 13 |
| **Vague Name** | A variable or method name is broad enough to refer to many different things | 14 |
| **Hard to Pick Name** | It is difficult to find a precise, intuitive name for a variable or method | 14 |
| **Hard to Describe** | A complete description of a variable or method requires a long, complicated comment | 15 |
| **Nonobvious Code** | The behavior or meaning of code cannot be understood with a quick reading | 18 |

---

## Design Principles Summary

The 16 numbered design principles from the book, in order:

1. Complexity is incremental: sweat the small stuff
2. Working code isn't enough
3. Make continual small investments to improve system design (10–20% of time)
4. Modules should be deep
5. Interfaces should make the most common usage as simple as possible
6. It is more important for a module to have a simple interface than a simple implementation
7. General-purpose modules are deeper
8. Separate general-purpose and special-purpose code
9. Different layers should have different abstractions
10. Pull complexity downward
11. Define errors out of existence
12. Design it twice
13. Comments should describe things that are not obvious from the code
14. Software should be designed for ease of reading, not ease of writing
15. The increments of software development should be abstractions, not features
16. Separate what matters from what does not matter; emphasize what matters

---

## Software Trends: Evaluation Guide

| Trend | Benefit | Risk / Limit |
|---|---|---|
| **Object-oriented programming** | Interface inheritance reuses abstractions; information hiding via private members | Implementation inheritance creates dependencies between parent and subclasses; deep hierarchies increase complexity |
| **Interface inheritance** | Allows many implementations of one interface; increases interface depth | Only works if the interface truly captures the essential features of all implementations |
| **Implementation inheritance** | Reduces code duplication; reduces change amplification | Creates hidden dependencies; subclasses may need knowledge of parent internals; prefer composition instead |
| **Agile development** | Incremental and iterative; fixes early design mistakes while system is small | Risk of tactical programming; features instead of abstractions; deferred design decisions accumulate debt |
| **Unit tests** | Enables confident refactoring; catches bugs early; high code coverage | Do not eliminate design work; tests are not a substitute for clean design |
| **Test-driven development** | Writing tests first clarifies expected behavior; useful for bug fixes (write failing test, then fix) | Focuses on features not abstractions; encourages tactical programming; easy to skip design thinking |
| **Design patterns** | Well-known solutions to common problems; reduce cognitive load for readers | Over-application; forcing a pattern onto a problem it does not fit; the pattern itself is not the goal |
| **Getters and setters** | Allow future addition of logic without changing the interface | Expose instance variables indirectly; shallow methods; increase interface complexity without functionality |

**Evaluation heuristic**: when encountering any new development paradigm, ask: *Does this reduce complexity in large software systems?*

---

## Inheritance Usage Guide

| Situation | Recommendation |
|---|---|
| Multiple implementations of the same interface | Use interface inheritance freely; it deepens the interface |
| Shared implementation across subclasses | Prefer composition (helper classes) over implementation inheritance |
| Must use implementation inheritance | Separate parent-managed state from subclass-managed state; subclasses access parent state through parent methods only |
| Deep inheritance hierarchies with shared instance variables | Red flag: high coupling; consider flattening |

---

## Context Object Pattern

Use when: global state must be accessible across many layers without threading it through every function signature.

**Structure:**
- One context object per system instance
- Stores configuration, shared subsystems, performance counters — anything that would otherwise be a pass-through variable or global
- Passed to constructors; stored as instance variables in major objects
- Only appears as an explicit argument in constructors

**Benefits over globals:**
- Multiple instances can coexist in the same process (important for testing)
- Easy to change global configuration in tests by modifying context fields
- All global state is in one place — easy to audit

**Risks:**
- Variables in the context may not have obvious purpose or users
- Without discipline, becomes a grab-bag of nonobvious dependencies
- Variables should be immutable where possible to avoid thread-safety issues

---

## Cross-Module Documentation Pattern

When a design decision affects multiple modules and no obvious single place exists to put the documentation:

1. Create a file called `designNotes` at the project root
2. Divide it into clearly labeled sections, one per major cross-module topic
3. Write the full explanation once in `designNotes`
4. At each piece of code that depends on the decision, add a short comment: `// See "TopicName" in designNotes`

**Tradeoff**: the documentation is not near the code that depends on it, so it may drift. Mitigate by keeping `designNotes` entries high-level and abstract.
