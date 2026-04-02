# The Design of Everyday Things — Practitioner's Reference

---

## Chapter 1: The Psychopathology of Everyday Things

### The Six Fundamental Principles of Good Design

| Principle | Definition | Design Question It Answers |
|---|---|---|
| **Affordances** | Relationship between an object's properties and an agent's capabilities that determines possible interactions | What can be done with this? |
| **Signifiers** | Perceivable signals that communicate where and how to act | Where do I act? |
| **Constraints** | Restrictions that limit possible actions | What is NOT possible? |
| **Mappings** | Spatial or conceptual relationships between controls and their effects | Which control produces which effect? |
| **Feedback** | Information sent back to the user about the result of an action | Did it work? What happened? |
| **Conceptual Model** | Simplified mental explanation of how something works | How does this thing work? |

---

### Affordances vs. Signifiers — Distinction Table

| Term | What It Is | Who Determines It | Examples |
|---|---|---|---|
| **Affordance** | Possible action given object properties + agent capabilities | Relationship (not designed in isolation) | Glass affords transparency; a step affords climbing |
| **Anti-affordance** | Property that prevents interaction | Relationship | Glass wall prevents passage |
| **Signifier** | Perceivable indicator of where/how to act | Designed (or emergent) | Push plate on door, dotted line on form, worn path on grass |
| **Perceived affordance** | What the user believes they can do | User's perception | User thinks button is clickable |

**Key distinction:** Affordances exist in the relationship between object and actor. Signifiers communicate. A signifier can be an affordance (handle both allows grip AND signals grip here), but they are not the same thing.

---

### System Image Model

```
Designer's Mental Model
        |
        v
   PRODUCT/SYSTEM
  (System Image = all
   perceivable information:
   structure, labels, docs,
   signifiers, manuals)
        |
        v
User's Mental Model
```

**Problem:** Designer and user never communicate directly. All communication goes through the system image.

**Design implication:** The designer must ensure the system image accurately reflects the intended conceptual model.

---

### Conceptual Model Quality Checklist

- [ ] Does the interface make the system's state visible?
- [ ] Does the interface make the causal relationships between controls and effects clear?
- [ ] Is the conceptual model consistent with how users already think about similar systems?
- [ ] Can the user predict the results of their actions before taking them?
- [ ] When something goes wrong, does the interface help the user diagnose what happened?

---

### Seven Fundamental Design Principles (Norman's)

1. **Discoverability** — It is possible to determine what actions are possible and the current state of the device.
2. **Feedback** — There is full and continuous information about the results of actions and the current state of the product.
3. **Conceptual Model** — The design projects a good conceptual model, enabling the user to predict the effects of their actions.
4. **Affordances** — The proper affordances exist to make the desired actions possible.
5. **Signifiers** — Effective use of signifiers ensures discoverability and that feedback is well communicated.
6. **Mappings** — The relationship between controls and their effects follows the principles of good mapping, enhanced as much as possible through spatial layout and temporal contiguity.
7. **Constraints** — Providing physical, logical, semantic, and cultural constraints guides actions and eases interpretation.

---

## Chapter 2: The Psychology of Everyday Actions

### The Two Gulfs

| Gulf | Definition | Symptom | Design Fix |
|---|---|---|---|
| **Gulf of Execution** | Gap between user's goal and the available actions/controls | "I don't know how to do what I want to do" | Better signifiers, affordances, mapping, feedforward |
| **Gulf of Evaluation** | Gap between system state and user's ability to interpret it | "I can't tell if what I did worked" | Better feedback, legibility of system state |

**Bridging tools:**
- **Feedforward** (addresses execution gulf): information that helps answer "what can I do?" and "how do I do it?"
- **Feedback** (addresses evaluation gulf): information that communicates "what happened?" and "did I achieve my goal?"

---

### The Seven Stages of Action

