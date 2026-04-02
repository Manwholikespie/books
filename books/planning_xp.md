# Planning Extreme Programming — Templates, Processes & Frameworks

*Kent Beck and Martin Fowler (2000)*

---

## The XP Planning Philosophy

Three core principles underpin everything in this book:

1. **Planning is not prediction** — A plan is a snapshot of current understanding, not a contract with the future. Expect it to change constantly.
2. **Driving, not aiming** — Software development is steered with continuous small corrections, not pointed at a target and held steady. "Ready... Fire... Aim... Aim... Aim..."
3. **Honest plans only** — A plan that diverges from reality destroys motivation and trust. Keep plans honest even when the news is bad.

---

## The Two Bills of Rights

These rights define the foundational relationship between business and technical people. Post them. Use them to resolve disputes about who gets to decide what.

### Customer Bill of Rights

| Right | What It Means in Practice |
|-------|--------------------------|
| Overall plan | Customer can see what can be accomplished, when, and at what cost |
| Maximum value | Every programming week produces the most possible business value |
| Running proof | Progress is shown in working, tested software — not status reports |
| Change without penalty | Customer can change priorities and substitute features without exorbitant cost |
| Scope rescue | When schedule is at risk, customer is told in time to reduce scope and restore the date |
| Cancel at any time | Customer can stop and still have a useful system reflecting investment to date |

### Programmer Bill of Rights

| Right | What It Means in Practice |
|-------|--------------------------|
| Clear priorities | Know what is needed and in what order |
| Quality work | Never forced to sacrifice quality for speed |
| Help available | Can ask for and receive help from peers, managers, customers |
| Own estimates | Programmers make and update their own estimates — not assigned by management |
| Own responsibilities | Programmers accept tasks voluntarily — not assigned by fiat |

---

## The Power Balance Framework

XP planning works by strictly separating who decides what. Violations of this are a root cause of most project failures.

| Decision Type | Who Decides | Examples |
|--------------|-------------|----------|
| **Business decisions** | Customer / business people | Dates, scope, priority |
| **Technical decisions** | Programmers | Estimates, architecture, design |

The critical rule: **Programmers estimate. Business people prioritize.**

Business people cannot override estimates. Programmers cannot set priorities. When a manager says "you have three months" in response to a programmer's estimate of six months, that is not a negotiation — it is a guarantee of failure.

---

## The Four Variables Framework

Every project is controlled by four levers. Move any one and the others shift. You cannot fix all four simultaneously — something must give when surprises occur.

| Variable | Who Controls It | How It Works |
|----------|----------------|-------------|
| **Cost** | Business | More people = more communication overhead; diminishing returns; delayed effect |
| **Quality** | Programmers | The only lever that can be moved quickly — but moving it always has long-term costs |
| **Time** | Business | Fixed externally (contracts, markets, VC runway); changing it is the hardest lever |
| **Scope** | Customer (with programmer input on estimates) | The primary adjustment lever in XP — add or remove stories |

**Key insight:** In traditional projects, quality absorbs surprises (less testing, less design). XP makes scope the adjustment variable instead — this keeps quality high while letting the plan remain honest.

**The scope lever in practice:** "We can't do everything in the time available. Which stories do you want most?" This is the core negotiation of XP planning.

---

## The Shopping Model for Planning

At every level of planning — project scope, release, iteration — the same model applies:

| Shopping Element | Planning Equivalent |
|-----------------|-------------------|
| Items | Stories (chunks of functionality) |
| Prices | Estimates (in ideal weeks or story points) |
| Budget | Team velocity (stories completed per iteration) |
| Constraints | Business and technical constraints |

**Sales:** If stories turn out easier than estimated, that's a sale — more can fit in the budget.
**Rain check:** If a story must be deferred to save a date, that's a rain check — "IOU one wizard."
**Inflation:** If stories turn out harder than estimated, the prices go up and fewer fit.

---

## Yesterday's Weather Rule

The simplest and most reliable velocity rule:

> **Say you'll do as much this period as you actually got done last period.**

### How to Apply It

1. Count how many ideal weeks of stories the team completed last iteration.
2. That number is the commitment for next iteration.
3. Do not adjust up for optimism, guilt, or pressure.
4. Do not adjust down for pessimism.
5. Yesterday's Weather will self-correct for team changes, new technology, and all other variables — automatically.

### Why It Works

- Prevents habitual overcommitment
- When overcommitted, creates pressure to finish some things completely rather than half-finish everything
- After a disaster, guarantees breathing room to recover
- Easy to explain to everyone — no black-box calculations
- Automatically tracks team changes, new members, technology shifts

