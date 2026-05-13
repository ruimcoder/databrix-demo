# Copilot Instructions — Databrix Demo

## Project Purpose

This is a **customer demo project** that showcases the **research and plan phases of the HVE (High-Value Engineering) core**, focusing on **impact analysis of code changes**. The goal is to demonstrate how AI-assisted tooling can understand the blast radius of a change before it is made — surfacing affected files, dependencies, tests, and services.

## Demo Scope

The key scenarios to highlight are:

1. **Research phase** — given a proposed change (e.g., a function signature, a schema column, an API contract), identify all code paths, callers, dependents, and data flows that would be affected.
2. **Plan phase** — translate the impact analysis into an ordered, actionable change plan: what to modify, in what sequence, and what to validate at each step.

Demo sessions should be self-contained and runnable without external dependencies where possible, so customers can follow along or reproduce the scenarios.

## Conventions (establish as the project grows)

- Keep demo scenarios in a top-level `scenarios/` or `demos/` directory, one subdirectory per scenario.
- Each scenario should include a `README.md` explaining the before/after state and what the demo is showing.
- Synthetic codebases used as demo targets live under `fixtures/` and should be realistic enough to be credible but simple enough to be understood in minutes.
- Avoid real customer code or proprietary data in fixtures.

## Impact Analysis Patterns

When building or demonstrating impact analysis, the typical workflow is:

1. **Identify the change point** — the specific symbol, schema element, or contract being modified.
2. **Build a dependency graph** — callers, implementors, consumers, downstream data flows.
3. **Classify impact** — breaking vs. non-breaking, direct vs. transitive.
4. **Generate the plan** — ordered list of changes with rationale and validation steps.

## Working with Copilot in This Repo

- When asked to analyse the impact of a change, start by mapping all references to the target symbol/entity before suggesting edits.
- When generating a plan, produce it as a structured list with explicit sequencing and dependencies between steps.
- Prefer showing the reasoning (why a file is affected) alongside the list of affected files.