```
1. GOAL         — Form the goal
        |
        v
2. PLAN         — Plan the action sequence
        |
        v
3. SPECIFY      — Specify the action sequence
        |
        v
4. PERFORM      — Execute the action
        |
        v
5. PERCEIVE     — Perceive the state of the world
        |
        v
6. INTERPRET    — Interpret the state of the world
        |
        v
7. COMPARE      — Compare outcome with goal
```

**Two phases:**
- **Execution phase:** Goal → Plan → Specify → Perform (doing)
- **Evaluation phase:** Perceive → Interpret → Compare (checking)

---

### Seven Questions Designers Must Answer (one per stage)

| Stage | Question the User Asks | Design Must Provide |
|---|---|---|
| Goal | What do I want to accomplish? | Legible purpose/function |
| Plan | What are the alternative action sequences? | Discoverability of options |
| Specify | What action can I do now? | Clear affordances and signifiers |
| Perform | How do I do it? | Physical controls that match intent |
| Perceive | What happened? | Feedback (visible state change) |
| Interpret | What does it mean? | Legible output / system state |
| Compare | Did I accomplish my goal? | Confirmation feedback |

---

### Three Levels of Processing

| Level | Type | Speed | Consciousness | Role in Design |
|---|---|---|---|---|
| **Visceral** | Subconscious, automatic | Fastest | None | First impression; aesthetic response; danger/safety signals |
| **Behavioral** | Learned skill execution | Fast | Low | Habitual use; muscle memory; routine tasks |
| **Reflective** | Deliberate thought | Slow | Full | Problem-solving, learning, reasoning, blame/praise |

**Design implication:** Most daily interaction operates at the behavioral level. Errors often occur at the boundary between behavioral (automatic) and reflective (deliberate) processing.

---

### Emotion and Design — Three-Level Matrix

| Processing Level | Emotional Tone | Design Target |
|---|---|---|
| Visceral | Immediate like/dislike | Aesthetics, first contact, sensory qualities |
| Behavioral | Satisfaction/frustration during use | Usability, control, feedback, flow |
| Reflective | Pride, guilt, memory, meaning | Brand, story, self-image, ownership |

---

### Learned Helplessness — Recognition and Prevention

**Pattern:** User repeatedly fails → attributes failure to personal inadequacy → stops trying → avoids the system.

**Cause:** Bad design, not user incompetence.

**Prevention checklist:**
- [ ] Errors produce clear, non-blaming feedback
- [ ] Recovery paths are always available
- [ ] System provides enough guidance that competent effort succeeds
- [ ] Error messages explain what to do next (not just what went wrong)

---

## Chapter 3: Knowledge in the Head and in the World

### Knowledge in the Head vs. Knowledge in the World

| Dimension | Knowledge in the Head | Knowledge in the World |
|---|---|---|
| **Retrieval** | Requires recall; can fail | Available at point of use; reliable |
| **Learning required** | Yes — must be learned and retained | Minimal — information is in the environment |
| **Efficiency when learned** | High — fast, no lookup needed | Lower — must interpret environment each time |
| **Error when knowledge degrades** | High — memory fades, interferes | Low — information remains stable |
| **Aesthetics** | Cleaner interface | May add visual complexity |
| **Adaptability** | Learned knowledge transfers to similar systems | World knowledge is context-specific |

**Design principle:** Exploit both. Put critical safety/error-recovery knowledge in the world. Allow expert knowledge in the head to develop for efficiency.

---

### Memory Types and Design Implications

| Memory Type | Capacity | Duration | Design Implication |
|---|---|---|---|
| **Working / Short-term memory (STM)** | ~4–5 chunks | Seconds | Never require users to hold more than ~4–5 items mentally; reduce memory load |
| **Long-term memory (LTM)** | Effectively unlimited | Years | Allow patterns and schemas to form; support recognition over recall |
| **Prospective memory** | Task-dependent | Hours–days | Provide external reminders; place cues at the moment action is needed |
| **Procedural (how-to) knowledge** | Skill-based | Persistent once trained | Build consistent interaction patterns; consistency reduces relearning |
| **Declarative (fact) knowledge** | Limited without rehearsal | Fades without use | Don't rely on users remembering infrequently used facts |