### Individual Programmer Velocity

Each programmer tracks their own velocity separately. A programmer signs up for no more ideal days of tasks than they completed last iteration. Velocity is not a productivity measure — it is a predictive tool. Never use it to compare programmers.

---

## Project Hierarchy

XP structures work at three nested levels. Each level feeds information to the others.

```
PROJECT
  └── RELEASES (1–6 months each)
        └── ITERATIONS (1–3 weeks each, typically 2)
              └── TASKS (1–3 ideal days each)
                    └── STORIES (assigned to iterations; 1 ideal day to 3 ideal weeks each)
```

| Level | Time Frame | Unit of Work | Who Drives It | Output |
|-------|-----------|--------------|--------------|--------|
| Project scope | Full project | Big stories | Customer + senior programmer | Go/no-go decision |
| Release plan | 1–6 months | Stories | Customer chooses, programmers estimate | List of stories per iteration |
| Iteration plan | 1–3 weeks | Tasks | Programmers sign up | Task list with owners and estimates |
| Daily | Each day | Progress | Tracker + team | Updated task estimates; stand-up awareness |

---

## Project Scoping Process ("The Big Plan")

Use this before significant investment to answer: "Does this project make sense at all?"

### Step 1: Gather Big Stories

Write one per index card. Keep them at a level where estimates come out in months, not days. If an estimate comes out in days, the story is too small. If a story can't be estimated at all ("easy to use"), break it into concrete sub-stories.

### Step 2: Rough Estimation Table

| Story | Rough Estimate (months with N people) |
|-------|--------------------------------------|
| [Story 1] | [X months] |
| [Story 2] | [X months] |
| ... | ... |
| **Total** | **[Sum]** |

### Step 3: Negotiate Scope

Compare the total against available time/budget. The shouting usually starts here. The negotiation is:

1. Present the total honestly.
2. Let the business identify which stories are essential for the first release.
3. Identify what can be done in the available time.
4. Agree on a first release target — a subset of stories that makes business sense.

**Key rules:**
- Move fast. The big plan should take hours, not days.
- Use rough estimates. Precision is false comfort at this stage.
- If you don't have experience, do a spike (a quick prototype or experiment) to get a number.
- The big plan exists only to answer "should we invest more?" — not to commit to a delivery schedule.

---

## User Story Framework

### What Makes a Good Story

| Criterion | Description |
|-----------|-------------|
| **Understandable** | Written in plain language the customer can read and verify |
| **Estimable** | Specific enough that programmers can put a number on it |
| **Testable** | You can define acceptance tests that confirm it's done |
| **Valuable** | Delivers something the customer cares about |
| **Small enough** | Can implement several in one iteration (typically a few days to a couple weeks) |
| **Independent** | Can be built in any order without cascading dependencies |

### Story Card Format

A story card contains exactly three things:
1. **Name** — Short title
2. **Story** — One or two sentences describing what the customer wants
3. **Estimate** — In ideal weeks (added by programmers, not customers)

Nothing else. No status fields, no priority codes, no elaborate metadata. Simplicity is the point.

### Story Size Guidelines

| Situation | Action |
|-----------|--------|
| Estimate comes out in months | Story is too big — break it into smaller stories |
| Can't estimate the story | Customer needs to make it more concrete; programmers may need a spike |
| Story has mixed priorities embedded within it | Split along priority lines — factor out the lower-priority work |
| Story is too small to estimate meaningfully | Combine with related stories |

### Story Writing Process

1. Customer and 1–2 programmers sit down together.
2. Customer proposes 2–5 stories.
3. Programmers check: Can we estimate it? Is it testable? Is it sized right?
4. If not, customer rewrites or splits.
5. Programmers estimate those stories (not the customer).
6. Both parties discuss details needed for estimation — this is the real value of the process.
7. Repeat. Do not try to write all stories at once.

**When to start development:** When the customer is confident the most important stories have been identified and there are enough stories for several months of development.

### Story Lifecycle

| Phase | What Happens |
|-------|-------------|
| Writing | Customer writes; programmers estimate; both negotiate size |
| Release planning | Customer assigns to release/iteration; can reorder or defer any time |
| Iteration planning | Programmers break into tasks; customer provides narrative/acceptance tests |
| Development | Programmers build; customer clarifies; customer demos and signs off |
| Done | Customer runs acceptance tests; acceptance = story is done; card can be discarded |

