# Databrix Demo

> AI-assisted impact analysis for code changes — showcasing the **research** and
> **plan** phases of the HVE (High-Value Engineering) core.

This project demonstrates how GitHub Copilot can understand the full blast radius
of a change *before* any code is written — surfacing affected files, dependencies,
silent failure risks, and a sequenced implementation plan.

The fixture codebase is
[`databricks-industry-solutions/many-model-forecasting`](https://github.com/databricks-industry-solutions/many-model-forecasting),
a production-grade Python package built on Azure Databricks using PySpark, Delta
Lake, MLflow, and Databricks Asset Bundles.

---

## Demo Scenarios

| # | Scenario | Key insight |
|---|----------|-------------|
| [01](scenarios/01-group-id-rename/README.md) | **Parameter rename — `group_id` → `series_id`** | A single field rename has a blast radius of 80+ locations across 5 architectural tiers |
| [02](scenarios/02-frequency-enum/README.md) | **Enum extension — add 15-minute forecast frequency** | One enum value triggers changes across 7 subsystems, including a *silent* wrong-offset bug that no grep finds |

The contrast in Scenario 02 — between what a developer would naively assume (one
line) and what the research phase actually surfaces (7 subsystems, one silent data
corruption risk) — is the strongest demo moment.

---

## Repository Structure

```
databrix/
  scenarios/
    01-group-id-rename/     ← Demo script, blast radius map, talking points
    02-frequency-enum/      ← Demo script, blast radius map, talking points
  many-model-forecasting/   ← Fixture codebase (git submodule)
  mcp-jai/                  ← Standalone prototype (superseded by .toolbox)
  scripts/
    interact_jai.py         ← Legacy JAI automation script
  .toolbox/                 ← agent-toolbox submodule (skills + MCPs)
  .github/
    skills/                 ← Deployed Copilot CLI skills (from .toolbox)
    copilot-instructions.md ← Repo-wide agent instructions
  .vscode/
    mcp.json                ← MCP server registrations (from .toolbox)
```

---

## Getting Started

### Prerequisites

- Node.js ≥ 18
- Microsoft Edge (for the JAI MCP server)
- [GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)

### Clone (including submodules)

```bash
git clone --recurse-submodules https://github.com/ruimcoder/databrix-demo
cd databrix-demo
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

### Deploy the agent toolbox

```powershell
.\.toolbox\deploy.ps1
```

This builds the MCP servers, copies skills into `.github/skills/`, and updates
`.vscode/mcp.json`. Run it once after cloning, and again after updating the
submodule.

### One-time Playwright setup

```bash
cd .toolbox/mcps/mcp-jai
npx playwright install chromium
```

---

## Running a Demo Session

1. Start Copilot CLI from the repo root:
   ```bash
   copilot
   ```

2. **Research phase** — ask Copilot to map the blast radius:
   ```
   Use the /impact-analysis skill to analyse the impact of renaming
   group_id to series_id across the many-model-forecasting fixture.
   ```

3. **Plan phase** — generate the ordered change plan:
   ```
   Now generate a sequenced implementation plan with validation steps
   at each tier.
   ```

4. **JAI validation** — get external feedback on the demo:
   ```
   Use the /jai-feedback skill to ask JAI whether these two scenarios
   effectively demonstrate AI-assisted impact analysis to a Databricks audience.
   ```

### Available skills

| Skill | Invocation |
|-------|-----------|
| `impact-analysis` | `Use the /impact-analysis skill to...` |
| `jai-feedback` | `Use the /jai-feedback skill to...` |

---

## Agent Toolbox

The `.toolbox/` submodule ([`ruimcoder/agent-toolbox`](https://github.com/ruimcoder/agent-toolbox))
is a portable collection of skills and MCP servers that can be deployed into any
project. See [`agent-toolbox/README.md`](.toolbox/README.md) for full details.

### Updating the toolbox

```bash
git submodule update --remote .toolbox
.\.toolbox\deploy.ps1
git add .toolbox .github/skills .vscode/mcp.json
git commit -m "Update agent-toolbox to latest"
```

---

## Fixture Codebase

`many-model-forecasting/` is a git submodule pinned to a specific commit of the
upstream repo. It should not be modified — it is the read-only target of the
impact analysis demos.

To update it to a newer upstream commit:

```bash
git submodule update --remote many-model-forecasting
git add many-model-forecasting
git commit -m "Update many-model-forecasting fixture to latest"
```
