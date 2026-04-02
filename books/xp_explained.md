# Extreme Programming Explained — Templates, Processes & Frameworks

## The Overall XP System

XP is a discipline built on four values, expressed through principles, realized through twelve practices. The practices are interdependent — the weakness of each is covered by the strengths of the others. Dropping practices erodes the whole system.

**The core equation:** Four Values → Principles → Practices → Working Software

XP is designed for teams of 2–10 programmers working on systems where requirements are vague or changing rapidly, and where a reasonable test suite can execute in a fraction of a day.

---

## The Four Values

These are the criteria for every decision. If a practice or approach doesn't serve at least one of these values, eliminate it.

| Value | What It Means | What It Looks Like in Practice |
|-------|--------------|-------------------------------|
| **Communication** | Problems trace back to someone not talking to someone else about something important. Every practice must keep the right communication flowing. | Pair programming, daily stand-ups, on-site customer, asking the system ("have you written a test for that?") |
| **Simplicity** | Do the simplest thing that could possibly work, right now. Don't design for tomorrow. The future is uncertain; simple code is easier to change. | "What is the simplest thing that could possibly work?" as the standing question. No features built on speculation. |
| **Feedback** | Concrete feedback about the current state of the system is priceless. Optimism is the occupational hazard; feedback is the treatment. | Unit tests running green/red, functional test scores, velocity tracking, short iterations, early production |
| **Courage** | Given communication, simplicity, and feedback — go at top speed. Fix architectural flaws mid-release. Throw away bad code. Try radical refactorings. | Fixing a fundamental flaw even when it breaks half your tests. Throwing away a day's work to start clean. |

There is a fifth, underlying value: **Respect**. If team members don't care about each other and what they're doing, XP is doomed.

---

## The Principles

These translate the values into concrete guidance. Use them when choosing between alternatives.

### Primary Principles

| Principle | Description | Application |
|-----------|-------------|-------------|
| **Rapid Feedback** | Time between action and feedback determines learning rate. Shorten feedback loops at every scale. | Tests run in minutes. Iterations measured in weeks. Releases in months, not years. |
| **Assume Simplicity** | Treat every problem as solvable with ridiculous simplicity. Time saved on the 98% of simple problems funds the 2% of hard ones. | "I would naively assume a linear search works." Push back against premature complexity. |
| **Incremental Change** | Big changes made all at once don't work. Every change — code, plan, team, process — should be the smallest that makes a difference. | Refactor one step at a time. Change one practice at a time. Grow the team one person at a time. |
| **Embracing Change** | The best strategy preserves the most options while solving the most pressing problem. Don't fight change; design for it. | Short releases, flexible scope, on-site customer, just-in-time design. |
| **Quality Work** | Quality isn't a free variable. The only valid values are "excellent" and "insanely excellent." Lowering quality destroys morale and slows everything down within weeks. | Unit tests always at 100%. Refactor before adding features. No deliberate quality sacrifices. |

### Supporting Principles

| Principle | Meaning |
|-----------|---------|
| **Teach Learning** | State strategies, not commandments. Let teams learn how much testing, design, and refactoring they actually need. |
| **Small Initial Investment** | Too many resources too early is a disaster. Tight budgets force focus and discipline. |
| **Play to Win** | Do everything that helps the team win. Don't write documents, hold meetings, or follow processes to cover yourself — only do what produces value. |
| **Concrete Experiments** | Every abstract design decision should be tested. The result of a design session should be a series of experiments, not a finished design. |
| **Open, Honest Communication** | Programmers must be able to deliver bad news early without punishment. If someone looks around before answering a question, something is deeply wrong. |
| **Work With Human Nature** | People like winning, learning, interacting, being trusted, doing good work. Design the process so short-term self-interest serves long-term team interest. |
| **Accepted Responsibility** | Responsibility can only be accepted, not assigned. Never tell someone what to do and how long it will take. Ask them to take responsibility and listen to the answer. |
| **Local Adaptation** | Adapt every practice to your local conditions. This is your process. You decide. You must be aware whether it's working. You must change it when it isn't. |
| **Travel Light** | Maintain few artifacts, simple artifacts, and only valuable artifacts. Tests and code. That's it. |
| **Honest Measurement** | Measure at the level your instruments actually support. "Two weeks, more or less" is more honest than "14.176 hours." Lines of code is a useless metric. |

---

## The Twelve Practices

### Practice Interaction Map

The practices form a mutual support network. Each one compensates for weaknesses in the others. This is why partial adoption gives partial results.

| Practice | Its Weakness | Covered By |
|----------|-------------|------------|
| Planning Game | Rough plan with lots of unknowns | Short releases, on-site customer, continuous feedback |
| Small Releases | Can't solve big problems quickly | Planning Game (prioritize highest value first), continuous integration |
| Simple Design | Might design into a corner | Refactoring, pair programming, tests |
| Testing | Takes time; programmers resist | Simple design (makes tests easy), pair programming (partner insists) |
| Refactoring | Risky; could break things | Tests, collective ownership, coding standards, continuous integration |
| Pair Programming | Seems slow; conflicts possible | Coding standards, rest (40-hour week), tests, metaphor, simple design |
| Collective Ownership | Chaos if unchecked | Continuous integration, tests, pair programming, coding standards |
| Continuous Integration | Takes time; conflicts possible | Tests (know quickly if broken), pair programming (fewer streams), refactoring (small pieces) |
| 40-Hour Week | Seems like not enough | Planning Game (right work), tests (fewer surprises) |
| On-Site Customer | Expensive; hard to get | Their value to the team (tests, decisions) exceeds their value elsewhere |
| Coding Standards | Programmers resist | Winning team (everyone wants to be on one) |
| Metaphor | Too vague | Real code and tests verify it quickly; refactoring refines it |

