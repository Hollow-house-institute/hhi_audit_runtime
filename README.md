<!-- hhi-standard-header -->
> **Problem:** AI systems drift from their rules during execution.
> **Answer:** Human authority is final authority, with replayable evidence. Start at the front door: [Governance_Infrastructure_Layer](https://github.com/Hollow-house-institute/Governance_Infrastructure_Layer)
> **One job:** Event-sourced deterministic reconstruction for audit replay.
> **Scope:** canonical architecture only in Governance_Infrastructure_Layer; canonical standards only in Hollow_House_Standards_Library; this repo is scoped to its one job below.
> **Author:** Amy Pierce Bui (Tokyo), behavioral data architect.
> **Status:** Draft / sandbox evidence unless this repo states observed proof plain. Not certification, not production enforcement claim.
> **Support:** See SUPPORT.md or GitHub Issues in this repo. **Citation:** See CITATION.cff where present. **License:** See LICENSE where present; otherwise all rights reserved pending Tokyo's license pick.

cat > README.md << 'EOF'
# HHI Audit Runtime

![CI](https://github.com/Hollow-house-institute/hhi_audit_runtime/actions/workflows/replay-validation.yml/badge.svg)
![License](https://img.shields.io/badge/license-research%20use-blue)
![Status](https://img.shields.io/badge/runtime-deterministic-green)

---

## Overview

The HHI Audit Runtime is an event-sourced deterministic state reconstruction system.

It converts append-only event logs into reproducible system state with full auditability and integrity verification.

---

## Core Principles

- Event sourcing (append-only log)
- Deterministic replay (same input → same output)
- Immutable history (no event mutation)
- Auditability (full traceability)
- Integrity verification (SHA256 state hash)
- Separation of concerns (events / logic / state)

---

## Architecture

events.json → replay.py → canonical state → checksum
      ↑                          ↓
      └──────── CLI (hhi) ──────┘

---

## Repo Structure

hhi_audit_runtime/
├── core/
│   └── replay.py
├── data/
│   └── events.json
├── logs/
├── output/
├── .github/workflows/
│   └── replay-validation.yml
├── hhi
└── README.md

---

## CLI Commands

Initialize system:
hhi init

Add event:
hhi add-event '{"event_id":"EVT_001","type":"example","payload":{"key":"value"}}'

Replay state:
hhi replay

Verify integrity:
hhi verify

---

## CI (GitHub Actions)

On every push to main:

- Validate JSON structure
- Run replay engine
- Verify deterministic state reconstruction

---

## Example Output

FINAL STATE:
{
  "events": ["EVT_001", "EVT_002"]
}

CHECKSUM:
<sha256 hash>

---

## Integrity Model

- Append-only event log
- Deterministic reconstruction
- SHA256 state fingerprinting
- CI validation gate

Any modification to events or logic changes the final checksum.

---

## Roadmap

Short term:
- Schema validation
- State diff tool

Mid term:
- Hash-chained events
- Time-travel replay

Long term:
- Signed events
- Distributed replay validation

---

## License

Research / institutional use under Hollow House Institute governance framework.
EOF
