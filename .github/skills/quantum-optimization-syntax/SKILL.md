---
name: quantum-optimization-syntax
description: Use when editing, reviewing, or validating this repository’s consumer workflow for the Q# quantum-optimization syntax validator, especially its upstream source reference or syntax-only QDK check.
---

# Quantum optimization syntax consumer

This repository is an individual consumer of the owner’s `quantum-optimization-syntax` validator. Its README identifies the upstream Q# input as `WINDOWS-AI-QUANTUM-AGENT/ALGORITHMS/optimization/QuantumOptimization.qs`, pinned to commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. The README describes an intended QDK check that loads/compiles the Q# file in an isolated project. It explicitly excludes operation execution and Azure Quantum, QPU, or hardware validation. Treat these as documented intent/status, not proof of a currently passing workflow.

## Workflow

1. Read `README.md` and the relevant file under `.github/workflows/` before changing consumer configuration. Keep changes limited to this consumer’s validator wiring unless the task asks for more.
2. Preserve the documented upstream input and pinned commit by default. The README says the caller is limited to `workflow_dispatch` and that `@main` is provisional until the owner publishes a suite version with 15 IDs; do not silently broaden triggers or switch references.
3. For syntax-only requests, use only the configured static/YAML checks and the documented QDK load/compile check, if the repository actually makes them available. Do not invent commands or infer successful validation from configuration. Do not execute quantum operations.
4. For benchmark or performance requests, first clarify the required scope if needed. Do not launch costly workloads or anything that may affect hardware unless explicitly asked; syntax work does not require benchmarks.

## Boundaries and reporting

Do not claim algorithmic correctness, runtime behavior, quantum results, Azure Quantum/QPU compatibility, hardware validation, or performance from a syntax check. Avoid unrelated code changes and new package manifests or scripts when the task is only to maintain this consumer.

In your summary, name the files changed and report the exact checks or workflow evidence observed, separating passed, failed, and not run. State when validation was unavailable or not performed. The README records that the suite update and Actions validation were still pending; re-check current repository/workflow evidence before presenting that as current status.
