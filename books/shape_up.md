# Shape Up — Templates, Processes, and Frameworks

*Extracted from "Shape Up" by Ryan Singer (Basecamp, 2019)*

---

## The Overall System

Shape Up is a product development method built around three interlocking tracks that run in repeating cycles:

| Track | Who Does It | When |
|-------|-------------|------|
| **Shaping** | Senior shapers (small group, closed-door) | Continuously, in parallel with building |
| **Betting** | Betting table (C-level + product leadership) | During cool-down, before each new cycle |
| **Building** | Small integrated teams (designer + programmers) | During the six-week cycle |

**The rhythm:**
- 6 weeks of building (teams work on bet projects)
- 2 weeks of cool-down (bug fixes, exploration, betting table meeting)
- Repeat

**The core insight:** Fix time, vary scope. Don't estimate how long a project takes — decide how much time it's worth, then design to fit.

---

## Part 1: Shaping

### Step 1 — Set Boundaries

**Purpose:** Before exploring solutions, establish the constraints that will define the problem space.

**The appetite decision (set this first):**

| Appetite Size | Team Size | Duration | Use For |
|---------------|-----------|----------|---------|
| **Small Batch** | 1 designer + 1–2 programmers | 1–2 weeks | Minor improvements, small features |
| **Big Batch** | 1 designer + 1–2 programmers | Full 6 weeks | Major features, significant redesigns |

If an idea cannot fit in 6 weeks even after heavy scope reduction, break off a meaningful sub-part that can.

**Appetite vs. Estimate:**

| Estimate | Appetite |
|----------|----------|
| Starts with a design, ends with a number | Starts with a number, ends with a design |
| Asks: "How long will this take?" | Asks: "How much is this worth to us?" |
| Variable time, fixed scope | Fixed time, variable scope |

**How to respond to raw ideas:**

The correct default response to any incoming idea is: *"Interesting. Maybe some day."*

- Do not add it to a backlog
- Do not commit until the problem is understood
- Do not show so much enthusiasm that you set expectations
- Keep a poker face — new information may change your view entirely

**Narrow down the problem — key questions:**

1. What is the specific moment when the current workflow breaks down?
2. What is the customer actually trying to accomplish (not what they asked for)?
3. What's really going wrong? (Flip from "What could we build?" to "What's the specific pain?")
4. Is this a grab-bag or a focused problem?

**Signs you have a grab-bag (reject and reframe these):**

- The request is a "redesign" with no specific driver ("redesign the Files section")
- It has a "2.0" label without a defined scope
- You cannot define what "done" looks like
- The request covers many unrelated problems at once

**Reframe grab-bags:** Replace "redesign the X section" with "we need to rethink X because [specific thing] causes [specific problem]."

**Outputs of Set Boundaries:**
- A defined appetite (Small Batch or Big Batch)
- A narrow problem definition (specific use case or pain point, not a general category)
- A baseline: what customers do today without this thing

---

### Step 2 — Find the Elements

**Purpose:** Move from a problem statement to a concrete-enough solution idea without over-specifying design.

**The right level of abstraction test — ask yourself:**
- Where in the current system does the new thing fit?
- How does a user get to it?
- What are the key components or interactions?
- Where does it take the user next?

**Two sketching techniques:**

#### Breadboarding

Use for: flows and interactions where topology (what connects to what) matters more than visual layout.

Three elements:
1. **Places** — Screens, dialogs, or menus (write the name and underline it)
2. **Affordances** — Buttons, fields, text that the user acts on (list below the place name)
3. **Connection lines** — Arrows showing where affordances take the user

Rules:
- Use words, not pictures
- Work by hand or on a whiteboard
- Move fast — the point is to cover many possibilities and reveal questions, not produce a spec
- It's acceptable if the output is unreadable to anyone who wasn't in the room

Example format:
```
Invoice
  - Turn on Autopay →

Setup Autopay
  - Credit card details
  - Financial institution logo
  - [Pay now + enable] or [Just enable] →

Confirmation
  - Autopay enabled message
```

#### Fat Marker Sketches

Use for: visual ideas where the 2D arrangement of elements is the core problem.

Rules:
- Draw with a thick Sharpie or large brush on iPad — detail is physically impossible
- Capture the overall arrangement, not visual refinement
- No pixel-perfect alignment, no typography, no color decisions
- Only capture the elements and their rough positions

