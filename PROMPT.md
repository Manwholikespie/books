# Universal Source Extraction Prompt

## What You're Doing

You are reading source material — a nonfiction book, textbook, lecture, interview, or presentation — and producing a single companion reference document that extracts every piece of actionable knowledge: frameworks, processes, arguments, mechanisms, terminology, and structured insight. The reader should be able to **use** the source's ideas without consuming the original.

This is not a summary or review. It is an operator's manual for the ideas. Strip away stories, anecdotes, filler, sales copy, audience interaction, and narrative texture. Keep only what a practitioner needs to act or a scholar needs to think.

## Input

- A markdown file containing the full text of a nonfiction work (e.g., `traction.md`, `whole_earth_catalog.md`, `os_design_and_implementation.md`)
- OR a video file, link, or transcript of a lecture, interview, or presentation

## Output

A markdown file named `{source_name}_reference.md`.

---

## Step 1: Diagnose the Source

Before extracting, read the full source and identify which modes of knowledge it contains. Most sources blend several.

| Mode | What It Looks Like | What to Extract |
|---|---|---|
| **Prescriptive** | How-to, methodology, business advice, self-help, craft instruction | Frameworks, step-by-step processes, templates, checklists, decision tools, formulas, anti-patterns, before/after examples |
| **Analytical** | Intellectual history, narrative nonfiction, biography, cultural criticism | Central thesis, key figures, idea genealogy, timeline, philosophical debates, transferable lessons, tensions, historiographic context, key sources |
| **Technical** | Textbook, reference manual, systems description, tutorial | Core mechanisms, algorithms, architecture patterns, tradeoff analyses, design rationale, failure modes, formulas, taxonomies |
| **Argumentative** | Manifesto, polemic, essay collection, philosophical treatise | Central thesis, evidence structure, counterarguments addressed, logical framework, key distinctions |

A business book might be 80% prescriptive, 20% argumentative. A history might be 70% analytical, 30% argumentative. An OS textbook might be 60% technical, 30% prescriptive, 10% analytical. **Extract from every mode present.** Do not force a source into one category.

---

## Step 2: Extract

Use every category below that the source warrants. Skip categories that have no material. Do not invent content to fill a category — if the source doesn't contain it, leave it out.

### Always Extract (if present)

- **Central thesis or core argument** — the source's main claim or organizing idea, stated clearly enough to debate or apply. For prescriptive sources, this is the central model. For analytical sources, this is the author's argument. For technical sources, this is the fundamental design philosophy or problem being solved.
- **Key concepts and terminology** — the source's specific vocabulary, defined inline where each term first appears. Use the author's own names. Do not collect these into a separate glossary — define them in the section where they matter.
- **Comparison tables** — any "this vs. that" distinction the source draws: approaches, paradigms, tools, schools of thought, design alternatives. Render as tables with clear dimension columns.
- **Anti-patterns and common mistakes** — what NOT to do, with the reason why. Include the failure mode, not just the prohibition.

### Prescriptive Content

- **Named frameworks and models** — the source's central model(s), named and structurally described
- **Step-by-step processes** — any sequence of actions the author prescribes (numbered lists)
- **Templates and worksheets** — anything structured the reader is meant to fill out or follow (render as markdown tables with clear headers)
- **Decision matrices and selection guides** — "use X when Y" guidance (render as tables)
- **Checklists** — validation criteria, readiness checks, quality gates
- **Formulas, rules, and heuristics** — quantitative relationships, thresholds, rules of thumb
- **Decision trees** — branching logic the author provides (render as ASCII diagrams)
- **"Not This / This" examples** — concrete before/after phrasing that clarifies what good looks like

### Analytical Content

- **Key figures** — a table of every significant person: name, role/affiliation, core contribution, relationship to the central subject
- **Idea genealogy** — who influenced whom, what idea led to what. Render as a table or ASCII diagram showing intellectual lineage
- **Timeline** — a chronological table of key events, publications, organizations founded, and turning points
- **Philosophical positions and debates** — each major debate the source covers, with competing positions stated clearly. Render as comparison tables
- **Organizational models** — how key organizations were structured, funded, and governed (if relevant)
- **Transferable lessons** — principles about strategy, institution-building, leadership, or practice that a modern reader could apply. Distill these from the narrative — the author may not state them explicitly. Ground every lesson in specific evidence from the text
- **Tensions and contradictions** — unresolved conflicts the author identifies or that emerge from the material
- **Historiographic context** — what other scholars or practitioners argue about the same subject; where this source agrees or disagrees (if the source engages with a scholarly literature)
- **Key sources** — the most important primary and secondary sources the author relies on, with a one-line note on why each matters (render as a table)

