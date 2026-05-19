---
name: impact-analysis
description: >
  Analyse the blast radius of a proposed code change. Use this skill when asked to
  identify affected files, build a dependency graph, classify breaking vs non-breaking
  impact, or generate an ordered change plan for a symbol rename, schema change,
  API contract modification, or enum extension.
---

## Impact Analysis Workflow

This skill guides the research and plan phases of the HVE (High-Value Engineering)
core for code change impact analysis.

---

### Phase 1 — Identify the change point

Before doing any search, precisely define:
- **What is changing?** (function signature, column name, enum value, interface, schema field)
- **Where is it defined?** (file + line)
- **What is the change?** (rename, type change, removal, addition, constraint change)

Document this as:
```
Change: [symbol/entity]
Location: [file:line]
Type: [rename | type-change | removal | addition | extension]
Before: [current definition]
After:  [proposed definition]
```

---

### Phase 2 — Build the dependency graph

Work top-down through the call stack, searching for all references:

1. **Direct callers / consumers** — grep for exact symbol name across the codebase
2. **Implementors** — if the symbol is an interface/abstract method, find all implementations
3. **Data flows** — if a schema column or config key, trace all read and write paths
4. **Test references** — search test files separately (they often use the symbol differently)
5. **Documentation and notebooks** — search `.md`, `.ipynb`, and config files

For each reference found, record:
- File path
- Line number
- Usage type: `definition | call-site | test | import | doc | config`
- Tier: classify by architectural layer (e.g. `public-api | orchestrator | implementation | test | notebook`)

**Do not stop at direct references.** For renames and type changes, check transitive
consumers — files that import from files that use the symbol.

---

### Phase 3 — Classify impact

For each affected location, classify:

| Classification | Description |
|---|---|
| **Breaking / Direct** | Must change for the codebase to compile or run |
| **Breaking / Transitive** | Downstream of a breaking change — may fail silently |
| **Silent failure risk** | Code will run but produce wrong results (e.g. wrong date offset, stale column name used in a query) |
| **Non-breaking** | Documentation, comments, optional config — can be updated later |

Flag **silent failure risks** explicitly — these are the highest-value findings because
automated tests often miss them. Look for:
- Hard-coded string literals that mirror the old name
- Date/time arithmetic that depends on the old frequency or granularity
- Fallback/default values that embed the old assumption

---

### Phase 4 — Generate the change plan

Produce an ordered list of changes. Sequence rules:
1. **Leaf nodes first** — change the lowest-level consumers before higher-level ones
2. **Tests before callers** — update test helpers/fixtures before the production code that calls them, so tests fail clearly rather than silently pass
3. **Breaking changes before non-breaking** — get the system compiling before polishing docs
4. **Validate at each tier** — specify what to run to confirm each tier is correct before moving to the next

Format each step as:
```
Step N — [file or group]
  Reason: [why this file is affected and in what way]
  Change: [what specifically to do]
  Validate: [how to confirm this step is correct]
```

---

### Example scenarios in this repo

**Scenario 1 — Parameter rename (`group_id` → `series_id`)**
Blast radius: 5 architectural tiers, 80+ locations.
Start by grepping for `group_id` across the fixture codebase, then classify by tier.

**Scenario 2 — Enum extension (adding 15-minute frequency)**
Blast radius: 7 subsystems.
Silent failure risk in date-offset logic — grep alone won't find this; read the
date arithmetic code in each subsystem's frequency-handling path.