### When Is a Story Done?

A story is done when:
1. The customer has been shown the working functionality.
2. The customer agrees it substantially fulfills what was expected.
3. The acceptance tests pass (or the customer explicitly accepts the failures).

The customer — not the programmer — decides when a story is done. Best practice: have the customer cross the task off the board, not the developer.

---

## Estimation Framework

### Core Principle: Compare to Known Work

The single most effective estimation technique:

1. Find a story you've already built that is similar.
2. Look at how long it actually took.
3. Assume this story will take the same amount of effort.
4. If it's about twice as big, double the estimate. If half as big, halve it.

### Units: Ideal Weeks

**Ideal time** = time working without interruption, at full productivity. Not calendar time.

- Estimates are in ideal weeks (or ideal days for tasks).
- Actual calendar time will be longer — that's handled by velocity, not by inflating estimates.
- Use the same unit consistently across all stories.

Alternative units that work equally well: story points, task points, "Gummi Bears." What matters is consistency.

### When You Have No History (First Plan)

| Method | How |
|--------|-----|
| Self-estimation | Ask: "If this story was all I had to do, with no distractions, how long would it take?" |
| By comparison | Start with stories you feel most comfortable estimating; estimate others relative to those |
| From similar projects | Use another team's velocity as a reference, but have your team do its own estimates |
| Measure during exploration | Track ideal time vs. calendar time during story-writing phase; ratio gives first velocity guess |

**Never let someone else's estimates be held over programmers.** Estimates assigned from outside create resentment and dishonesty.

### Improving Estimates Over Time

- Track actuals: record how long each story and task actually took.
- Precision of records = precision of estimates. If estimating to nearest ideal week, track actuals to the nearest ideal week.
- Estimates naturally improve over 3–5 iterations as historical data accumulates.

---

## Release Planning Process

### Roles in Release Planning

| Role | Responsibilities |
|------|-----------------|
| **Customer** | Defines stories; decides business value; decides which stories go in this release; can change priorities any time |
| **Programmers** | Estimate each story; warn about technical risks; measure and report velocity |

### How Far Ahead to Plan

Plan 1–2 iterations in detail, 1–2 releases at a broader level. Beyond that, the cost of keeping the plan up-to-date exceeds the benefit.

### Release Plan Format

Each story card shows:
- Story name and description
- Estimate (in ideal weeks)
- Assigned iteration number
- Assigned release number

Physical cards on a wall or cork board are preferred over computer tools. They're easier to manipulate, more approachable, and don't require a computer to work with.

### Example Release Plan Table

| Story | Estimate (Ideal Weeks) | Iteration | Release |
|-------|----------------------|-----------|---------|
| Find lowest fare | 3 | 1 | 1 |
| Show available flights | 2 | 1 | 1 |
| Purchase ticket | 2 | 1 | 1 |
| Do simple customer profile | 2 | 1 | 1 |
| Review itineraries | 1 | 1 | 1 |
| Do full customer profile | 3 | 2 | 1 |
| Cancel itinerary | 2 | 2 | 1 |
| Show hotels | 3 | 1 | 2 |
| Book a hotel | 1 | 2 | 2 |
| Offer sophisticated hotel search | 3 | 2 | 2 |

### Release Capacity Formula

```
Max stories per release = Team velocity × Number of iterations in release
```

Stories assigned to a release cannot sum to more than this number.

### Ordering Stories: Value vs. Risk

Two competing forces determine story order:

| Force | Who Cares | Preference |
|-------|-----------|-----------|
| **Business value** | Customer | Highest-value stories first |
| **Technical risk** | Programmers | Highest-risk stories first |

**Resolution:** Business sequences stories. Programmers make risks visible. Programmers may be allocated a small number of story slots per iteration to address risk. The customer decides whether the risk is worth accepting.

**Default rule:** Do high-value stories first. If something goes wrong at the end of the schedule, the work at risk is the least important work.

**On dependencies:** Most ordering dependencies between stories are false. Test whether the dependency is real before building a sequencing constraint around it.

### Infrastructure Rule

Do not spend iterations building infrastructure before delivering functionality. Instead:
- Build only the infrastructure needed for the stories in each iteration.
- Evolve infrastructure as stories require it.
- Infrastructure-first projects are a common pattern in failing projects.

---

## Release Plan Rebuild

Rebuild the full release plan when:
- Deferred stories have accumulated to the point where you know you won't deliver everything planned.
- Team velocity has changed significantly.