**What you are producing (elements are the output):**

At the end of this step, write a short list of the key elements — the concrete components the solution requires. Example:

- "A 2-up monthly calendar grid"
- "Dots for events, no spanned pills"
- "Agenda-style list of events below that scrolls into view on tap"

This list is the output. It should be narrow, specific, and much smaller than the full feature category it comes from.

**Principles:**
- Do not produce wireframes or mockups — these constrain downstream designers
- Do not involve the full team — work alone or with one trusted partner
- You are not delivering a spec; you are defining the boundaries and rules of a game

---

### Step 3 — Address Risks and Rabbit Holes

**Purpose:** Find and eliminate the unknowns that could cause the project to run over before you hand it to a team.

**The goal:** Convert the project from a fat-tailed risk distribution (could take 2–10x the appetite) to a thin-tailed one (might take one extra week at most).

**How to look for rabbit holes:**

1. Walk through the use case in slow motion — how does a user actually get from start to finish?
2. For each element, ask:
   - Does this require new technical work we've never done before?
   - Are we assuming parts fit together in a way we haven't verified?
   - Are we assuming a design solution exists that we haven't actually designed?
   - Is there a hard decision we should settle now to prevent the team from getting stuck?

**Three actions when you find a problem:**

| Problem Type | Action |
|--------------|--------|
| A design hole (no solution exists for a sub-problem) | Patch it: make a specific decision now, even if it's a compromise |
| A feature or case that adds risk without enough value | Declare it out of bounds explicitly |
| An element you got excited about that isn't core | Cut it back; maybe mention as a nice-to-have |

**Patching a hole:** When you find a hole, make a deliberate, simplified decision and record it. The patch may not be the best possible design — that's acceptable. The goal is to remove uncertainty, not to achieve optimum design. Compromised concept + low risk beats elegant concept + high risk.

**Declaring out of bounds:** Explicitly list cases or use cases that the project will NOT support. This gives the team permission to refuse scope creep during building.

**Consulting technical experts:**
- Keep the concept informal ("Here's something I'm thinking about…")
- Do not ask "Is this possible?" — ask "Is this possible in 6 weeks?"
- Walk them through the concept from scratch on a whiteboard (keep the clay wet)
- Specifically ask them to identify time bombs that could blow up the project

**Output of this step:**
- A list of patches (decisions made to close holes)
- A list of explicit out-of-bounds items
- Optional: trimmed-back nice-to-haves, removed from core

---

### Step 4 — Write the Pitch

**Purpose:** Package the shaped work into a document that lets the betting table make an informed decision.

**The five ingredients of a pitch:**

| Ingredient | What It Contains | Why It Matters |
|------------|-----------------|----------------|
| **1. Problem** | Specific use case or story showing why the status quo fails | Creates a test of fitness — does the solution actually fix this? |
| **2. Appetite** | How much time we want to spend (Small Batch or Big Batch) | Prevents debate about "better" solutions that cost more time |
| **3. Solution** | The key elements, presented so readers can visualize them | Shows the work is shaped, not just identified |
| **4. Rabbit Holes** | Specific decisions pre-made to avoid getting stuck | Prevents the team from wasting time on known dead ends |
| **5. No-Gos** | Functionality explicitly excluded from this version | Gives the team permission to refuse scope additions |

**Writing the problem section:**

The best problem definition is a single specific story that shows why the status quo doesn't work. This gives you a baseline to test solutions against. The problem section answers: "What is the customer doing now, and why does that fail them?"

**Writing the solution section:**

Do not include wireframes or high-fidelity mockups. Instead:
- Use annotated fat marker sketches (redraw on iPad with labels in a different color)
- Use embedded breadboard-style diagrams with a fat marker sketch added where the concept is hard to visualize
- Add a note in the pitch that designers have latitude to find a different visual design

For "linchpin" parts of the design — the one piece everyone has to see concretely to understand the concept — go one level deeper into fat marker detail. Add a disclaimer that the exact layout is not required.

**Pitch review process:**

1. Post the pitch asynchronously for stakeholders to read on their own time (before the betting table meeting)
2. Stakeholders comment to poke holes or add missing information — not to approve or reject (that happens at the betting table)
3. If the pitch is ready to bet on, it goes to the next betting table; if not, it can be held for a future cycle or dropped

---

