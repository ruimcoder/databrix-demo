# Scenario 01 — Parameter Rename: `group_id` → `series_id`

## What This Demo Shows

A customer wants to standardise their time-series column naming convention across all pipelines.  
They rename the ubiquitous `group_id` parameter to `series_id`.

This is a **single conceptual change** — one field name — but it has a blast radius spanning **80+ locations** across configuration, orchestration, every model implementation, tests, and example notebooks.

The demo shows how Copilot performs the **research phase**: mapping the full impact *before* a single edit is made.

---

## The Change

| Before | After |
|--------|-------|
| `params["group_id"]` | `params["series_id"]` |
| `self.conf["group_id"]` | `self.conf["series_id"]` |
| `group_id` in YAML configs | `series_id` in YAML configs |

---

## Blast Radius Map

### Tier 1 — Public API (breaking change for all callers)
| File | Location | Why affected |
|------|----------|--------------|
| `mmf_sa/__init__.py` | `run_forecast()` signature | Exposes `group_id` as a named parameter to end users |
| All 4 YAML frequency configs | `group_id:` key | Config schema definition |

### Tier 2 — Orchestration Core
| File | # Occurrences | Why affected |
|------|--------------|--------------|
| `mmf_sa/Forecaster.py` | ~20 | DataFrame groupBy, filter, schema operations |
| `mmf_sa/data_quality_checks.py` | ~8 | Column validation, ExternalRegressorValidator |

### Tier 3 — All Model Implementations (10 pipelines)
| File | Why affected |
|------|--------------|
| `mmf_sa/models/abstract_model.py` | `backtest()` uses `self.params["group_id"]` |
| `mmf_sa/models/statsforecast/StatsFcForecastingPipeline.py` | `self.params.group_id` (20+ classes) |
| `mmf_sa/models/neuralforecast/NeuralForecastPipeline.py` | Same pattern |
| `mmf_sa/models/chronosforecast/ChronosPipeline.py` | Same pattern |
| `mmf_sa/models/timesfmforecast/TimesFMPipeline.py` | Same pattern |
| `mmf_sa/models/sktime/SKTimeForecastingPipeline.py` | Same pattern |

### Tier 4 — Tests (break immediately)
| File | Why affected |
|------|--------------|
| `tests/unit/test_pipelines.py` | Passes `group_id` in fixture config |
| `tests/unit/test_data_quality_checks.py` | DQC test configs reference `group_id` |
| `tests/unit/test_exogenous_regressors_pipeline.py` | Same |

### Tier 5 — Examples & Skills (documentation drift)
- All 7 example notebooks in `examples/`
- 6 skill markdown files in `skills/databricks-skills/`

---

## Demo Script

### Step 1 — Establish the change point
```
"We want to rename `group_id` to `series_id`. 
Let's ask Copilot to map the full impact before we touch anything."
```

### Step 2 — Research phase (Copilot maps blast radius)
Ask Copilot:
> *Analyse the impact of renaming the `group_id` parameter to `series_id` across the entire mmf_sa codebase. Show me every file affected, categorised by blast radius tier, and explain why each one is affected.*

Expected output: Copilot surfaces all 5 tiers above with file paths, line numbers, and reasoning.

### Step 3 — Plan phase (Copilot generates ordered change plan)
Ask Copilot:
> *Generate an ordered implementation plan for this rename. What do we change first, and what do we validate at each step to avoid breaking the pipeline?*

Expected output: Sequenced plan — YAML configs → `__init__.py` → `Forecaster.py` → `abstract_model.py` → model implementations → tests → examples.

### Step 4 — Show the "without AI" contrast
Run the grep manually to show raw numbers:
```bash
grep -r "group_id" many-model-forecasting/mmf_sa --include="*.py" | wc -l
grep -r "group_id" many-model-forecasting/examples --include="*.ipynb" | wc -l
grep -r "group_id" many-model-forecasting/tests --include="*.py" | wc -l
```
> "Without the research phase, a developer would typically discover each of these breaks one by one — during code review or at runtime."

---

## Key Talking Points

- **Breaking change classification**: The `run_forecast()` signature change is a **public API break** — any customer notebook calling `run_forecast(group_id=...)` breaks silently if not caught.
- **Cross-layer blast radius**: The same string key propagates from YAML → Python dict → DataFrame column name → Spark operation. Each layer requires a different type of fix.
- **Test coverage gap**: Tests only cover 3 of the 10 model pipelines for this parameter — Copilot can surface that gap too.