Expect to rebuild every 3–4 iterations.

**Rebuild process:**
1. Programmers re-estimate all remaining stories (using actuals as calibration).
2. Customer selects stories to fit the remaining iterations (velocity × remaining iterations).
3. Remaining stories move to a later release or are dropped.

---

## Choosing Iteration Length

Recommended: **2 weeks** (1–3 weeks is the acceptable range).

| Consideration | Guidance |
|--------------|----------|
| Minimum useful length | Long enough to deliver at least a few stories; overhead of planning/reporting must not dominate |
| Maximum useful length | Short enough that you know where you are frequently; longer = more risk of sliding out of control |
| Start day | Not necessarily Monday — some teams prefer Tuesday so Monday can be used for tidying up the previous iteration |
| When to change | If you're missing estimates constantly, try shorter iterations. If overhead dominates, try longer. |

---

## Iteration Planning Meeting

### Purpose

Break this iteration's stories into tasks, assign tasks to programmers, and confirm the iteration is achievable.

### Who Attends

Entire team + customer.

### Duration

One day maximum; many teams do it in half a day.

### Sequence

| Step | What Happens |
|------|-------------|
| 1. Read out stories | Customer reads the iteration's stories aloud — everyone hears from the customer's perspective |
| 2. Clarify stories | Customer provides a narrative (a few pages of detail) or draft acceptance tests; this supplements conversation, not replaces it |
| 3. List tasks | Everyone brainstorms tasks needed for each story; write each on the whiteboard |
| 4. Add technical tasks | Add purely technical work (refactoring, infrastructure, experiments) to the list |
| 5. Sign up | Programmers voluntarily sign up for tasks they want — not assigned |
| 6. Estimate tasks | Each programmer estimates their own tasks (1–3 ideal days per task is the target) |
| 7. Check capacity | Sum each programmer's task estimates against their individual velocity |
| 8. Rebalance | If short: customer defers stories or splits stories. If over: customer adds stories. |

### Task Estimation Rules

- Programmer estimates their own task — not compared to other programmers.
- Always assume pair programming (a partner).
- A task is not done until unit tests are written and passing.
- "I'm done coding but haven't tested" means the task is not done.

### Task Breakdown Rules

- Each task = 1–3 ideal days.
- Look for overlap between stories — shared tasks are good.
- Note dependencies between tasks informally; don't build PERT charts.
- Technical tasks should be added alongside story tasks; both get estimated.

### Balancing the Iteration

| Situation | Action |
|-----------|--------|
| All tasks signed up and within velocity | Done. |
| Tasks remain unclaimed | Ask the customer to defer stories until the load fits. |
| Time remains after sign-up | Ask the customer to add stories or split a story to bring in more work. |

---

## Iteration Tracking

### The Tracker Role

Someone on the team owns iteration tracking. The tracker visits each programmer individually 2–3 times per week.

### Tracker's Two Questions (Per Task)

1. How many ideal days have you worked on this task?
2. How many more ideal days do you need before you're done?

Never ask "what percentage complete?" — the answer is almost always meaningless.

### Iteration Progress Table

Track each programmer's task status:

| Programmer | Task | Done (ideal days) | To Do (ideal days) |
|-----------|------|------------------|-------------------|
| [Name] | [Task description] | [X] | [Y] |
| [Name] | [Task description] | [X] | [Y] |
| **Total** | | | **[Sum to do]** |

**Warning threshold:** If total remaining ideal days exceeds available calendar days for the team, you have a problem that needs addressing.

### When a Programmer Falls Behind

1. Check if another programmer has capacity and can absorb the task.
2. If not, raise it at the stand-up meeting — informal juggling often resolves it.
3. If still unresolvable, go to the customer: report which stories are at risk, ask them to defer or split stories.

The sooner you surface the problem to the customer, the more options they have.

### Overtime Rule

No one works overtime two consecutive weeks. One or two days of crunch is acceptable; chronic overtime is not. After crunch, expect reduced output — factor it in.

### When a Programmer Has Extra Time

1. First: help someone else with their tasks.
2. If no one needs help: ask the customer to bring forward a story or part of a story.
3. If programmer has had a heavy load recently: let them take a break or experiment with technology.

### When Is the Iteration Done?

The iteration ends on the date it was set to end. No exceptions. Stories not done are deferred to the next iteration planning meeting.

---

## Stand-up Meeting

### Format

- Everyone stands in a circle (standing keeps it short).
- Go around in order, each person speaks briefly.
- Each person answers: "What did I do yesterday? What am I doing today? Any blockers?"