## Part 2: Betting

### The Betting Table Meeting

**Who attends:** The highest decision-makers in the company (CEO, CTO, senior product leadership). No secondary approval step exists — whoever is in the room makes the final call.

**When it happens:** During the 2-week cool-down period between cycles.

**Inputs:** Only recently shaped pitches (from the last 6 weeks) or pitches that someone specifically chose to revive. There is no backlog or grooming list.

**Output:** A cycle plan — which projects to bet on, which team will do each project.

**Duration:** Short (1–2 hours). Everyone reads the pitches in advance. The meeting is for decisions, not for reading.

---

### The "No Backlog" Rule

Shape Up does not use a central backlog. Instead:

- Individuals and departments maintain their own lists for their own purposes (support tracks issues, product tracks ideas, programmers track bugs)
- None of these lists are direct inputs to the betting process
- Only shaped pitches compete at the betting table
- Anything not bet on is simply let go — it can be re-raised later if it's still important

**Why this works:** Important ideas come back. If an idea is truly important, someone will raise it again. If it never comes back, it probably wasn't that important.

---

### Five Questions for the Betting Table

Use these to evaluate each pitch:

| Question | What to Look For |
|----------|-----------------|
| **Does the problem matter?** | Is this problem more important than other problems right now? Does it affect the right customers? |
| **Is the appetite right?** | Is the time commitment proportional to the value? If not, is the objection really about time, or about something else? |
| **Is the solution attractive?** | Does the solution fit well in the product? Does it give up valuable real estate or introduce unwanted complexity? |
| **Is this the right time?** | Does this fit what the team needs to do next? Have they been doing similar work too long? Is there a better strategic moment? |
| **Are the right people available?** | Does this project need specific expertise? Who is available and what are they coming off of? |

**If the appetite seems wrong:**
1. Check whether the problem was explained clearly enough — add context
2. Ask "How would you feel if we could do it in [shorter time]?" — reveals whether the real objection is time or something else
3. Let the pitch go if interest is too low
4. Return to the shaping track to find a smaller version or do more research

---

### The Meaning of a Bet (Three Rules)

1. **Bets have a payout.** The shaped pitch defines a specific, meaningful outcome — not just incremental progress.
2. **Bets are commitments.** The team gets the full time with no interruptions. Managers cannot pull team members for other work mid-cycle.
3. **Bets have a capped downside.** If the project doesn't ship within the cycle, by default it does not get an extension. This is the circuit breaker.

**The circuit breaker:** Projects that don't finish do not automatically get more time. The default outcome is: the project is canceled as pitched, and the shaping team re-examines the problem. This prevents runaway projects and motivates teams to make scope trade-offs.

**Exceptions for extension (all three must be true):**
- All outstanding work has survived every attempt to scope-hammer it (genuine must-haves only)
- All outstanding work is downhill (no unsolved problems, no open questions)
- The case is truly rare — this should not become a habit

---

### Bug Handling Strategy

Bugs do not automatically override the cycle or the circuit breaker. Three channels for bugs:

| Bug Type | Channel |
|----------|---------|
| True crisis (data loss, app down, widespread breakage) | Drop everything immediately |
| Non-critical but real | Fix during cool-down |
| Significant enough to warrant dedicated time | Shape a pitch and bring to the betting table |
| Accumulated technical debt | Schedule a "bug smash" cycle once per year (e.g., around holidays) |

---

### New Product Phases

When building a new product (not adding to an existing one), the process has three phases:

| Phase | Shaping Style | Team | Shipping Expectation |
|-------|--------------|------|---------------------|
| **R&D Mode** | Fuzzy — bet time on spiking, expect to learn by building | Senior-only (founders/CTO) | None — aim to learn, not ship |
| **Production Mode** | Deliberate — shaped work with clear expected output | Expanded team can now contribute | Ship to codebase (not customers yet) |
| **Cleanup Mode** | None — free-for-all, leadership directs attention | Everyone jumps in | Ship continuously in small bites |

**Cleanup mode rules:**
- No formal shaping
- No team boundaries
- Leadership makes final cut decisions on what ships in V1
- Should not last longer than two cycles
- Watch for cold-feet scope additions masquerading as must-haves

---

### Post-Betting Kick-Off

After the betting table meeting:

1. Post a kick-off message to the whole team announcing which projects are bet on and who is working on each (keep it public and clear)
2. Create a project space for each cycle project
3. Post the pitch or a distilled version of it as the first item in that project space
4. Hold a kick-off call with the team to walk through the shaped work and let them ask questions
5. Then leave the team alone to get started

---

## Part 3: Building

### Responsibility Model

**Assign projects, not tasks.** The team receives the shaped work (the pitch) as their brief. They define their own tasks, make their own scope decisions, and adjust implementation details. Nobody acts as a taskmaster splitting work into tickets.

The shaped work defines boundaries and guard rails. Within those boundaries, the team has full autonomy.

**Done means deployed.** At the end of the cycle, the work ships to customers. Testing and QA happen inside the cycle. The circuit breaker applies — if the team can't finish, by default it doesn't ship.

---

### Getting Oriented (First Few Days)

The first few days of a cycle look like little visible progress. This is normal and expected.

- Team members are reading existing code, understanding the system, going down short dead ends
- There may be radio silence for 1–3 days
- Managers should not interrupt or ask for status during this phase — the exploration needs to happen
- If silence extends past 3 days, a brief check-in is appropriate

The team is doing real work: finding the best starting point.

---

### Getting One Piece Done (First Week Target)

**Goal:** Produce something tangible and demoable within the first week by integrating front-end and back-end work on a single slice.

**Do not:** Build many horizontal layers (design all screens, then build all back-end, then wire together at the end). This produces lots of completed tasks with no working feature to show.

**Do:** Pick one vertical slice and integrate it end-to-end — real UI, real code, real data flow.

**How to pick the first slice — three criteria:**

| Criterion | Explanation |
|-----------|-------------|
| **Core** | The slice must be central to the concept — without it, nothing else makes sense |
| **Small** | Completable in a few days, so there's something real to evaluate quickly |
| **Novel** | If two options are equal on core and small, prefer the one that's never been done before — it eliminates the most uncertainty |

**Affordances before pixel-perfect screens:**
- Programmers do not need finished visual designs to start — they need endpoints: input elements, buttons, places where stored data appears
- The first working interface can be unstyled HTML with minimal visual hierarchy
- Questions about font, color, spacing, and layout are resolved after affordances are wired up
- First make it work, then make it beautiful

**Program just enough for the next step:**
- Backend work can be strategically incomplete — a controller without a model, mock data before real data, stubs for screens not yet built
- The goal is to enable the next design or implementation step, not to build complete infrastructure

---

### Scope Mapping

**Purpose:** Organize the project into independently completable slices (scopes) so progress is visible at a meaningful level.

**Do not organize by person or role** (a "Designer tasks" list and a "Programmer tasks" list). Organize by the structure of the problem — parts that can be built and finished independently.

**When to start mapping scopes:** Not at day one — wait until the team has done some real work and found the natural dividing lines. Expect scope maps to emerge in week 1–2, not before.

**A scope is:**
- An integrated slice of the project (front-end + back-end) that can be built and finished independently
- Named with a descriptive label specific to the project (not generic like "bugs" or "front-end")
- Small enough to finish in a few days
- Large enough to represent a meaningful piece of the project

**Three signs the scopes are right:**

1. You can see the whole project from a high level and nothing important is hidden in the details
2. Conversations about the project use scope names naturally ("After we finish Locate, we can work on Send")
3. When new tasks come up, it's obvious which scope they belong to

**Three signs the scopes need to be redrawn:**

1. It's hard to say how "done" a scope is (tasks inside are unrelated)
2. The scope name is generic ("front-end," "bugs") — rename with project-specific labels
3. The scope is too big to finish soon — break it into smaller pieces

**Special scope types:**

| Type | Description | How to Handle |
|------|-------------|---------------|
| **Layer cake** | Even UI and back-end distribution, estimable by surface area | Integrate design and programmer tasks in the same scope |
| **Iceberg** | Back-end or front-end is much larger than the other | Factor the heavy side into separate scopes; always question whether the complexity is necessary |
| **Chowder** | Loose tasks that don't fit a scope | Maintain a "Chowder" list; if it grows past 3–5 items, there's a hidden scope to draw |

**Marking nice-to-haves:** Prefix tasks with a tilde (~) to mark them as nice-to-haves. These are the first things cut when time runs short, and often they never get built. The act of marking them is the scope hammering.

---

### The Hill Chart (Showing Progress)

