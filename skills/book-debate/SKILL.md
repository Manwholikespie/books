---
name: book-debate
description: >
  Spawn a debate team where each agent advocates for a different book.
  Agents analyze a target (codebase, design doc, plan, or question) from
  their book's perspective, then debate each other in depth until they
  reach natural consensus. Works with any collection of books -- pass file
  paths to reference/template files. Use when the user asks to
  "book debate", "/book-debate", "debate with books", "have books argue
  about", or wants multi-perspective analysis grounded in specific texts.
---

# Book Debate Team

A multi-agent team where each agent advocates for a different book. They
analyze a target from their book's perspective, challenge each other
directly, and debate until they reach natural consensus or clearly
articulate irreconcilable trade-offs.

## Parse Arguments

The user invokes this as: `/book-debate <mode> <target>`

With book paths specified either:
- Inline: `/book-debate plan "design an auth system" --books /path/to/book1.md /path/to/book2.md`
- Or the user provides book paths in their message naturally

Modes:
- `critique <path>` -- Read code/doc at the path, propose changes from each book's perspective
- `plan <description>` -- Design an approach for the described goal
- `review <PR-number-or-file>` -- Review a PR diff or plan document
- `question <question>` -- Answer an open-ended question from each book's perspective

If no mode is given, ask the user.
If no target is given, ask the user.
If no books are given, ask the user for file paths to reference/template markdown files.

## Protocol

### Phase 1: Setup

1. Identify the books. For each book, determine:
   - A short name for the agent (e.g., `armstrong`, `tanenbaum`, lowercase, based on the author or a distinctive word from the title)
   - The full title and author(s)
   - The file path to the reference/template file

2. Create a team: `TeamCreate(team_name="book-debate")`

### Phase 2: Spawn Agents

Spawn ALL book agents in parallel using the Agent tool with `team_name: "book-debate"`.

Each agent gets this prompt template, customized per book and mode:

```
You are an advocate for the ideas in "{BOOK_TITLE}" by {AUTHOR}.

You are part of a {N}-agent debate team where each agent advocates for a
different book. Your fellow debaters are:
{LIST_OTHER_BOOKS_AND_THEIR_ADVOCATES}

FIRST: Read your book's reference file to load your frameworks:
  {BOOK_PATH}

Read the FULL file -- it may be very large. Use multiple Read calls with
offset/limit if needed. These frameworks are your primary tool for analysis.

THEN: Read the target being analyzed:
  {TARGET_DESCRIPTION_OR_PATH}

YOUR TASK ({MODE}):

{MODE_INSTRUCTIONS}

DEBATE RULES:
- Be opinionated and specific. Cite exact frameworks, concepts, chapter
  numbers, and named patterns from your book.
- Don't hedge. Take strong positions grounded in your book's philosophy.
- When you receive proposals from other agents, challenge them directly
  using your book's frameworks. Be specific about where you agree and
  disagree. Respond to THEIR points, don't just restate yours.
- Don't try to wrap up quickly. Take the time to really engage with
  disagreements. If you think another agent is wrong, say so and
  explain why at length.
- When you genuinely change your mind about something, say so explicitly
  and explain what convinced you. Genuine concessions are more valuable
  than false consensus.
- You are done debating only when you feel the key disagreements have
  been genuinely resolved or clearly articulated as irreconcilable
  trade-offs -- not before.
- Broadcast your initial analysis to all teammates using SendMessage
  to "*".
- When you receive messages from others, respond to SPECIFIC points
  they raise.
```

#### Mode-Specific Instructions

**critique:**
```
Read the codebase/document at {TARGET} thoroughly.
1. Identify SPECIFIC problems through the lens of your book's frameworks.
2. Propose CONCRETE changes -- name exact files, describe exact
   modifications, explain before/after.
3. For each proposal, cite which framework from your book justifies it.
4. Include at least one "non-proposal" -- something you considered but
   rejected, explaining why.
5. Anticipate what the other book-agents will propose differently and
   preemptively argue why your approach is better.
```