### Rules

| Rule | Why |
|------|-----|
| Same time every day | Predictability; people plan around it |
| Earlier in the day is better | Problems surface with time to address them |
| Purpose is to communicate problems, not solve them | Prevents derailing into technical discussions |
| When a discussion starts, redirect it | "You two should talk about that separately this morning." |
| Maximum 15 minutes | If it runs longer, it's not a stand-up |

---

## Visible Graphs Framework

### Process for Measurement

1. Smell a problem (intuition).
2. Devise a measurement.
3. Display the measurement visibly in the team's area.
4. If the problem doesn't go away, return to step 2.

Display graphs on the wall in the team's workspace, not just on a website. Physical visibility changes behavior.

### Recommended Graphs

| Graph | What It Shows | When to Use It |
|-------|--------------|----------------|
| **Acceptance Tests Defined vs. Passing** | Are we writing and satisfying tests at the right rate? | Always |
| **Production Code vs. Test Code Bulk** | Is test coverage keeping up with code? | Always |
| **Integrations per Day** | How frequently are pairs integrating? | When integration is painful |
| **Bug Density** | How many defects per unit of code or time? | When defects are disrupting development |
| **Story Progress** | How many stories done vs. planned per iteration? | Always |
| **System Performance** | Is the system getting slower over iterations? | When performance matters |
| **Programming Hours vs. Office Hours** | What fraction of time is actually spent programming? | When velocity is mysteriously low |

**Key principle:** When a graph has done its job — when the problem is solved — drop it. Too many graphs dulls the signal.

---

## Dealing with Bugs

### Decision Framework: Bug vs. Feature

Bugs are not automatically fixed. The customer decides whether to fix a bug or add a feature — it's a business decision. The only exception: safety-critical bugs, which programmers have a professional obligation to fix.

### Bug Processing Workflow

| Bug Type | Process |
|----------|---------|
| **Critical (must fix now)** | Programmers estimate fix; customer sets priority; customer explicitly trades off which story in the current plan takes the hit |
| **Non-critical, estimate > 1 ideal day** | Treat as a story; customer schedules it like any other story; usually batch several small bugs into a week's worth of work |
| **Non-critical, estimate < 1 ideal day** | Log on a card; mark as "small" |
| **Non-critical, unknown effort** | Log on a card; mark as "unknown" |

### Just Before Iteration Planning

Customer reviews the backlog of small and unknown bugs. Customer decides how much ideal time developers should spend on them. "Squash little bugs" becomes a story in the iteration planning meeting.

### Production Support Team (Optional)

If bug volume is high enough to disrupt development:
- 2–4 programmers volunteer for a production support rotation.
- Each programmer spends 2 iterations on support, then rotates back to development.
- Always have at least one person in their first iteration and one in their second on support.

Caution: this creates overhead the customer may not fully account for in the tradeoff.

---

## Team Change Management

### Adding New Team Members

| Action | Guidance |
|--------|---------|
| Give 1–2 orientation iterations | New members pair with experienced members, read code and tests, talk to customers |
| Adjust velocity? | Not necessarily. Yesterday's Weather will adjust automatically within a few iterations. |
| If velocity drops sharply after adding people | Declare a "Lost Iteration"; do not use that iteration's numbers for planning; plan next iteration based on the iteration before |

### Removing Team Members

Reduce next iteration commitment by the proportion of team lost. (5-person team loses 1 person = reduce by 20%.) Yesterday's Weather recalibrates quickly.

### Splitting the Team

For scaling to 30–40 people:
1. Complete first release with a team of ~10.
2. Split into 2 teams of 5; each gets its own customer and story stream.
3. Each team's initial velocity = half of the whole team's previous velocity.
4. Yesterday's Weather adjusts for cross-team overhead automatically.
5. Repeat: each team grows to 10, split again.

---

## Red Flags: Warning Signs and Responses

| Warning Sign | Root Cause | Response |
|-------------|------------|----------|
| **Missing estimates every iteration** | Overcommitting; falling behind on testing/refactoring; guilt-driven estimate cutting | Follow Yesterday's Weather strictly. Slow down. Catch up on testing and refactoring before adding features. |
| **Customer won't make decisions** | Wrong customer; customer afraid to be wrong; project doesn't have real business backing | Find out why. Reassure customer that decisions can change next iteration. If customer won't engage, the project may need to stop. |
| **Defect reports disrupting development** | Insufficient testing; design problems | Stop. Have a pair audit every defect to find what test should have caught it. Report back to team. Slow down and fix. |
| **Not going end-to-end** | Testing only in comfortable environments, not real ones | Force testing in production-like conditions. Every untested corner is full of bugs. |
| **Failing builds at deployment** | Integration environment differs from production | Make integration environment match production more closely. |
| **Customer flits between stories, never finishing** | No release structure; lack of strategic focus | Insist on 3–4 month release plans. Have customer present plans to management. Use upper management to enforce focus. |