**Purpose:** Show where each scope stands on the spectrum from unknown to known to done, without requiring status meetings or numeric estimates.

**The hill metaphor:**

```
            ★ Top of the hill
           /                  \
          /                    \
 Uphill  /                      \ Downhill
 (figuring it out)               (executing)
        |                          |
  Unknown/unsolved            Known/solvable
```

| Phase | What It Means | What It Feels Like |
|-------|--------------|-------------------|
| **Uphill (left side)** | Still figuring out the approach; unknowns remain | Uncertainty, problem-solving, might backtrack |
| **Top of the hill** | All unknowns resolved; can see all remaining work | Confidence, able to estimate time left |
| **Downhill (right side)** | Executing against a known plan | Certainty, steady progress, completing tasks |

**How to use the hill chart:**

1. Each scope gets a dot on the hill
2. Team members drag dots to show where each scope stands
3. Managers check the chart instead of asking for status
4. A dot that doesn't move is a signal — check in on that scope specifically

**Calibrating uphill position:**
- First third uphill = "I've thought about this"
- Second third uphill = "I've validated my approach" (through actual building, not just thinking)
- Final third uphill = "I've built enough that I don't believe there are other unknowns"

Do not declare a scope "over the hill" based on a plan in your head. The hill represents actual validation through building.

**When a scope gets stuck:**
- The scope may need to be broken apart — what looks like one thing may be three things with different progress levels
- Break it into smaller scopes so each part can move independently on the hill

**Sequencing work with the hill chart:**

Push the scariest, most unknown scopes uphill first. Leave routine work for later.

The principle: if you ran out of time at the end of the cycle, which scope would you regret not having validated? Do that one first.

The inverted pyramid model — most important/most uncertain at the top, most routine at the bottom:

```
[Riskiest, most novel scopes] ← do these first
[Important but more familiar scopes]
[Routine, well-understood scopes] ← do these last
```

---

### Scope Hammering (Deciding When to Stop)

**Purpose:** Actively cut scope to ship on time without compromising the core value of the project.

**The baseline comparison:** When deciding whether something is good enough, compare down to the baseline (what customers do today without this feature), not up to some ideal version. The question is: "Is this better than what they have now?" — not "Is this perfect?"

**The scope hammer questions (ask for every new task or edge case that comes up):**

| Question | Intent |
|----------|--------|
| Is this a must-have for the new feature? | Separate core from peripheral |
| Could we ship without this? | Test whether it's actually required |
| What happens if we don't do this? | Identify real vs. imagined consequences |
| Is this a new problem or a pre-existing one customers already live with? | Distinguish new bugs from existing state |
| How likely is this case to occur? | Weight by frequency |
| Which customers encounter this? Is it core usage or an edge case? | Weight by audience alignment |
| What's the actual impact if this occurs? | Prevent over-engineering low-impact cases |
| How aligned is this use case with our intended audience? | Filter for fit |

**Must-haves vs. nice-to-haves:**

- **Must-haves:** Tasks that must be completed for a scope to be considered done. Required to ship.
- **Nice-to-haves (~):** Tasks worth doing if time allows. Cut first if time is short. Marked with a tilde (~) prefix.

Scope hammering is not about lowering quality standards. It is about directing quality to the things that matter.

**QA role:**

QA is a level-up, not a gate. QA focuses on edge cases outside the core functionality — the core is the team's responsibility. QA generates nice-to-have tasks by default; the team triages and elevates any that are true must-haves.

**When to extend past the deadline (rare):**

Only extend when all three conditions are met:
1. All remaining tasks have withstood scope hammering — genuine must-haves only
2. All remaining work is downhill (no unsolved problems)
3. The team can realistically finish in the cool-down period that follows

Do not extend if any uphill work remains — uphill work at the end of a cycle signals a shaping problem, not an execution problem. Send it back to shaping.

---

### Moving On After Shipping

**After a feature ships:**

1. Let the immediate feedback storm pass (a few days) before reacting
2. Do not make commitments in response to incoming requests — they become debt
3. Treat all post-ship feedback as raw ideas (not promises, not backlogs)
4. Any feedback worth acting on goes through the shaping process before it becomes a bet

**The default response to post-ship requests:** "Interesting. Maybe some day." Same as responding to any raw idea.

If a shipped feature needs more work, that work competes at the betting table like any other potential project.