---

### Memory Aids — Design Patterns

| Pattern | Mechanism | Example |
|---|---|---|
| **Reminders at point of action** | Place cue where action occurs | Sign on door you must exit through |
| **Forcing function** | Prevents proceeding without completing step | ATM requires card retrieval before cash dispensed |
| **Natural mapping** | Spatial layout encodes information | Stovetop controls arranged to mirror burners |
| **Constraints** | Limit choices so fewer options must be remembered | Color coding, shaped connectors |
| **Checklists** | Externalize procedural steps | Surgical safety checklist |

---

### Approximate vs. Precise Knowledge

**Key insight:** People do not need to know things precisely — they need to know them well enough to accomplish their goals.

**Design application:** Do not require users to enter or recall precise data when approximate is sufficient. Round, simplify, provide defaults.

---

### Natural Mapping — Levels of Quality

| Level | Description | Example |
|---|---|---|
| **Best** | Controls mounted directly on the thing they control | Lamp switch on the lamp itself |
| **Good** | Controls immediately adjacent, in same spatial arrangement | Cooktop burner knobs directly beneath burners |
| **Acceptable** | Controls in same spatial layout as items controlled | Four burner knobs on panel arranged to match burner layout |
| **Poor** | Controls in single row unrelated to spatial arrangement | Four knobs in a row for burners not in a row |

---

### Transactive Memory

**Definition (Daniel Wegner):** Distributed memory across people and systems — knowing who/what knows what, rather than knowing everything yourself.

**Design implication:** Systems that act as external memory (contact lists, search engines, notes apps) change how people use their own internal memory. Design for this: make retrieval easy, reliable, and fast.

---

## Chapter 4: Knowing What to Do — Constraints, Discoverability, and Feedback

### Four Kinds of Constraints

| Type | Mechanism | Example |
|---|---|---|
| **Physical** | Physical properties limit possible actions | USB plug can only insert one way; round peg/square hole |
| **Cultural** | Shared conventions about acceptable behavior | Red = stop/danger; arrows indicate direction |
| **Semantic** | Meaning of the situation constrains action | Windshield wiper is on outside of car — only faces outside |
| **Logical** | Logic of the situation constrains action | Only one screw left — it must go in the remaining hole |

---

### Forcing Functions

**Definition:** A physical or procedural constraint that prevents incorrect actions or forces correct sequencing.

| Type | Definition | Example |
|---|---|---|
| **Interlock** | Operations must occur in sequence; one step enables the next | Car won't start unless in Park; microwave won't run with door open |
| **Lock-in** | Keeps an active operation active; prevents premature stopping | Computer asks "Are you sure?" before shutting down |
| **Lockout** | Prevents entering a dangerous space or mode | Safety guard on power saw; circuit breaker |

---

### Constraints Decision Tool

```
Does the wrong action cause harm or significant error?
        |
       YES                    NO
        |                      |
Use forcing function    Use signifier/feedback
        |
Which type?
        |
Can you prevent entry into dangerous state?
   YES --> Lockout
        |
Can you prevent exit from required state?
   YES --> Lock-in
        |
Must actions occur in fixed sequence?
   YES --> Interlock
```

---

### Feedback Requirements

| Feedback Characteristic | Good | Bad |
|---|---|---|
| **Timing** | Immediate (< 100ms perceived as instant) | Delayed — user loses causal connection |
| **Informativeness** | Tells what happened AND current state | Confirms action only, not result |
| **Priority** | Matches urgency — critical = salient, routine = subtle | All feedback at same intensity (alarm fatigue) |
| **Interruption** | Only interrupts when truly necessary | Frequent interruption for non-critical events |
| **Persistence** | Persistent for state; transient for acknowledgment | Persistent feedback for transient events (flashing lights) |

---

### Conventions and Standardization

**When to standardize:** When natural mappings are impossible and the cost of everyone learning different conventions is too high.