---

## The Planning Game

**Purpose:** Maximize the value of software produced by the team. Goal = invest as little as possible to put the most valuable functionality into production as quickly as possible, while reducing risk.

**Players:**
- **Business** — decides scope, priority, release composition, dates
- **Development** — provides estimates, technical consequences, process, detailed scheduling

**The cardinal rule:** Business makes business decisions. Development makes technical decisions. Neither party can unilaterally decide anything in the other's domain.

### Decision Split Table

| Decision Type | Who Decides | Who Informs |
|--------------|-------------|-------------|
| Scope of release | Business | Development (what's possible) |
| Priority of features | Business | Development (relative cost) |
| Dates of releases | Business | Development (velocity) |
| Estimates | Development | Business (what's needed) |
| Technical consequences | Development | Business (so they can decide) |
| Team process and organization | Development | Business (culture constraints) |
| Detailed story scheduling within release | Development | Business (priorities) |
| Technology choice (database, language) | Business | Development (consequences and costs both ways) |

### The Three Phases of the Planning Game

#### Phase 1: Exploration

Goal: Give both sides a picture of what the system could eventually do.

| Move | Who | Action |
|------|-----|--------|
| **Write a story** | Business | Write on an index card: story name + short paragraph describing what the system needs to do. One story = one thing the customer wants. |
| **Estimate a story** | Development | Estimate in Ideal Engineering Time: "How long would this take if this was all I had to implement, with no interruptions?" If you can't estimate it, ask for clarification or a split. |
| **Split a story** | Business | If a story is too large to estimate, or part of it is more important than the rest, split it into two or more cards. |

**Story sizing rule:** Stories should be estimable at 1–5 ideal programming weeks. Engineering tasks (sub-units of a story) should be 1–3 ideal programming days.

#### Phase 2: Commitment

Goal: Business chooses the scope and date of the next release; Development commits to delivering it.

| Move | Who | Action |
|------|-----|--------|
| **Sort by value** | Business | Divide all stories into three piles: (1) essential — system won't function without it, (2) valuable but not essential, (3) nice to have |
| **Sort by risk** | Development | Divide all stories into three piles: (1) can estimate precisely, (2) can estimate reasonably well, (3) cannot estimate at all |
| **Set velocity** | Development | Report how many Ideal Engineering Time units the team can actually deliver per calendar month (load factor is typically 2–4× ideal time) |
| **Choose scope** | Business | Pick the story cards for the release, either: (a) set a date and choose cards to fit, or (b) choose the cards and calculate the date |

**Load Factor (Velocity):** Measures the ratio of ideal engineering time to calendar time. A load factor of 3 means 3 calendar days per ideal engineering day.

#### Phase 3: Steering

Goal: Update the plan as reality teaches you things.

| Move | Trigger | Action |
|------|---------|--------|
| **Iteration** | Start of each 1–4 week cycle | Business picks the most valuable iteration's worth of stories. First iteration must produce a running end-to-end skeleton. |
| **Recovery** | Development overestimated velocity | Ask Business which stories to drop or reduce in scope to keep the release date. |
| **New story** | Business discovers a need mid-release | Write the card. Development estimates it. Business removes cards of equivalent estimate from the plan and inserts the new one. |
| **Reestimate** | Plan no longer reflects reality | Development reestimates all remaining stories and resets velocity. |

### Planning in a Week (Fixed-Price Bids)

When you have a week to respond to a tender:
1. Write larger stories — estimable in ideal programming months, not weeks
2. Base estimates on experience with similar systems only (if no experience, don't bid fixed-price)
3. Give customer tradeoff options (scope, not just price)
4. Once contract is awarded, immediately run the full Planning Game to verify the bid

---

## Story Card Template

Each story card is a physical index card (or equivalent). The format:

```
Story Name: [Short descriptive title]

Description: [1–3 sentences describing what the system needs to do,
from the customer's perspective. Not technical. Testable.]

Estimate: [X ideal engineering weeks — filled in by Development]

Priority: [Filled in by Business: Essential / Valuable / Nice-to-have]

Risk: [Filled in by Development: Precise estimate / Reasonable / Unknown]
```

**Rules for stories:**
- Written by Business (customer), not programmers
- Must be testable ("What would I check to be confident this story is done?")
- Must be estimable by Development (if not, ask for clarification or split)
- Should represent a complete piece of business value, not a technical sub-task

---

## Iteration Planning Process

At the start of each iteration (1–4 weeks):

1. **Business selects stories** — "What is the most valuable thing to work on this iteration?"
2. **Development breaks stories into tasks** — Engineering tasks of 1–3 ideal days each
3. **Programmers sign up for tasks** — Each programmer takes responsibility for specific tasks
4. **Programmers estimate their own tasks** — The person who signs up for a task estimates it (not the group — this avoids "First Tuesday Syndrome" where you sign up for someone else's estimate)
5. **Rebalance if overcommitted** — If someone has more than they can do, redistribute

**Critical rule:** The person who accepts responsibility for a task must also produce the estimate. Estimates divorced from the person doing the work create the "First Tuesday Syndrome" — coming in the next day with no idea how to implement what you've signed up for.

---

## Development Episode (The Heartbeat of XP)

One complete cycle of daily development work, start to finish:

```
1. Pick up a task card from your stack
2. Find a partner (ask someone available; if asked, you must say yes)
3. Discuss the work: What did you do yesterday that's related?
   What are the test cases for this task?
4. Write the test cases FIRST (before any implementation)
5. Run the tests — they should fail (you haven't implemented yet)
6. Implement just enough to make the tests pass
7. Run all tests — fix anything broken
8. Refactor: can the design be simpler? Is there duplication?
9. Run tests again to confirm refactoring didn't break anything
10. When the to-do card is empty, integrate:
    a. Load the current release
    b. Load your changes (resolve any collisions)
    c. Run ALL tests (yours + everyone else's) until 100% pass
    d. Release the integrated code
```

**Key behaviors during the episode:**
- Keep a to-do card for ideas that come up mid-task (don't chase them now)
- When stuck, ask for help immediately (30 seconds of the right person beats an hour alone)
- If tests won't reach 100%, throw away the work and start over — you learned something
- Pairs switch roles (keyboard/observer) naturally; pairs can reform throughout the day

---

## Testing Framework

### Two Types of Tests

| Test Type | Written By | When | Standard | Purpose |
|-----------|-----------|------|----------|---------|
| **Unit Tests** | Programmers | Before writing the method | Must always run at 100% — broken tests are the team's top priority | Programmer confidence; verifies implementation |
| **Functional Tests** | Customers (with tester help) | Story-by-story | Not necessarily 100% all the time; score should rise toward 100% as release approaches | Customer confidence; verifies business behavior |

### When to Write a Unit Test

Write a test before writing the method when:
- The interface for a method is unclear
- The implementation will be complicated
- You've thought of an unusual circumstance the code must handle
- You've found a bug (write a test that isolates it first, then fix it)
- You're about to refactor code and there's no existing test for that behavior

**Do not** write tests for code so simple it can't break. Do not write tests that can't possibly fail.

### Test Writing Mindset

Testing is a bet. The bet pays off when your expectations are violated — either the test passes when you expected it to fail (code is smarter than you), or the test fails when you expected it to pass (there's a bug). Both outcomes teach you something.

Write tests that might pay off. Over time, learn which kinds of tests tend to pay off and write more of those.

### Other Test Types (Situational)

| Test Type | When to Use |
|-----------|-------------|
| **Parallel test** | When replacing a legacy system — proves new system differs from old by a business-acceptable amount |
| **Stress test** | Complex systems where performance characteristics aren't easily predictable |
| **Monkey test** | Verifies system behaves sensibly with nonsensical input |

### Retrofitting Tests onto Existing Code

Don't attempt to go back and write tests for all existing code at once. Instead, write tests on demand:

- When you need to add functionality to untested code: write tests for its current behavior first, then add
- When you need to fix a bug: write a failing test first, then fix
- When you need to refactor: write tests first

---

## Simple Design Rules

The best design at any given moment is the one that satisfies all four constraints, in priority order:

| Priority | Constraint | Meaning |
|----------|-----------|---------|
| 1 | **Communicates everything** | The code and tests together say everything that needs to be said. No vital information lives only in someone's head or an unread document. |
| 2 | **No duplicate code** | Every piece of logic has exactly one home. (1 + 2 together = "Once and Only Once") |
| 3 | **Fewest possible classes** | Don't create classes that do and communicate nothing. Delete them. |
| 4 | **Fewest possible methods** | Don't create methods that do and communicate nothing. Delete them. |

### The Design Strategy (Step by Step)

1. Start with a test — to know when you're done, and to force design of the object interface
2. Design and implement just enough to make that test pass (and all previous tests)
3. Repeat
4. Whenever you see a chance to make the design simpler, take it

### When to Use Pictures/Diagrams

Draw pictures when:
- You think better visually
- You want to compare 2–3 design alternatives quickly
- A picture reveals asymmetry or complexity that isn't obvious in code

Rules for pictures:
- Draw a few at a time, not comprehensive documentation
- As soon as a question arises that can be answered with code, go to code
- Don't save the pictures — if you feel the need to save a whiteboard, the design hasn't been communicated to the team or to the code
- No more than 10–15 minutes of drawing before checking the idea in code

### Refactoring Trigger Checklist

Refactor when you see any of the following:
- Duplicate code anywhere in the system
- A method is too long or does more than one thing
- A class knows too much about another class
- A change in one place requires changes in many places
- You have a parallel inheritance hierarchy (two hierarchies with the same structure)
- Your stomach knots when you think about changing a particular area
- Your estimates for a section are consistently off

### Large Refactoring Strategy

When you identify a large refactoring (may take weeks or months):
1. Put the goal on a card and display it prominently
2. Take one small step toward it every time you're working near that area
3. Never drop everything to do the whole refactoring at once
4. Keep delivering stories throughout
5. When it's done, have a celebration — burn the card

---

## Design Through Architecture: The Metaphor

Every XP project needs a system metaphor — a simple, shared story that everyone (customer, programmers, managers) can tell about how the system works.

**Good metaphors:**
- "The system is like a contract management system" (naive but functional — uses terms contracts, customers, endorsements)
- "The desktop metaphor" (requires explanation but everyone gets it quickly)
- "Pension calculation is like a spreadsheet"

**What metaphors do:**
- Give everyone a coherent vocabulary for naming objects and methods
- Replace what other processes call "architecture" — but in a communicable, evolvable form
- Provide a basis for design decisions when two approaches are both valid

**How to evolve the metaphor:**
- Start with whatever metaphor makes the domain obvious
- As development proceeds, the metaphor matures — let the team discover new implications
- If the metaphor stops working, change it (this is harder; treat it like a major refactoring)

---

## Pair Programming Guide

**What it is:** Two programmers at one machine, one keyboard, one monitor. A dialog at multiple levels — this code, similar code elsewhere, past episodes, the practices themselves.

**What it is not:** One person coding while another watches. Not a tutoring session (though it may look like one early on). Not being joined at the hip.

### The Two Roles in a Pair

| Role | Focus | Activity |
|------|-------|----------|
| **Driver** (keyboard) | Tactical — implementing this method right here | Writing code, writing tests, navigating the editor |
| **Navigator** (observer) | Strategic — is this approach going to work? | Watching for test cases that might not work, looking for simplification opportunities, catching typos and logical errors |

Roles switch fluidly. Either partner can ask to take the keyboard. Switch whenever it makes sense.

### Forming Pairs

- Pairs are dynamic — reform multiple times per day
- If you have a task in an unfamiliar area, seek out someone with recent experience there
- More often, anyone available will do
- If you have two tasks, split the day: morning on one task, afternoon on the other
- If two people genuinely can't pair effectively, they don't have to — but this makes scheduling other pairings harder

### Pair Programming During XP Adoption

During the transition to XP, be more rigid than normal:
- Force yourself to pair even when uncomfortable
- Take breaks — solo exploration for a couple of hours is fine; throw away the results, but don't destroy your joy
- Set up desks so two people can sit side-by-side and shift the keyboard without moving chairs (this is non-negotiable)

---

## Continuous Integration Protocol

**Rule:** No code sits unintegrated for more than a few hours — one day absolute maximum.

### Integration Steps

```
When the integration machine is free and you have code to integrate:

1. Sit down at the integration machine (as a pair)
2. Load the current release (what everyone else has integrated)
3. Load your changes
4. Check for and resolve collisions (classes or methods changed by others)
5. Run all tests — yours and everyone else's
6. If tests fail: debug and fix (you broke them — you're responsible)
7. If you can't reach 100% in a reasonable time: throw away your changes
   and start the task over (you now know much more; it will go faster)
8. When tests are at 100%: release (commit) your integrated code
```

**Why one set of changes at a time:** When a test fails after your integration, it's obviously your fault. This makes debugging trivial. If two pairs integrated simultaneously, you'd spend hours deciding who broke what.

**Infrastructure requirements:** Fast build and test cycle (tests must run in minutes). Good version control that can detect and report collisions.

---

## Collective Ownership Rules

- Anyone can change any code anywhere in the system at any time
- If you see an opportunity to improve code and it will make your life easier, improve it
- The constraint: you must keep all tests passing after any change
- You are not required to improve code; you are permitted to

**What collective ownership prevents:**
- Complex code living long — someone will simplify it
- Knowledge silos — any part of the system must be knowable by anyone on the team
- Getting blocked by someone else's bad design decisions

**What makes collective ownership safe:**
- Tests (you know if you broke something)
- Short integration cycles (collisions discovered in hours, not weeks)
- Coding standards (no reformatting needed before refactoring)
- Pair programming (second set of eyes before touching unfamiliar code)

---

## Management Framework

### The Manager's Role in XP

XP management is decentralized decision-making, not centralized control. The manager's job is:

| Responsibility | What It Means |
|---------------|---------------|
| **Run the Planning Game** | Facilitate Business/Development split; enforce the rules; stay calm when things get emotional |
| **Collect metrics** | Track and display the data the team needs to make decisions |
| **Make metrics visible** | Post Big Visible Charts, updated at least weekly |
| **Intervene when necessary** | When problems can't be resolved by the team — personnel, process, kill/redirect the project |

### Metrics to Track

Keep only 3–4 metrics at a time. Retire metrics when they approach 100% (except unit tests, which must be 100% and function more like a precondition than a metric).

**Core metric: Load Factor / Velocity**
- Track: ratio of estimated development time to actual calendar time
- Update: at minimum weekly; check at the end of every iteration
- Use: to set velocity for Planning Game, to detect process drift

**Big Visible Chart principle:** Post a chart where the whole team sees it. Update it regularly. Don't send reports — show them. If you think there aren't enough tests being written, put up a chart of test count and update it daily. You probably won't need to say anything else.

### The Coach Role

| Duty | What It Looks Like |
|------|------------------|
| **Guardian of process** | Notice when people deviate from the team's chosen process; bring it to the team's attention calmly |
| **Development partner** | Available to pair with new programmers or on difficult technical tasks |
| **Long-term design vision** | See large-scale refactoring goals; encourage small steps toward them |
| **Skills teaching** | Help programmers with testing, refactoring, design — but work to make yourself unnecessary |
| **Calm under pressure** | In the next two weeks, you can only get two weeks of work done. Either it's enough or it isn't. |

**How to coach:** Work indirectly as much as possible. Suggesting a test case that can only be satisfied by a better design is better than fixing the design yourself. Every time you guide the team directly, you make them less self-reliant. When you must be direct — be direct.

**The measure of a good coach:** How few technical decisions you make. The job is to get everybody else making good decisions.

### The Tracker Role

| Duty | Cadence |
|------|---------|
| Gather actual vs. estimated data | Twice weekly (more frequent measurement doesn't improve results) |
| Report estimates vs. actuals at iteration level | Every iteration |
| Track functional test scores | Running log |
| Track defects: who accepted responsibility, what test was added | Per defect |
| Provide midpoint assessment | Halfway through each iteration: on track or not? |
| Release projection | A couple of iterations in: will we make the release? |

### Intervention Decision Framework

Intervene when the team cannot resolve a problem through its own distributed decision-making. Before intervening, ask: what should you have done earlier to prevent this?

| Situation | Action |
|-----------|--------|
| Team member not working out | Make the decision to remove them as soon as you can't imagine a scenario where they help. Waiting makes it worse. |
| Process needs changing | Don't dictate what changes. Point out the need. Let the team design the experiment. Report on the measured results. |
| Project should be killed | It's the manager's job to know when further investment is less attractive than the alternatives. Surface this to upper management immediately. |

---

## Facilities Design Template

The physical environment directly enables or prevents XP. The optimal layout:

```
┌─────────────────────────────────────────────┐
│  [cubby] [cubby] [cubby] [cubby] [cubby]    │  <- Private spaces around perimeter
│                                              │     (phone calls, quiet work, personal items)
│     [TABLE]    [TABLE]    [TABLE]            │
│   Pair  Pair   Pair  Pair   Pair  Pair      │  <- Development machines in the center
│                                              │     (big tables, no walls, easy to share)
│              [Integration Machine]           │
│                                              │
│  [Whiteboards on every available wall]       │
│                                              │
│  [Break area: espresso, couches, toys]       │  <- Off to one side
│  [cubby] [cubby] [cubby] [cubby] [cubby]    │
└─────────────────────────────────────────────┘
```

**Requirements:**
- Development machines on tables in the center, not in corners or cubicles
- Two people must be able to sit side-by-side and pass the keyboard without moving chairs
- Cubicle walls between programming spaces: half-height or eliminated
- The team separated from other teams, but open within themselves
- Whiteboards on multiple walls (for design sessions, tracking, XP rules)
- A private "virtual" space everyone respects when someone sits in their cubby

**What to do when facilities don't cooperate:**
- Move computers, even without permission
- Remove drawer units from desks so two people can sit at one
- Stuff cotton in phone bells, lower fluorescent lights
- The message this sends the team is as important as the physical result: you control how you work

---

## XP Lifecycle: The Phases of an Ideal Project

### Phase 1: Exploration

**Duration:** A few weeks (known team/tech) to a few months (new team or tech)
**Goal:** Customers confident there's enough material for a good first release; programmers confident in their estimates

**What happens:**
- Programmers use all the actual production technology — no toy experiments
- Try building the system 2–3 different ways (different pairs try different approaches)
- Experiment with architectural ideas for 1–2 days each; compare approaches
- Simulate production loads with production hardware if possible
- Estimate every task; record actual time; refine estimates iteratively
- Customer writes stories; get copious fast feedback so they learn quickly what programmers need
- Any technology that can't be running in a week should be classified as a project risk

**Exit criteria:**
- Customer is confident there are enough stories for a good first release
- Programmers are confident they can't estimate better without actually building

### Phase 2: Planning (Commitment Schedule)

**Duration:** 1–2 days
**Goal:** Customer and programmers agree on a date and a set of stories; a commitment schedule exists

- Run the full Planning Game (Exploration → Commitment phase)
- First release should be 2–6 months long (shorter = probably too simple; longer = too much risk)
- The commitment schedule is the public, shared promise

### Phase 3: Iterations to First Release

**Duration:** 1–4 week iterations, repeated until release
**Goal:** Implement the commitment schedule, one iteration at a time

**Iteration structure:**
1. Customer selects stories for the iteration (most valuable remaining)
2. Development breaks stories into tasks, programmers sign up, estimate
3. Development episode cycle repeats daily
4. At iteration end: customer runs functional tests for that iteration's stories
5. Celebrate completed iterations — pizza, signed story cards, acknowledge the accomplishment
6. Track deviations from plan (going faster? slower?); adjust the plan

**First iteration special case:** Pick stories that force you to create the whole architecture — even if in skeletal form. The system must run end-to-end, however embryonically, at the end of iteration 1.

**Detecting trouble:** If functional test scores flatten below target, or if fixing one defect causes another — there's an architectural flaw. Fix it immediately, even if it breaks half the tests. That takes courage.

### Phase 4: Productionizing

**Duration:** Last few iterations before release
**Goal:** Tighten feedback, verify production fitness, tune performance

- Shorten iterations (move to 1-week cycles)
- Daily stand-up meetings so everyone knows what everyone else is doing
- Add certification tests required by the production environment
- Parallel testing: prove new system works like (or better than) the old
- Performance tuning: "Make it run, make it right, make it fast" — tune now, with real hardware and realistic load estimates
- Be conservative about what changes go into this release (risk matters more here)
- When it goes live: throw a party

### Phase 5: Maintenance (The Normal State)

**Duration:** Years
**Goal:** Simultaneously produce new functionality, support production, incorporate new team members

Every release starts with a new Exploration phase:
- Try large refactorings deferred from last release
- Experiment with new or updated technology
- Customer looks for a "big winner" for the business

**Production velocity adjustment:**
- Measure the effect production support has on development velocity
- Production support typically increases the ratio of calendar days to ideal engineering days by 50%
- Be conservative in new estimates; measure rather than guess
- Rotate all programmers through production support duties — there are things you only learn there

**New team member onboarding:**
1. Iterations 1–2: Ask lots of questions, act as a pair partner, read tests and code
2. When ready: take responsibility for a few tasks at a reduced load factor
3. When demonstrated: raise load factor to full

**Team handoff strategy:** Replace team members gradually over time. Never do a single big handoff. The culture of the project is as important as the design details, and culture can only be transmitted through personal contact.

### Phase 6: Project Death

**Good death:** Customer can't think of new stories. System is in mothballs.
- Write a 5–10 page tour of the system (the document you'd want to find in 5 years)
- Celebrate the system's life

**Bad death:** System can no longer accept change economically; defect rate is intolerable.
- Keep eyes open; the team, customers, and managers should agree before pulling the plug
- Throw a farewell party anyway — invite everyone who worked on it
- Analyze what caused the downfall — what to look for next time
- Imagine what you'd do differently

---

## Roles Reference

### Programmer

**Core responsibility:** Communication through code. Your job isn't done when the computer understands; it's done when the human reader understands.

**Required skills:**
- Pair programming (learnable; you'll have to communicate closely)
- Habit of simplicity — challenge every requirement; how much of this is really necessary?
- Refactoring — as much depth and subtlety as programming itself
- Unit testing — with taste and judgment, not just coverage
- Willingness to give up individual ownership for collective ownership

**Required mindset:**
- Acknowledge your fears (looking dumb, being obsolete, not being good enough)
- With the team's help, move past the fears and get on with writing great software

### Customer

**Core responsibility:** Knowing what to program. Making decisions under uncertainty.

**Required skills:**
- Writing stories (learned through rapid feedback from programmers)
- Writing functional tests ("What would I check to be confident this story is done?")
- Making priority decisions confidently: "This is more important than that"
- Changing your mind when conditions change ("We don't absolutely have to have this until next quarter")

**The key shift:** You influence the project without controlling it. Business conditions, team capabilities, technology — all shape what gets built. Your job is to steer, not to dictate.

**Ideal customer profile:** Someone who will actually use the system, with enough perspective to see beyond "how things have always been done."

### Tester

**Core responsibility:** Help the customer write functional tests. Make functional tests automatic and isolated. Run them regularly and post results prominently.

Not: a separate person whose job is to humiliate programmers. Not: someone who churns out as many tests as possible.

Tester as better: someone placing bets on tests that will pay off — finding bugs, finding specifications that were wrong. Learning over time which bets pay off.

### Tracker

**Core responsibility:** Close the feedback loop on estimates. Keep the big picture visible.

| Cadence | Activity |
|---------|----------|
| Twice weekly | Gather actual time vs. estimated time per task |
| Mid-iteration | "Are we going to make it at the current pace? What needs to change?" |
| Every iteration | Report estimate accuracy (e.g., "Two-thirds of estimates last time were 50%+ too high") |
| Every few iterations | "Are we going to make the release without major changes?" |
| Running log | Functional test scores; defects by owner and associated test |

Gather data with minimum disruption. Ask questions twice a week, not twice a day. The goal is gentle awareness, not surveillance.

### Coach

**Core responsibility:** The process as a whole. Notice deviations. Remain calm.

**The indirect approach (preferred):**
- Suggest a test case that can only be satisfied by fixing a design problem
- Ask questions that lead the team to see what you see
- Reserve direct intervention for situations where gentle guidance can't work

**When to be direct:** When confident programmers have a blindspot that only plain speaking will fix. Grab the yoke with both hands — but only long enough to get back on track, then let one hand drop.

**The coach's diminishing role:** As the team matures, coaching becomes everyone's job. Work toward making yourself unnecessary.

### Consultant

Brought in for deep specialized technical knowledge the team lacks.

**How XP uses consultants:**
- Define the problem precisely; have tests that show when it's solved
- One or two team members sit with the consultant throughout — the goal is to learn, not to outsource
- When the consultant leaves, the team may rebuild the solution themselves — this is expected, not insulting

### Big Boss

**What the team needs from you:**
- Courage to let the team work their way
- Confidence in what they produce
- Willingness to check in frequently (they will ask you to)
- Honest engagement when something doesn't make sense — ask them to explain

**What the team will do that might surprise you:**
- Explain the consequences of your decisions on the schedule, precisely
- Invite you to reduce scope when you don't provide what they asked for
- This is honest communication, not whining

---

## Business Arrangements with XP

### Fixed-Price / Fixed-Scope Contracts

XP transforms this into: **fixed price / fixed date / roughly variable scope**

How it works:
1. Initial scope is a "for instance" — "For X amount, we think we could produce these stories in Y months"
2. Customer decides if those stories are worth X
3. As development proceeds, customer replaces lower-priority stories with higher-value ones they discover
4. Result: customer gets what they actually want, not what they guessed they'd want

**Alternative framing:** The team offers a subscription — working at top speed for a set time. Every iteration, the customer has a formal chance to change direction.

**Small releases within fixed contracts:** A 12-month contract should put the system in production after 3–4 months, with monthly or bimonthly releases thereafter. This gives the customer natural exit points.

### Outsourcing

XP outsourcing advantages over traditional:
- Customer has tests to verify that any future changes don't break existing functionality
- Customer representative sits with the team, understanding the system from the inside
- Customer can steer direction throughout, not just at delivery

### Insourcing (Gradual Transition)

Gradually replace supplier team members with customer employees:

| Phase | Team Composition |
|-------|-----------------|
| Initial development (e.g., month 1–3) | Supplier team + 1 customer employee |
| Every other month thereafter | Add 1 customer employee, remove 1 supplier employee |
| End of contract | 50% customer employees, ready to support and develop |

Velocity will be lower than pure outsourcing, but risk of an unmaintainable handoff is eliminated.

### Completion Bonuses and Late Penalties

The Planning Game gives XP teams an advantage in both:
- The team controls velocity and scope; they can be quite confident they'll hit the date
- Watch for: customers who might use original story list to deny bonuses even if the delivered system is more valuable (because stories were replaced mid-project)
- If a customer might do this, don't sign the bonus clause

### Frameworks and Shrinkwrap Products

**Frameworks:** Business is played by a programmer who has actually built the kind of applications the framework is supposed to support. Framework features become stories. Once deployed externally, use deprecation (warning before removal) to evolve interfaces.

**Shrinkwrap:** Business is played by the marketing department, supported by expert users, focus groups, and salespeople. Consider hiring an expert user of the product type (a trader, a typesetter, a game player) to sit with Business.

---

## XP Adoption Strategy

### Starting XP on a New Project

Kent Beck's adoption process:

```
-1. Rearrange furniture so you can pair program and the customer can sit with you
 0. Buy snack food
 1. Pick your worst problem
 2. Solve it the XP way
 3. When it's no longer your worst problem, repeat
```

Start with the two highest-leverage entry points:
- **Testing** — if quality is your biggest problem
- **Planning Game** — if Business/Development power imbalance is your biggest problem

### Retrofitting XP onto an Existing Project

**Testing retrofit:**
- Do not go back and write tests for all existing code at once
- Write tests on demand: before adding to untested code, before fixing bugs, before refactoring
- Parts of the system you visit frequently will become test-covered quickly; the rest will follow or become irrelevant

**Design retrofit:**
- Identify 2–3 large-scale refactoring goals; put them on visible cards
- Take one small step toward each goal every time you're working nearby
- When the big refactoring is done: ceremoniously burn the card and celebrate

**Planning retrofit:**
- Convert existing requirements into story cards
- Educate the customer: they now have far more influence than before — this may take time to sink in
- Run the Planning Game from day one

**Management retrofit:**
- Catch yourself making decisions that belong to programmers or customers
- Don't panic when you do; just name it and redirect to the right person
- Under pressure, everyone reverts — remind the team of the rules they chose

**Development retrofit:**
- Set up the desks before anything else
- Be more rigid about pairing during transition than you'd normally need to be
- Bring untested code forward: touch it → test it

### When the Project Is Already in Trouble

Before switching to XP on a troubled project:
- Your adoption success rate is drastically lower under stress
- Set modest goals: learn one thing, improve one area
- If switching, make it dramatic — half-measures leave everyone in the same state
- Seriously evaluate: would you be better off without the existing code base? If yes, flush it, take a week off, start fresh

---

## When Not to Use XP

XP will not work (and you should know this in advance) in these conditions:

| Condition | Why XP Fails |
|-----------|-------------|
| Team larger than ~10–12 programmers | The single-threaded integration process becomes the bottleneck; coordination costs explode |
| Culture that requires pointing the car (big up-front specs, top-down planning) | XP requires continuous steering and engagement; this culture will fight the process constantly |
| Long-hours culture (overtime as proof of commitment) | You cannot execute XP tired; the second consecutive week of overtime is a sign something is broken |
| Technology with a steep change cost curve (e.g., shared relational schema with 200 dependent apps) | XP requires cheap change; if change is expensive you can't evolve the design |
| Very slow feedback loops (24-hour compile, 2-month QA cycles) | XP depends on frequent integration, testing, and production releases |
| Physically separated teams (different floors, different buildings) | Pair programming, osmotic communication, serendipitous collaboration are all impossible |
| Distrustful customers who won't engage as partners | The Planning Game requires honest engagement; without trust, neither side can play their role |
| Environments where realistic testing is impossible (single million-dollar machine at capacity) | Without automated tests, most of XP falls apart |

---

## Risk Address Table

XP specifically addresses these common software risks:

| Risk | XP Response |
|------|-------------|
| **Schedule slips** | Short release cycles (few months max); 1–4 week iterations; highest priority features first so slips cut less-valuable work |
| **Project canceled** | Customer chooses smallest release that makes business sense; something valuable is always in production or nearly there |
| **System goes sour** | Comprehensive automated test suite run after every change; refactoring prevents cruft accumulation |
| **High defect rate** | Unit tests (programmer perspective) + functional tests (customer perspective) |
| **Business misunderstood** | On-site customer part of the team; specification refined continuously during development |
| **Business changes** | Short release cycle; customer can substitute new stories for unimplemented ones mid-release |
| **False feature rich** | Planning Game insists only highest-priority stories are implemented |
| **Staff turnover** | Programmers own their estimates; pair programming spreads knowledge; collective ownership eliminates knowledge silos; explicit onboarding model for new members |

---

## The Four Variables: Decision Framework

Every project has exactly four variables. External forces (customers, managers) can set any three. Development sets the fourth. No one can set all four.

| Variable | Notes |
|----------|-------|
| **Cost** | Most constrained; can't simply buy your way to quality, scope, or speed; has to start small and grow |
| **Time** | Often externally constrained (fiscal year, trade show, regulatory deadline) |
| **Quality** | Not truly a free variable; the valid range is "excellent" to "insanely excellent"; cutting quality costs more than it saves within weeks |
| **Scope** | The most important and most flexible variable; actively managing scope gives managers and customers control over the other three |

**The XP approach:** Fix cost, time, and quality. Manage scope continuously as development teaches you what's actually valuable.

**When all four are set externally:** Quality goes out the window first. Then time. You get crappy software late. The solution is to make all four variables visible to everyone so conscious choices can be made.

---

## Economics of Software: Decision Framework

### Options Thinking

Evaluate every design decision as an option:

| Option Type | Value Increases When | XP Mechanism |
|-------------|---------------------|--------------|
| **Option to abandon** | More value extractable if you cancel | Small releases — always have something in production |
| **Option to switch** | Requirements can change mid-project | Planning Game steering phase; on-site customer |
| **Option to defer** | Can wait without losing the opportunity | Just-in-time design; don't build features before they're needed |
| **Option to grow** | Can scale up quickly given more investment | Simple design; collective ownership; standard practices |

**Key insight:** The value of options is dominated by uncertainty. The higher the uncertainty (technical risk, changing requirements, changing business environment), the more valuable XP's option-preserving practices become.

### The Design Deferral Rule

For each design decision you're considering making today:

```
Cost of deciding today =
  Cost of making the decision now
  + Interest on that investment
  + Ongoing "design tax" (more to test, explain, understand)

Benefit of deciding today =
  Probability the decision is right × Value if right

If: Cost of deciding today > Expected benefit of deciding today
Then: Defer the decision

Exception: Defer only if the cost of making the decision tomorrow
  is not significantly higher than making it today.
```

For most decisions in most projects: defer. The probability of being right is lower than you think. The cost of carrying wrong design is higher than you think.

---

## Glossary of Key XP Terms

| Term | Definition |
|------|-----------|
| **Story** | One thing the customer wants the system to do. Estimable at 1–5 ideal programming weeks. Testable. Written on an index card. |
| **Engineering Task** | One thing the programmer knows the system must do. Estimable at 1–3 ideal programming days. Derived from stories. |
| **Ideal Programming Time** | How long a task would take if it were all you had to do, with no interruptions, meetings, or disasters. |
| **Load Factor** | The ratio of calendar time to ideal programming time. Typically 2–4. Accounts for meetings, interruptions, context switching. |
| **Velocity (Team Speed)** | How many ideal programming weeks the team produces per calendar period. Set at the start; adjusted by tracking actuals. |
| **Iteration** | A 1–4 week period. Starts with customer choosing stories. Ends with customer running functional tests. |
| **Iteration Plan** | A pile of stories + a pile of tasks. Programmers sign up and estimate their own tasks. |
| **Commitment Schedule** | A release and a date. Public promise refined one iteration at a time. |
| **Release** | A pile of stories that together make business sense. Small enough to be honest; large enough to be valuable. |
| **Functional Test** | A test written from the customer's perspective. Verifies a story is done. |
| **Unit Test** | A test written by a programmer. Must always run at 100%. Verifies implementation. |
| **Refactoring** | A change to the system that leaves behavior unchanged but improves some non-functional quality: simplicity, flexibility, understandability, performance. |
| **System Metaphor** | A story everyone — customers, programmers, managers — can tell about how the system works. Guides naming and design decisions. |
| **Entropy** | The tendency of a system to become buggier over time, and for changes to become more expensive. XP's enemy. |
| **Recovery** | A planning move where the customer reduces scope to preserve the release date when velocity drops. |
| **Reestimation** | A planning move where Development reestimates all remaining stories and resets velocity. |