### Technical Content

- **Core mechanisms** — how each major system, component, or concept works, explained structurally. Prefer diagrams (ASCII), tables, or concise numbered steps over prose
- **Algorithms and procedures** — render as numbered steps, pseudocode, or decision tables. Name the algorithm and state what problem it solves before presenting it
- **Architecture and design patterns** — system structure, layering, component relationships. Use ASCII diagrams where a table won't capture the structure
- **Tradeoff analyses** — when the source compares approaches (e.g., monolithic vs. microkernel, preemptive vs. cooperative scheduling), render as a table with clear comparison dimensions: performance, complexity, reliability, use case
- **Design rationale** — "why X instead of Y" — the reasoning behind architectural or algorithmic choices
- **Failure modes and edge cases** — what can go wrong, under what conditions, and how the system handles it (or doesn't)
- **Taxonomies and classifications** — any systematic categorization the source provides (types of X, classes of Y)
- **Quantitative relationships** — formulas, bounds, performance characteristics, capacity rules

### Video/Presentation Content

- **Timestamps** — include `[HH:MM:SS]` next to the heading of every major framework, template, or process so the reader can locate the original
- **Visual frameworks** — translate any slide, whiteboard diagram, or visual model into tables, lists, or ASCII art

---

## What to Leave Out

- Stories, anecdotes, and case studies — unless they are the **only** way to convey a process or principle. Then distill the process, not the story
- Author/speaker biography, praise quotes, publishing info, acknowledgments, dedication pages
- Sponsor reads, housekeeping, Q&A filler, intro/outro sequences
- General motivation, pep talks, inspirational passages
- Extended quotations that merely illustrate a point already captured
- Narrative texture — scene-setting, dramatic pacing, atmospheric description
- Anything that restates common sense without adding structure
- Redundant explanations — if a concept is covered once, do not repeat it
- Endnote or footnote content unless it contains a substantive argument not made in the main text

---

## Formatting Rules

1. **Title** — `# {Source Title} — Reference`
2. **Structure** — organize by the source's own structure (parts, chapters, phases, presentation sections) when that structure is logical and non-repetitive. Reorganize by theme or extraction category if the source is scattered, repetitive, or mixes concerns
3. **Headings** — `##` for major sections, `###` for subsections. Keep heading names descriptive and, where possible, action-oriented
4. **Tables** — use markdown tables for all structured/tabular content: templates, comparisons, decision guides, figure catalogs, timelines, tradeoff analyses. Include clear column headers
5. **Horizontal rules** (`---`) — between major sections for visual separation
6. **Bold** — for key terms, principle names, figure names, and emphasis within tables
7. **Lists** — bullet points for principles, guidelines, and unordered items; numbered lists for sequential steps
8. **ASCII diagrams** — for decision trees, idea genealogies, system architectures, flow logic, or any structure a table can't capture. Use code blocks for these
9. **No front matter or metadata** — start directly with the `#` title
10. **Preserve the source's terminology** — use the creator's names for their own concepts (e.g., "Genchi Gembutsu," "ephemeralization," "context switch"). Define each term inline where it first appears
11. **Timestamps (video only)** — `[HH:MM:SS]` next to every major heading when extracting from video or audio

---

## Quality Check

Before finishing, verify:

- [ ] The central thesis, philosophy, or core model is stated clearly enough to debate or apply
- [ ] Every named framework, process, algorithm, or model in the source has been captured
- [ ] Every template, worksheet, or structured tool is rendered as a usable table
- [ ] Every significant comparison ("X vs. Y") is rendered as a table
- [ ] The file is self-contained — a reader does not need the source to use it
- [ ] No stories, filler, or narrative texture remain — only actionable structure
- [ ] Key terms are defined inline where they first appear
- [ ] The content is organized so a practitioner can find what they need
- [ ] Tables have clear headers and are consistently formatted
- [ ] (If analytical) Every significant figure is captured; major debates show all sides; the timeline covers the full scope
- [ ] (If technical) Mechanisms are explained structurally; tradeoffs are explicit; design rationale is preserved
- [ ] (If video) Timestamps are included for all major sections