**Standardization is a design tool of last resort** — it solves the mapping problem by social agreement when better design cannot.

**Changing standards checklist:**
- [ ] Is the new standard genuinely superior to the old?
- [ ] Is the installed base small enough to manage the transition?
- [ ] Can a transition period with dual support be managed?
- [ ] Is there an authority capable of enforcing the new standard?

---

### Sound Design Principles (Feedback via Audio)

| Principle | Application |
|---|---|
| Sounds should be informative but not annoying | Use natural sounds when possible; reserve harsh tones for genuine alerts |
| Sound should confirm intended action | Click, chime, or tone acknowledges the action taken |
| Critical alarms must be distinguishable | Different pitch, rhythm, or pattern for different severity levels |
| Accidental sounds must be suppressible | Users must be able to silence non-critical audio feedback |

---

## Chapter 5: Human Error? No, Bad Design

### Error Taxonomy

```
ERRORS
├── SLIPS (right goal, wrong action; automatic behavior fails)
│   ├── Action-based slips
│   │   ├── Capture error — habitual action takes over (different-but-similar routine executes)
│   │   ├── Description-similarity error — action applied to wrong but similar object
│   │   └── Mode error — correct action for wrong mode
│   └── Memory-lapse slips — forgetting to execute a step (step skipped or dropped)
│
└── MISTAKES (wrong goal or wrong plan; conscious decision is wrong)
    ├── Rule-based mistakes — apply the wrong rule to a situation
    ├── Knowledge-based mistakes — insufficient/incorrect understanding of system
    └── Memory-lapse mistakes — forgetting the goal or plan mid-execution
```

---

### Slip vs. Mistake — Decision Table

| Question | Slip | Mistake |
|---|---|---|
| Was the goal correct? | Yes | No |
| Was conscious attention involved? | No — automatic | Yes — deliberate |
| Was the error in execution? | Yes | No — error in planning/decision |
| Typical cause | Distraction, fatigue, interruption | Incorrect mental model, wrong rule applied |
| Design fix focus | Reduce interruptions; add feedback/forcing functions | Improve conceptual model; better feedback on system state |

---

### Rasmussen's Three Modes of Behavior

| Mode | Description | Error Type | Design Response |
|---|---|---|---|
| **Skill-based** | Automatic, practiced routines | Slips | Reduce interruptions; consistent interaction patterns |
| **Rule-based** | Conscious application of known rules | Rule-based mistakes | Make rules visible; provide correct rules in context |
| **Knowledge-based** | Novel problem-solving from first principles | Knowledge-based mistakes | Support understanding; provide mental models; reduce cognitive load |

---

### Error Design Checklist (Designing for Error)

- [ ] Understand the causes of error (slips vs. mistakes; which subtype?)
- [ ] Use checklists for complex, multi-step operations
- [ ] Make actions reversible wherever possible (undo)
- [ ] Make it harder to do the wrong thing than the right thing
- [ ] Discover errors as soon as possible; make them detectable
- [ ] Permit correction; make recovery paths obvious
- [ ] Don't treat all actions as equally final; require confirmation for irreversible actions
- [ ] Design so the system tolerates errors without catastrophe (graceful degradation)

---

### Root Cause Analysis — Five Whys Process

**Origin:** Sakichi Toyoda / Toyota Production System

**Process:**
1. Observe the error/failure.
2. Ask "Why did this happen?" → Identify immediate cause.
3. Ask "Why did THAT happen?" → Identify contributing cause.
4. Repeat until root cause (systemic/design cause) is reached — typically 5 iterations.
5. Fix the root cause, not the surface symptom.

**Anti-pattern:** Stopping at step 2 and blaming the human operator.

**Design principle:** If asking "Why did the human do that?" leads to a reasonable answer ("the interface made it easy to do the wrong thing"), the fix is in the design, not the person.

---

### Swiss Cheese Model (James Reason)