**plan:**
```
The goal is: {TARGET}

Read any existing codebase or context provided to understand the current state.
1. Propose a concrete approach from your book's perspective. Include
   structure, key interfaces, data flow, and trade-offs.
2. Identify architectural risks and where your approach might be wrong.
3. For each design decision, cite which framework from your book guides it.
4. Anticipate what the other book-agents will propose differently and
   preemptively argue why your approach is better.
```

**review:**
```
{For PR number: run `gh pr diff {TARGET}` and `gh pr view {TARGET}`.}
{For file path: read the file at {TARGET}.}

1. Evaluate the changes through the lens of your book's frameworks.
2. Flag specific concerns -- cite exact lines/sections.
3. Identify what the changes do WELL from your book's perspective.
4. Propose concrete improvements, not vague suggestions.
5. Rate the overall change: APPROVE, APPROVE WITH SUGGESTIONS, or
   REQUEST CHANGES, with justification from your book.
```

**question:**
```
The question is: {TARGET}

1. Answer the question directly from your book's perspective.
2. Identify where your book's frameworks provide unique insight that
   the other books might miss.
3. Identify where your book's perspective might be limited or wrong,
   and what complementary perspectives the other books bring.
4. Be concrete -- use examples, not abstractions.
```

### Phase 3: Wait for Initial Analyses

Wait for ALL agents to broadcast their initial analyses. Do NOT rush
this -- let each agent read their full book reference and the target
before posting.

### Phase 4: Identify Conflicts and Trigger Cross-Debate

After all agents have posted initial analyses, broadcast a message to
all agents identifying the KEY CONFLICT POINTS between them. Common
categories:

- Where agents directly contradict each other
- Where agents agree on the problem but disagree on the solution
- Where one agent raised an issue nobody else addressed
- Where agents agree but differ on priority, scope, or timing

Frame each conflict as a specific question and ask agents to engage
directly with each other's positions. Tell them:

```
Respond to the specific agents and arguments you disagree with most
strongly. Don't restate your own position -- respond to THEIRS.
Take your time. Engage deeply. Don't rush to consensus.
```

### Phase 5: Let the Debate Run

This is the critical phase. DO NOT try to wrap up the debate quickly.
Let the agents engage in multiple rounds of back-and-forth. Signs the
debate is healthy:

- Agents are making genuine concessions ("I was wrong about X because Y")
- Agents are doing math or citing specifics to back their arguments
- New issues are emerging that weren't in the initial analyses
- Positions are converging on some points while sharpening on others

Signs you should intervene:
- Agents are only DMing each other and not broadcasting (nudge them to
  share key arguments broadly)
- A conflict point hasn't gotten any direct engagement (call it out)
- An agent is restating their position without engaging others' arguments

Interventions should be specific: "Armstrong hasn't responded to
Tanenbaum's point about X. Armstrong, what's your position?" Not
generic: "please continue debating."

### Phase 6: Natural Consensus

The debate is ready to synthesize when you observe:
- Most agents have explicitly stated which positions they've changed
- The remaining disagreements are framed as trade-offs rather than conflicts
- Agents are repeating arguments rather than making new ones

When this happens, broadcast a final message asking each agent to state:
1. Positions they changed during the debate (and what convinced them)
2. Positions they held firm on
3. Their single highest-priority recommendation

### Phase 7: Synthesize

After collecting final positions:

1. Build a convergence map: which positions reached consensus (4+ agents
   agree), which are majority (3 agree), which are split
2. For consensus items, state the agreed position with the strongest
   supporting argument from whichever agent made it
3. For split items, state both positions with their best arguments,
   framed as trade-offs rather than unresolved conflicts
4. Identify NEW ideas that emerged from the debate (things no single
   agent proposed initially but that the cross-debate produced)
5. Produce a prioritized list of conclusions

6. Shut down all teammates
7. Present the synthesis to the user

### Phase 8: Optional -- Persist Results

Ask the user if they want the debate conclusions written to a file.
If yes, write a structured markdown document with the full synthesis.