---

## Key Frameworks Summary

### The Shape Up Cycle (Full Rhythm)

```
COOL-DOWN (2 weeks)
├── Teams: fix bugs, explore freely
├── Shapers: continue shaping track
└── Betting table: choose next cycle's projects

SIX-WEEK CYCLE
├── Shaping track (parallel, private)
│   ├── Set boundaries (appetite + problem definition)
│   ├── Find elements (breadboarding + fat marker sketches)
│   ├── Address risks (patch holes, declare out of bounds)
│   └── Write pitch (5 ingredients)
└── Building track
    ├── Week 1: Get oriented + get one piece done
    ├── Weeks 1–2: Map scopes as work reveals structure
    ├── Weeks 2–5: Work scope by scope, hill chart updates
    └── Week 6: Scope hammer, QA edges, ship

Repeat
```

---

### Shaping Checklist (Before Writing the Pitch)

Before calling a piece of shaping ready to pitch, verify:

- [ ] Appetite is set (Small Batch or Big Batch)
- [ ] Problem is defined as a specific use case or story, not a category
- [ ] The problem has a clear baseline (what customers do today without it)
- [ ] Key elements of the solution are identified and written down
- [ ] The solution fits the appetite — no rabbit holes that would blow the time box
- [ ] All visible holes have been patched with specific decisions
- [ ] Out-of-bounds cases are explicitly identified
- [ ] Non-essential elements have been cut back or marked as nice-to-haves
- [ ] Technical feasibility has been spot-checked with an expert (if needed)

---

### Pitch Template

**Title:** [Short descriptive name]

**Appetite:** Small Batch (1–2 weeks) OR Big Batch (6 weeks)

---

**Problem**