```
HAZARD ----[Slice 1]---[Slice 2]---[Slice 3]---[Slice 4]----> ACCIDENT
           (holes =    (holes =    (holes =    (holes =
            failures)   failures)   failures)   failures)
```

**Principle:** Each safety layer has gaps (holes). Accidents occur when holes in all layers align simultaneously.

**Design implication:** No single safeguard is sufficient. Layer multiple independent safeguards. Design so that no single human error can cause catastrophic failure.

---

### Resilience Engineering Principles

| Principle | Description |
|---|---|
| **Anticipate** | Anticipate potential failures and design to prevent them |
| **Monitor** | Monitor for signs of developing problems |
| **Respond** | Respond effectively when problems arise |
| **Learn** | Learn from experience; use incidents to improve |

**Posture:** Proactive, not reactive. Focus on what goes right as a model for what to sustain, not just what goes wrong.

---

### Poka-Yoke (Error Proofing) — Shigeo Shingo

**Definition:** Mistake-proofing technique that makes errors impossible or immediately detectable.

| Poka-Yoke Type | Mechanism | Example |
|---|---|---|
| **Prevention** | Makes the incorrect action physically impossible | Asymmetric connector that can only insert correctly |
| **Detection** | Detects the error as soon as it occurs | Sensor stops machine when part is missing |
| **Warning** | Signals when an error is about to occur or has occurred | Alert sounds before continuing with incorrect setting |

---

### Jidoka (Toyota's Error-Detection Philosophy)

**Principle:** Detect errors at the point they occur; stop the process; do not pass errors downstream.

**Four steps:**
1. Detect the abnormality.
2. Stop the process.
3. Fix the immediate problem.
4. Investigate and fix the root cause.

**Design application:** Build in error detection at each stage, not just at the end. Never allow downstream processes to receive and amplify upstream errors.

---

### Error Message Design Requirements

| Requirement | Description |
|---|---|
| **Non-blaming** | Message should not accuse the user |
| **Specific** | State exactly what the problem is |
| **Actionable** | Tell the user what to do next |
| **Recoverable** | Provide a path back to a safe state |
| **Proportionate** | Urgency of message matches severity of error |

**Not This / This:**

| Not This | This |
|---|---|
| "Error 404" | "The page wasn't found. It may have moved or been deleted. [Search] [Go Home]" |
| "Invalid input" | "Phone number must be 10 digits with no spaces. Example: 5551234567" |
| "Are you sure?" | "Delete 'Project Budget.xlsx'? This cannot be undone. [Delete] [Cancel]" |

---

### Automation and Mode Errors — Design Rules

- Every mode must be clearly indicated in the interface at all times.
- Transitions between modes must require deliberate, explicit user action.
- Automatic mode changes must be announced loudly and clearly.
- Operators must be able to understand, predict, and override automatic behavior.
- When automation fails, the system must clearly indicate the failure and return control gracefully.

---

## Chapter 6: Design Thinking

### The Double-Diamond Design Model (British Design Council, 2005)

```
DISCOVER          DEFINE           DEVELOP          DELIVER
(Diverge)        (Converge)        (Diverge)        (Converge)
    |                |                 |                 |
 Research         Problem           Ideation         Prototype
 Observe          Framing           Concepts         Test
 Empathize        Define            Explore          Iterate
 Wide inquiry     Right problem     Wide solutions   Right solution
```

**Key insight:** Two separate diverge/converge cycles. The first identifies the right problem. The second finds the right solution. Skipping the first is the most common design failure.

---

### Human-Centered Design (HCD) Process

```
OBSERVATION --> IDEA GENERATION --> PROTOTYPING --> TESTING
     ^                                                  |
     |__________________ (iterate) ___________________|
```

**Four activities:**

| Activity | What Happens | Methods |
|---|---|---|
| **Observation** | Research actual users; understand real behavior, needs, context | Ethnographic fieldwork, contextual inquiry, shadowing, interviews |
| **Idea Generation (Ideation)** | Generate solutions; diverge widely before converging | Brainstorming, co-design, analogical reasoning |
| **Prototyping** | Build rough, cheap, testable versions of ideas | Paper prototypes, Wizard of Oz, mockups, working models |
| **Testing** | Test prototypes with real users; capture failures and surprises | Usability testing, A/B testing, field testing |