---

## Business Contracts

### The Four-Variable Problem in Contracts

Traditional fixed-scope contracts fix scope, time, and cost — leaving only quality as the absorbing variable. This is why quality degrades under pressure. The contract structure creates adversarial interests.

### XP-Compatible Contract Patterns

| Contract Type | XP Adaptation |
|--------------|---------------|
| **Outsourcing** | Fixed team size and time period; scope negotiated every iteration. Example: "8 programmers for 2 months at $320K; scope set by planning game every 2 weeks." |
| **In-house** | No explicit contract; arbitrator is "the big boss." Key risk: multiple customers with conflicting priorities. Resolve by giving each customer a budget of ideal weeks. |
| **Shrink-wrap** | Product manager speaks for all customers with one voice. Product manager merges input from sales, marketing, support, and customers and presents unified priorities to development. |

### Multi-Customer Budget Allocation

When multiple internal customers compete for development time:
1. Measure team velocity (e.g., 8 ideal weeks per iteration).
2. Divide budget among customers based on business priority (e.g., trading floor gets 3, back office gets 3, shared gets 2).
3. Each customer must attend every planning meeting and be available for questions.
4. Each customer uses their budget independently within the planning game.

---

## Process Improvement Cycle

XP process improvement is empirical, not prescriptive.

### The Method

1. Start by following the process by the book for 2–3 iterations.
2. Identify problems with your process.
3. Run one experiment per iteration to address a specific problem.
4. Measure results.
5. Keep what works; discard what doesn't.
6. Spend an hour at the end of each iteration reviewing past experiments and brainstorming new ones.

### Example Experiments

| Problem | Experiment |
|---------|-----------|
| Missing estimates every iteration | Switch to 1-week iterations for a month |
| Customer doesn't know what's done | Have customer check off completed tasks instead of developer |
| Technical debt accumulating invisibly | Put refactoring targets on a visible board alongside stories |
| Performance degrading | Add a system performance graph; track iteration by iteration |

The short iteration cycle makes this kind of experimentation tractable — you can run many experiments and see results quickly.

---

## Tools Guidance

XP planning philosophy strongly favors the simplest tool that works:

| Tool | Guidance |
|------|---------|
| **Index cards** | Primary planning tool. Portable, machine-independent, approachable, cheap. Encourage physical manipulation by everyone. |
| **Whiteboard** | For iteration planning task lists; visible to whole team |
| **Wall or cork board** | Display current iteration's stories and tasks; shows state at a glance |
| **Spreadsheet** | Acceptable for tracking and reporting; never let it substitute for conversation |
| **Project management software** | Avoid unless you have a specific need. The overhead usually exceeds the benefit for small/medium teams. |
| **Wiki** | Acceptable for storing stories and status; flexible; community-evolved |

**Core principle:** Communication and relationships between people are harder to maintain than data. Tools should serve communication. If the tool starts driving decisions that should come from communication, abandon the tool.

The four purposes of a plan — decide whether to proceed, coordinate within the team, gauge the impact of surprises, set priorities — require almost no computation. Arithmetic in your head and notes on cards are sufficient.

---

## Quick Reference: Who Does What

| Activity | Customer | Programmers | Tracker |
|----------|----------|-------------|---------|
| Write stories | Yes (primary) | Can suggest | — |
| Estimate stories | No | Yes | — |
| Set story priority | Yes | No | — |
| Choose iteration stories | Yes | Warn on risk | — |
| Break stories into tasks | No | Yes | — |
| Sign up for tasks | No | Yes (voluntarily) | — |
| Estimate tasks | No | Yes (self-estimate) | — |
| Track task progress | No | Self-report | Ask twice weekly |
| Decide when story is done | Yes | No | — |
| Defer stories mid-iteration | Yes (decides) | No (surface the need) | — |
| Decide to fix a bug | Yes | No | — |
| Estimate a bug fix | No | Yes | — |
| Set dates | Yes | No | — |
| Demo completed features | Yes (preferred) | Can do | — |
