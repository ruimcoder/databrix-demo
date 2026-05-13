# Scenario 02 — Enum Extension: Adding 15-Minute Forecast Frequency

## What This Demo Shows

A customer team wants to add intraday forecasting support for their IoT / utilities data.  
The request: add `freq="15T"` (15-minute intervals) as a new supported frequency.

From the outside this looks like a **one-line enum change**.  
The research phase reveals it requires **coordinated changes across 7 distinct subsystems** before a single forecast can run.

This is the ideal demo for the **plan phase**: showing that the AI doesn't just list files — it sequences the changes and identifies the **hidden dependencies** that would cause silent failures.

---

## The Change

```python
# mmf_sa/data_quality_checks.py — BEFORE
class SupportedFrequencies(Enum):
    HOURLY = "H"
    DAILY  = "D"
    WEEKLY = "W"
    MONTHLY = "M"

# AFTER
class SupportedFrequencies(Enum):
    FIFTEEN_MINUTES = "15T"   # ← new
    HOURLY  = "H"
    DAILY   = "D"
    WEEKLY  = "W"
    MONTHLY = "M"
```

---

## Blast Radius Map

### Subsystem 1 — Frequency Validation Gates (fail-fast, user-facing)
| File | Location | Impact |
|------|----------|--------|
| `mmf_sa/__init__.py` | `supported_freq = {"H","D","W","M"}` line ~112 | `"15T"` rejected before any model runs |
| `mmf_sa/data_quality_checks.py` | Config validation block | Validation rejects unknown freq |

### Subsystem 2 — Configuration Loader (no config = no defaults)
| File | Location | Impact |
|------|----------|--------|
| `mmf_sa/__init__.py` | `if freq == "H": ... elif freq == "D":...` block | No branch for `"15T"` → falls through, wrong defaults loaded |
| `mmf_sa/forecasting_conf_15min.yaml` | **Does not exist yet** | Must be created with appropriate horizon/backtest defaults |

### Subsystem 3 — Date Offset Arithmetic (wrong forecasts, no error)
| File | Location | Impact |
|------|----------|--------|
| `mmf_sa/models/abstract_model.py` | `self.one_ts_offset` conditional chain | Falls to `None` → all date arithmetic silently wrong |
| `mmf_sa/data_quality_checks.py` | `DateOffsetUtility.get_backtest_offset()` | Missing map entry → backtest window calculated incorrectly |
| `mmf_sa/Forecaster.py` | Backtest stride/offset logic | Uses wrong offsets silently |

> ⚠️ **This is the most dangerous tier** — no exception is raised, forecasts are computed with wrong time windows.

### Subsystem 4 — Model Pipeline Implementations (7 pipelines)
| File | Impact |
|------|--------|
| `mmf_sa/models/statsforecast/StatsFcForecastingPipeline.py` | Freq string passed to underlying statsforecast library — needs validation |
| `mmf_sa/models/neuralforecast/NeuralForecastPipeline.py` | NeuralForecast freq parameter mapping |
| `mmf_sa/models/chronosforecast/ChronosPipeline.py` | Tokenisation window depends on freq |
| `mmf_sa/models/timesfmforecast/TimesFMPipeline.py` | Context length scaled by freq |
| `mmf_sa/models/sktime/SKTimeForecastingPipeline.py` | SKTime freq string format differs |

### Subsystem 5 — Exception Messages (user-experience)
| File | Impact |
|------|--------|
| `mmf_sa/exceptions.py` | Error messages referencing supported frequencies need updating |

### Subsystem 6 — Tests
| File | Impact |
|------|--------|
| `tests/unit/test_data_quality_checks.py` | Add 15T to valid freq tests; ensure invalid freq tests still pass |
| `tests/unit/test_pipelines.py` | Add 15T end-to-end backtest fixture |
| New: `tests/unit/test_15min_frequency.py` | New test file needed |

### Subsystem 7 — Documentation & Skills
| File | Impact |
|------|--------|
| `skills/databricks-skills/many-model-forecasting/SKILL.md` | Lists supported frequencies |
| `mmf_sa/README.md` | Frequency table |
| `examples/` | No 15-min example notebook exists |

---

## Demo Script

### Step 1 — Frame the ask
```
"A customer wants to add 15-minute forecast support. 
The enum is one line. How hard can it be?"
```

### Step 2 — Research phase
Ask Copilot:
> *If I add `FIFTEEN_MINUTES = "15T"` to the `SupportedFrequencies` enum in `data_quality_checks.py`, what else needs to change for 15-minute forecasting to actually work end-to-end? Include silent failures, not just exceptions.*

**Key demo moment**: Copilot surfaces Subsystem 3 — the silent wrong-offset bug. This is the kind of thing no grep or static search finds. It requires understanding the *semantics* of the code.

### Step 3 — Plan phase
Ask Copilot:
> *Give me an ordered implementation plan. Flag which changes, if skipped, cause silent data corruption versus hard failures.*

Expected plan order:
1. Create `forecasting_conf_15min.yaml` (unblocks everything downstream)
2. Add freq to `supported_freq` set in `__init__.py`
3. Add `elif freq == "15T"` config loader branch
4. Fix `DateOffsetUtility` (prevents silent wrong-offset bug)
5. Fix `abstract_model.py` `one_ts_offset` chain
6. Update each model pipeline
7. Add tests
8. Update docs/skills

### Step 4 — The contrast moment
> "A developer who just adds the enum value and submits a PR would pass linting and even some tests — but ship silently wrong forecasts to production. The research phase catches this in seconds."

---

## Key Talking Points

- **Silent failures > loud failures**: The most dangerous impact (wrong date offsets) raises no exception. Only semantic analysis catches it.
- **Ordered planning matters**: If you fix the model pipelines before creating the YAML config, tests still fail. Sequence is part of the plan.
- **Blast radius is non-obvious**: 1 enum value → 7 subsystems → 1 new file needed. No developer memorises this.