---

### Prototyping Methods

| Method | Cost | Fidelity | Best For |
|---|---|---|---|
| **Paper prototype** | Very low | Very low | Early concept testing; interaction flows |
| **Wizard of Oz** | Low | Medium | Testing systems that don't exist yet; simulating AI/back-end behavior |
| **Digital wireframe** | Low–medium | Medium | UI layout, navigation, information architecture |
| **Functional prototype** | High | High | Testing actual behavior and performance |
| **Pilot production** | Very high | Very high | Final pre-launch validation |

**Wizard of Oz:** A human operator simulates system responses from behind the scenes. Users believe they are interacting with a real system.

---

### Usability Testing — Minimum Viable Process

**Jakob Nielsen's finding:** Five users will reveal ~85% of usability problems.

**Minimum process:**
1. Define task scenarios (realistic tasks users would actually perform).
2. Recruit 5 representative users.
3. Ask users to think aloud while performing tasks.
4. Observe; do not intervene or assist.
5. Note every point of hesitation, error, or confusion.
6. Identify the top issues by frequency and severity.
7. Fix the most critical issues.
8. Repeat cycle.

---

### Applied Ethnography in Design Research

**Goal:** Understand what people actually do (not what they say they do).

**Methods:**

| Method | Description |
|---|---|
| **Observation in context** | Watch users in their actual environment performing actual tasks |
| **Contextual inquiry** | Observe + interview simultaneously; ask "why" as tasks are performed |
| **Cultural probes** | Give participants materials (cameras, diaries) to document their own lives |
| **Shadowing** | Follow a person through their day |

**Anti-pattern:** Asking people what they want in a focus group. People are poor predictors of their own behavior and needs.

---

### Activity-Centered Design vs. Human-Centered Design

| Dimension | Human-Centered Design | Activity-Centered Design |
|---|---|---|
| **Focus** | Individual user's needs and preferences | The activity and task structure |
| **Risk** | May produce over-customized, inconsistent products | May ignore important human factors |
| **Best for** | Consumer products; novel interactions | Tools; professional workflows; complex systems |
| **Norman's view** | Important foundation | Complementary; activities constrain what people need |

---

### Three Levels of User Goals (Hassenzahl / Carver & Scheier)

| Goal Level | Description | Design Addresses |
|---|---|---|
| **Be-goals** | Who the user wants to be; identity and values | Brand, tone, emotional design, values alignment |
| **Do-goals** | What the user wants to accomplish in this session | Core task flow, features, interaction design |
| **Motor-goals** | Specific physical actions required | Control layout, affordances, micro-interactions |

**Design principle:** Understand all three levels. Most products address only motor-goals (how to click a button) while ignoring do-goals (what the user is trying to accomplish) and be-goals (who they want to be while doing it).

---

### Design for Special Needs — Universal Design Principles

**The stigma problem:** Designs explicitly labeled for disabled users create stigma. Better solution: design for the full range of human capability.

**Universal design approach:**
- Design for the extremes of the human population — solutions that work for extreme cases typically work better for everyone.
- Physical anthropometry: Design for the full range of human body sizes, not the average.
- Cognitive diversity: Design so that reduced cognitive load benefits all users, not just those with cognitive impairments.

---

### Product Design Life Cycle — Full Checklist

- [ ] Does the design satisfy the user's actual needs (observed, not assumed)?
- [ ] Is the design manufacturable within cost and schedule constraints?
- [ ] Does the design support the required service and maintenance activities?
- [ ] What is the environmental cost of materials, manufacturing, and disposal?
- [ ] Does the design support users who need assistance or training?
- [ ] Does the marketing message match what the product actually does?
- [ ] Has the design been tested with real users in real contexts?

---

## Chapter 7: Design in the World of Business

