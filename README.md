# Intent and Evidence Project Engine

**Trace how project intent becomes authorized work.** The protocol defines operating governance and the conditions that block promotion.

[![Release](https://img.shields.io/github/v/release/zachshallbetter/intent-evidence-project-engine?label=release)](https://github.com/zachshallbetter/intent-evidence-project-engine/releases/latest) [![citation: CITATION.cff](https://img.shields.io/badge/citation-CITATION.cff-blue)](CITATION.cff) [![CI](https://github.com/zachshallbetter/intent-evidence-project-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/zachshallbetter/intent-evidence-project-engine/actions/workflows/ci.yml) <br>
[![license: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE) [![package: 0.2.2](https://img.shields.io/badge/package-0.2.2-1bb39c)](pyproject.toml)

**Identifier:** `IEPE-001`  
**Protocol version:** `0.2.0`  
**Software package release:** `0.2.2`  
**Status:** `Normative Candidate`  
**Date:** `2026-10-20`  
**Scope:** Operating governance from intent to authorized work, including promotion blockers.

## Question

How does intent become authorized work, and what blocks promotion?

## Non-goals / Refusals

- Treat evaluation as promotion. They are separate; human evidence is required before comprehension and trust claims.

---

## Overview

**IEPE** is the short name for this project.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Protocol Version](https://img.shields.io/badge/Protocol-IEPE--001%20v0.2.0-green.svg)](docs/PROTOCOL.md)
[![Python Version](https://img.shields.io/badge/Python-3.11%20%7C%203.12-blue.svg)](pyproject.toml)

**IEPE** (Intent and Evidence Project Engine) specifies and implements a project-agnostic governance workflow for intent, bounded work, evidence, and promotion decisions.

Its rules and tools are designed to make common agent-workflow failures—such as repeated blocked work, unsupported completion claims, and lost project context—more visible and bounded. The package tests establish behavior of the checked implementation; they do not establish that IEPE prevents these failures across projects.

---

## Single Agentic Adoption Command

To adopt IEPE on any new or existing project, copy and paste this single command block directly into a coding agent or assistant that can edit the repository:

```text
Adopt IEPE for this repository.
Target: ./
Pinned IEPE source: https://github.com/zachshallbetter/intent-evidence-project-engine (v0.2.0)
Project Intent: "<Describe the core project intent here>"
Project Mode: existing | new
Mutation Authority: local-files

Execution sequence:
1. Preflight: Run workspace write capability probe once.
2. Reconcile: Perform read-only discovery of intent, files, and authority order.
3. Apply: Generate AGENTS.md, PROJECT_PROFILE.json, and .iepe/protocol-reference.json.
4. Validate: Run iepe-validate or python3 tools/validate.py.
```

---

## What is IEPE?

Modern AI agents write code fast, but without governance they drift from intent, claim completion on broken builds, overwrite existing invariants, or loop indefinitely on missing environment capabilities.

IEPE provides a deterministic operating layer beneath any agent:

1. **Intent Governs Implementation:** Code exists to fulfill declared human intent, not arbitrary agent guesswork.
2. **Ticket-Bound Authority:** Agents execute bounded work contracts with explicit scope, permissions, and budget.
3. **Preflight Capability Probing:** Environment constraints (e.g. read-only filesystems) are detected *before* discovery to prevent governance livelocks.
4. **Evidence-Qualified Promotion:** Claims require empirical proof (tests, schemas, benchmarks) before work is promoted to `Done`.
5. **Status Honesty:** Strict operational boundary: `Documented != Implemented != Tested != Empirically Validated`.

---

## The Governing Chain

Every material change must preserve complete lineage from intent to promotion:

```text
Intent
  -> Doctrine & Experience Contracts
  -> Portfolio Objectives & Epics
  -> Issue Contracts & Experiments
  -> Coordinated Agent Execution
  -> Artifacts & Empirical Observations
  -> Independent Evaluation
  -> Evidence-Qualified Promotion
  -> Retained Institutional Memory
```

---

## Quick Links & Documentation Index

| Document | Purpose |
| :--- | :--- |
| ⚡ [**Single Agent Reference**](docs/REFERENCE.md) | **One-page cheat-sheet** for human developers and AI agents |
| 📖 [**Protocol Specification**](docs/PROTOCOL.md) | Canonical protocol invariants, condition taxonomy, and stop semantics |
| 🚀 [**Adoption Guide**](docs/ADOPTION.md) | Two-stage adoption pattern (`reconcile` then `apply`) |
| 🛠️ [**Initialization Guide**](docs/INITIALIZATION.md) | Step-by-step onboarding for greenfield and existing projects |
| 🔄 [**Coordinator Specification**](docs/COORDINATOR.md) | Coordinator state machine, preflight sequence, and blocker deduplication |
| 🧪 [**Epistemic Stress Testing**](docs/EPISTEMIC_STRESS_TESTING.md) | Designed perturbation trials and unknown-variable discovery |
| 📜 [**Negative Results Register**](docs/NEGATIVE_RESULTS.md) | Institutional memory of disproven hypotheses and protocol lessons |

---

## Quickstart CLI

### Installation

```bash
pip install -e .[dev]
```

### 1. Stage 1: Reconcile (Existing Project Discovery)

Inspect an existing repository without making any file modifications:

```bash
iepe-init existing --project-root /path/to/project --report /path/to/report.json
```

### 2. Stage 2: Apply (Initialize Operating Layer)

Establish the project-local operating layer:

```bash
iepe-init new \
  --project-root /path/to/project \
  --project-id project.example \
  --project-name "Example Project" \
  --intent "The core outcome this project exists to cause." \
  --protocol-source "https://github.com/zachshallbetter/intent-evidence-project-engine" \
  --protocol-revision "v0.2.0"
```

### 3. Conformance Validation

Run the full validation suite (schemas, issue templates, skills, evidence bundles, and domain neutrality):

```bash
iepe-validate
```

Or execute unit tests directly:

```bash
pytest -v
```

---

## Repository map

| Path | Contents |
| :--- | :--- |
| [`docs/`](docs/) | Protocol, coordinator, adoption and reference specifications |
| [`schemas/`](schemas/) | JSON schemas for the contracts and records |
| [`iepe_core/`](iepe_core/) | Python reference implementation |
| [`tools/`](tools/) | `iepe-init`, `iepe-compile` and `iepe-validate` |
| [`tests/`](tests/) | Pytest suite |
| [`examples/`](examples/), [`fixtures/`](fixtures/) | Example projects and conformance fixtures |
| [`work/`](work/), [`evidence/`](evidence/) | The project's own issue contracts and evidence bundles |
| [`.agents/`](.agents/) | Agent operating contract and process skills |

---

## 📊 Current Engine Maturity

```text
Documented != Implemented != Tested != Empirically Validated
```

| Capability | Maturity | Evidence / Location |
| :--- | :--- | :--- |
| Core Protocol (`IEPE-001`) | **Tested** | [`docs/PROTOCOL.md`](docs/PROTOCOL.md) |
| Preflight Capability Probing | **Tested** | [`iepe_core/bootstrap.py`](iepe_core/bootstrap.py) |
| Blocker Fingerprinting & Livelock Fix | **Tested** | [`iepe_core/coordinator.py`](iepe_core/coordinator.py) |
| `WAITING_EXTERNAL` Parked State | **Tested** | [`tests/test_coordinator.py`](tests/test_coordinator.py) |
| Provisional Profile Generation | **Tested** | [`tests/test_bootstrap.py`](tests/test_bootstrap.py) |
| Contract Schema Suite (16 Schemas) | **Tested** | [`schemas/`](schemas/) |
| GitHub Issue Templates (8 contract templates, plus bug report and feature request forms) | **Tested** | [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) |
| Conformance Suite (`iepe-validate`) | **Tested** | [`tools/validate.py`](tools/validate.py) |
| Agent Project Package Compiler | **Tested** | [`tools/compile_package.py`](tools/compile_package.py) |

---

## Citation

If you use this software, please cite:

> Shallbetter, Z. (2026). *Intent and Evidence Project Engine* (Version 0.2.2) [Computer software].
> https://github.com/zachshallbetter/intent-evidence-project-engine

Machine-readable metadata: [`CITATION.cff`](CITATION.cff). Related research: [Foundations of Computational Interaction](https://doi.org/10.5281/zenodo.23290488); related software: [Fundamental](https://doi.org/10.5281/zenodo.20989937).

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
