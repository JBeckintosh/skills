# CONTEXT.md Format

## Structure

```md
# Design Tree for {system or product}

Change
├── 1. Overview
│   ├── Change title
│   ├── Author and date
│   └── Status (Draft / Review / Approved)
│
├── 2. Why
│   ├── Problem or opportunity
│   ├── Affected users / stakeholders
│   ├── Business justification
│   └── Success metrics
│
├── 3. What
│   ├── Feature or behaviour description (user-facing language)
│   ├── User stories
│   ├── Screens and surfaces affected
│   └── Out of scope
│
├── 4. How
│   ├── User journey (step by step)
│   ├── Key design and product decisions
│   ├── Edge cases and failure states
│   └── Constraints and assumptions
│
├── 5. Dependencies & Risks
│   ├── Internal dependencies (teams, systems)
│   ├── External dependencies (third parties, APIs)
│   └── Known risks and mitigations
│
└── 6. Done
    ├── Repository changes (components, APIs, data)
    ├── Acceptance criteria
    └── Out-of-scope for this release (future considerations)

```

## Rules

- **Be opinionated.** When multiple words exist for the same concept, pick the best one and stick with it.
- **Keep definitions tight.** One or two sentences max. Define what it IS, not what it does.
- **Only include terms specific to this project's context.** General programming concepts (timeouts, error types, utility patterns) don't belong even if the project uses them extensively. Before adding a term, ask: is this a concept unique to this context, or a general programming concept? Only the former belongs.
- **Group terms under subheadings** when natural clusters emerge. If all terms belong to a single cohesive area, a flat list is fine.