[Single specific story or use case showing why the current situation fails. Include: who the customer is, what they're trying to do, where the current workflow breaks down, what the cost of that failure is.]

---

**Solution**

[Key elements of the solution — what needs to be built. Use annotated fat marker sketches or breadboard diagrams. Keep at the right level of abstraction — do not specify visual design details. Note that designers have latitude on implementation.]

---

**Rabbit Holes**

[Specific decisions pre-made to prevent the team from getting stuck. Example: "For v1, completed items will remain sorted by date rather than grouped by their parent — this avoids the complexity of re-rendering the completed items section."]

---

**No-Gos**

[Functionality explicitly excluded from this version. Example: "We are not supporting WYSIWYG editing of the form in this cycle. Users can only set the header text and logo."]

---

### Betting Table Evaluation Sheet

For each pitch under consideration:

| Criterion | Evaluation |
|-----------|------------|
| **Problem** | Does this problem matter to the right customers? Is it more important than alternative bets? |
| **Appetite** | Is the time commitment proportional to the value? What else could we do with this time? |
| **Solution** | Is the approach sound? Does it introduce unwanted complexity or give up valuable real estate? |
| **Timing** | Is this the right moment — strategically, team-wise, and morale-wise? |
| **People** | Are the right people available? Does anyone have a vacation, sabbatical, or strong preference? |
| **Decision** | Bet on it / Let it go / Return to shaping |

---

### Scope Health Checklist (During Building)

Use this to evaluate whether scopes are well-defined as the team works:

| Check | Healthy Sign | Problem Sign |
|-------|-------------|-------------|
| Can you say how done a scope is? | Yes — tasks are related and progress is clear | No — tasks are unrelated, finishing one doesn't finish the scope |
| Is the scope name specific to the project? | Yes — e.g., "Visibility Toggle," "Locate Drafts" | No — e.g., "Front-end," "Bugs," "Misc" |
| Can the scope finish in a few days? | Yes | No — it's too big, break it apart |
| Does the scope appear on the hill chart and move? | Yes | Stuck — investigate, possibly break the scope |
| Is the Chowder list short (under 5 items)? | Yes | No — there's a hidden scope to draw |

---

### Hill Chart Update Guide

When updating the hill chart, place each scope using these position definitions:

| Position | Criteria |
|----------|---------|
| Bottom left (just started) | Work begun; no clear approach yet |
| Lower uphill | Have thought about the approach; haven't validated it |
| Mid uphill | Have validated the approach in code or design; some unknowns remain |
| Top of hill | All unknowns resolved; can see all remaining work clearly |
| Upper downhill | Executing; most work done |
| Bottom right (done) | Scope complete; integrated and working |

**Sequences to prioritize:**
- Move riskiest scopes to the top of the hill first
- Only begin downhill polish work on a scope after the riskiest scopes are over the hill
- A scope stuck at the same position across multiple updates is a signal to investigate or break it apart

---

### Implementation Options by Team Size

| Situation | What to Keep | What to Simplify |
|-----------|-------------|-----------------|
| **Very small (2–3 people)** | Appetite-setting, shaping discipline, circuit breaker principle | Drop formal cycles, cool-downs, pitches, betting table — shape then build fluidly |
| **Growing (5–15 people)** | Start formalizing cycles; add deliberate betting table | May not need separate shaping + building tracks yet |
| **Larger (15+ people)** | Full system: separate shaping track, formal pitches, betting table, six-week cycles, cool-down | Adjust team sizes and parallel team count as headcount grows |

---

### How to Start Shape Up (Three Options)

**Option A: One six-week experiment**
1. Shape one project that can comfortably fit in six weeks (be conservative)
2. Carve out one designer + two programmers for the entire six weeks — guarantee no interruptions
3. Skip formal betting table for this experiment; just plan for the team to do the shaped work
4. Kick off by presenting the shaped work as a pitch
5. Set the expectation that they define their own tasks
6. Encourage getting one piece done in the first week

**Option B: Start with shaping**
- If you can't control team schedules, just shape a project more clearly than before and put it through the existing scheduling process
- Better-shaped work will demonstrate the value of the approach

**Option C: Start with cycles**
- If the team currently uses two-week sprints, switch to six-week cycles first
- Removes planning overhead; gives teams room to build momentum
- Once they have breathing room, natural appetite for better shaping will follow

**The foundational rule:** Fix shipping first. Build the capability to ship reliably before improving research or discovery. A good strategy you can't execute is worthless.

---

## Glossary of Key Terms

| Term | Definition |
|------|------------|
| **Appetite** | How much time a project is worth to the team, set before shaping a solution |
| **Baseline** | What customers do today without the thing being built |
| **Bet** | A commitment to give a team uninterrupted time on a shaped project, with no extension by default |
| **Betting table** | The meeting during cool-down where leadership decides what to build in the next cycle |
| **Big Batch** | A project that occupies a team for a full 6-week cycle |
| **Breadboard** | A UI design notation showing places, affordances, and connections — no visual styling |
| **Circuit breaker** | The rule that projects not finished within the cycle don't get extended by default |
| **Cleanup mode** | The final phase before launching a new product — unstructured, leadership-directed |
| **Cool-down** | Two weeks between cycles for bug fixes, exploration, and the betting table |
| **Cycle** | A six-week period of uninterrupted building |
| **Discovered tasks** | Tasks the team finds by doing real work, as opposed to imagined tasks planned up front |
| **Downhill** | The phase of a scope where all unknowns are solved and only execution remains |
| **Fat marker sketch** | A rough visual sketch drawn with a thick line to prevent over-specification |
| **Hill chart** | A diagram plotting each scope on a spectrum from unknown to known to done |
| **Iceberg** | A scope where front-end and back-end work are significantly imbalanced |
| **Imagined tasks** | Tasks the team expects they'll need based on thinking alone, before doing real work |
| **Layer cake** | A scope with evenly distributed UI and back-end work, estimable by surface area |
| **Must-haves** | Tasks required for a scope to be considered done |
| **Nice-to-haves (~)** | Tasks worth doing if time allows; marked with ~ and cut first under time pressure |
| **Pitch** | A document presenting a shaped project for consideration at the betting table |
| **Production mode** | The phase of new product development after core architecture is settled |
| **R&D mode** | The earliest phase of new product development — senior team spikes to find the architecture |
| **Rabbit hole** | A part of a project that is too unknown or complex to bet on safely |
| **Raw idea** | A request or feature idea in words that hasn't been shaped yet |
| **Scope** | An integrated slice of a project that can be built and finished independently |
| **Scope hammering** | Actively and forcefully questioning work to cut scope and stay within the time box |
| **Shaping** | The up-front design work that defines a project's elements and removes rabbit holes before betting |
| **Small Batch** | A set of 1–2 week projects that a team ships by the end of a six-week cycle |
| **Uphill** | The phase of a scope where unknowns and unsolved problems remain |