### Featuritis (Creeping Featurism) — Recognition and Defense

**Definition:** The tendency to add features in response to competitive pressure or user requests, resulting in products that are overcomplicated and hard to use.

**Causes:**
- Competitive benchmarking (match every competitor feature)
- Vocal minority of power users requesting features
- Marketing pressure to have the longest feature list
- No process for removing features once added

**Defense checklist:**
- [ ] For every proposed new feature, ask: What problem does this solve? For how many users?
- [ ] What is the cost to existing users in added complexity?
- [ ] Can the feature be implemented in a way that hides it from users who don't need it?
- [ ] Is there a feature that could be removed to offset the complexity cost?
- [ ] Has any user research validated demand for this feature?

---

### Norman's Law of Product Development

> "The day a product development process starts, it is already behind schedule and above budget."

**Implication:** Schedule and budget pressure is structural, not exceptional. Design for the reality of constraints, not the ideal.

---

### Incremental vs. Radical Innovation

| Dimension | Incremental Innovation | Radical Innovation |
|---|---|---|
| **Method** | Hill climbing — improve existing design along known dimensions | Change the frame — redefine the problem or solution space |
| **Risk** | Low — builds on known success | High — may fail entirely or take years to gain adoption |
| **Result** | Better version of current product | Fundamentally new product or category |
| **Limitation** | Cannot escape local maxima | Cannot be optimized without understanding the new space |
| **When to use** | Existing product with known user needs | Changing technology, new market, or current solutions are fundamentally inadequate |

**Hill climbing trap:** Incremental optimization always reaches a local maximum. Radical innovation is required to escape it — but must succeed without the benefit of iterative refinement on the new approach.

---

### Incremental Innovation Decision Tree

```
Is the current design approach fundamentally sound?
        |
       YES                         NO
        |                           |
Continue hill-climbing         Is there a better frame/
(incremental improvement)      alternative approach?
                                    |
                          YES               NO
                           |                |
                      Pursue             Wait for
                      radical            technology
                      innovation         or insight
```

---

### Technology Change and Human Constants

**What changes with technology:**
- Interaction modalities (touch, voice, gesture)
- Speed, capacity, and cost of systems
- Form factors and physical interfaces
- Connected vs. standalone operation

**What does NOT change:**
- Human cognitive limits (working memory, attention)
- Human emotional needs (feedback, control, understanding)
- The principles of affordances, signifiers, mapping, and feedback
- The seven stages of action
- The need for good conceptual models

**Design implication:** The fundamental principles of this book apply regardless of technology platform. Apply them to voice interfaces, AR, autonomous systems, and any future interface type.

---

### Legacy Problem and Standardization

**Legacy problem:** An existing installed base of users, products, or infrastructure prevents adoption of a superior alternative.

| Factor | Description |
|---|---|
| **Installed base** | Existing products, learned habits, infrastructure investments |
| **Switching cost** | Retraining, compatibility, replacement cost |
| **Network effects** | Value of system depends on number of users (all must switch together) |

**QWERTY lesson:** A standard that is "good enough" and universally adopted beats a superior alternative that requires coordinated mass switching.

**Design principle:** When proposing a new interaction convention, estimate transition cost honestly. Superior design does not guarantee adoption.

---

### The Complete Design Evaluation Matrix

| Dimension | Questions to Ask |
|---|---|
| **Discoverability** | Can users find the functions they need without instruction? |
| **Feedback** | Does the system promptly communicate what happened? |
| **Conceptual model** | Does the user's mental model match how the system actually works? |
| **Error recovery** | When errors occur, can users easily detect, diagnose, and recover? |
| **Mapping** | Do controls map naturally to their effects? |
| **Constraints** | Does the design prevent likely errors? |
| **Consistency** | Do similar actions produce similar results throughout the product? |
| **Affordances/Signifiers** | Does the design communicate how it should be used? |
| **Cognitive load** | Does the design minimize demands on working memory? |
| **Emotional quality** | Does the product generate appropriate emotional responses at all three levels? |

---

## Cross-Chapter Reference: Key Terminology

| Term | Definition | Chapter |
|---|---|---|
| **Affordance** | Possible interaction determined by relationship between object properties and actor capabilities | 1 |
| **Anti-affordance** | Property preventing interaction | 1 |
| **Signifier** | Perceivable signal communicating where/how to act | 1 |
| **Conceptual model** | Simplified explanation of how a system works | 1 |
| **System image** | All perceivable information about a product | 1 |
| **Gulf of Execution** | Gap between goal and available actions | 2 |
| **Gulf of Evaluation** | Gap between system state and user interpretation | 2 |
| **Feedforward** | Information answering "what can I do?" before action | 2 |
| **Feedback** | Information answering "what happened?" after action | 2 |
| **Visceral processing** | Automatic, subconscious, fast response | 2 |
| **Behavioral processing** | Learned skill execution, low consciousness | 2 |
| **Reflective processing** | Deliberate, conscious thought | 2 |
| **Learned helplessness** | User stops trying due to repeated failure they attribute to themselves | 2 |
| **Declarative knowledge** | Knowledge of facts | 3 |
| **Procedural knowledge** | Knowledge of how to do things | 3 |
| **Transactive memory** | Distributed memory across people and systems | 3 |
| **Prospective memory** | Memory for future actions | 3 |
| **Natural mapping** | Spatial relationship between controls and effects | 3 |
| **Physical constraint** | Physical property limits possible actions | 4 |
| **Cultural constraint** | Shared convention limits expected actions | 4 |
| **Semantic constraint** | Meaning of situation limits appropriate actions | 4 |
| **Logical constraint** | Logic of situation eliminates options | 4 |
| **Interlock** | Forces actions to occur in sequence | 4 |
| **Lock-in** | Keeps active operation active; prevents premature stopping | 4 |
| **Lockout** | Prevents entry into dangerous state | 4 |
| **Slip** | Error of execution; right goal, wrong action | 5 |
| **Mistake** | Error of intention; wrong goal or plan | 5 |
| **Capture error** | Habitual action takes over from intended action | 5 |
| **Description-similarity error** | Action applied to wrong but similar object | 5 |
| **Mode error** | Correct action performed in wrong mode | 5 |
| **Memory-lapse** | Step forgotten during execution or planning | 5 |
| **Root cause analysis** | Systematic method to find underlying cause of failure | 5 |
| **Five Whys** | Ask "why" five times to reach root cause | 5 |
| **Swiss Cheese Model** | Multiple safety layers each with gaps; accident when all gaps align | 5 |
| **Poka-yoke** | Error-proofing technique (Shigeo Shingo) | 5 |
| **Jidoka** | Detect error, stop process, fix root cause (Toyota) | 5 |
| **Resilience engineering** | Design systems to anticipate, monitor, respond, learn | 5 |
| **Double-Diamond** | Discover–Define–Develop–Deliver design process (British Design Council) | 6 |
| **HCD** | Human-Centered Design — observation, ideation, prototyping, testing (iterative) | 6 |
| **Wizard of Oz** | Prototyping method where human simulates system responses | 6 |
| **Applied ethnography** | Observing users in their actual environment | 6 |
| **Be-goals** | User's identity goals | 6 |
| **Do-goals** | User's task goals | 6 |
| **Motor-goals** | User's physical action goals | 6 |
| **Activity-centered design** | Design focused on activities rather than individuals | 6 |
| **Featuritis** | Creeping featurism — adding complexity without removing it | 7 |
| **Norman's Law** | Product development starts behind schedule and above budget | 7 |
| **Incremental innovation** | Hill-climbing improvement on existing approach | 7 |
| **Radical innovation** | Reframing the problem or solution space | 7 |
| **Legacy problem** | Installed base blocking adoption of superior alternative | 7 |
| **Skeuomorphic design** | Visual metaphors from physical objects applied to digital interfaces | 7 |
