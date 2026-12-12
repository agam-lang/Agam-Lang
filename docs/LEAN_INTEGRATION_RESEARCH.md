# Lean 4 in Agam — Research Note and Placement Plan

> **Status:** Research / Planned. Nothing in this file is implemented unless the "Present" column says so.
> **Owner lane:** Evaluator draft, committed as `docs/LEAN_INTEGRATION_RESEARCH.md` and linked from [`FUTURE_VERIFICATION.md`](FUTURE_VERIFICATION.md).

---

## 1. Position (Decision Record)

| Question | Decision |
|:---|:---|
| Make Agam itself dependently typed (Lean-style)? | **No.** Type checking becomes undecidable, `agamc run` loses its fast loop, and low-level code (pointers, `mmap`, syscalls) needs separation logic. |
| Add Lean to the default build? | **No.** No Lean toolchain dependency in `cargo build`, CI default job, or user installs. |
| Use Lean as an opt-in verification target? | **Yes, later.** Only for named, critical code, behind `agamc verify` / `@verify`. |
| What do we build first? | Dependency-free MIR analyses (path facts, ranges), then SMT, and only then Lean export. Each step is useful alone. |

---

## 2. What Exists in the Repo Today (Present)

| Component | Where | Role for Verification |
|:---|:---|:---|
| MIR verifier | `crates/middle/agam_mir/src/verifier.rs` | Structural checks (SSA, escaping stack allocation). Already catches real bugs. |
| Pattern exhaustiveness | `agam_sema/src/exhaustive.rs` | Maranget usefulness, a small decidable "proof" of match coverage. |
| SMT prototype | `crates/experiments/agam_smt` (~500 lines) | Contracts and a solver, used by `sandhi.rs` for refinement checks. Experimental. |
| Reference evaluator | `agam_mir/src/eval.rs` | An executable semantics for MIR. The natural oracle for differential testing and, later, for a Lean model. |
| E-graph rewrites | `agam_mir/src/opt/egg_engine.rs` | Rewrite rules whose correctness is currently trusted. |

---

## 3. Where Lean Could Fit (Ranked by Value / Effort)

| Rank | Placement | What Is Proved | Effort | Why It Fits Agam |
|:---:|:---|:---|:---:|:---|
| 1 | E-graph rewrite rules (`egg_engine.rs`) | Each rule preserves value semantics, under stated side conditions (`b != 0`, no overflow). | Low–Med | Rules are small, pure and self-contained. Lean (or SMT first) fits without touching the rest of the compiler. A miscompile here is silent. |
| 2 | MIR path-fact / range pass | Soundness of the narrowing lattice (join, meet, widening), and that it fails closed. | Med | Pure lattice theory, ideal for Lean. Implement the pass in Rust first, then prove it. |
| 3 | Escape / ownership transfer (`escape.rs`) | "Every promoted allocation is dropped exactly once on every path, or the release is kept." | Med–High | Phase 2 showed hand-made hostile tests find real bugs (one-arm diamond, `break`). A proof removes that class entirely. |
| 4 | User `@verify` functions | Bounds safety, no division by zero, no overflow, and user `ensures` clauses. | High | Lower MIR to a Lean model of `eval.rs`. Aeneas-style. Delivers the "branch tree" idea: every `if`/`match` becomes a proof obligation carrying its branch condition. |
| 5 | Backend parity (Cranelift vs LLVM) | Both preserve MIR semantics. | Very high | Do differential testing against `eval.rs` instead. Do not attempt a formal proof. |
| 6 | Whole-pipeline verified compiler (CompCert / CakeML style) | Semantic preservation end to end. | Years | Out of scope. Reference only. |

---

## 4. Prior Art to Read Before Designing (Verify Before Relying on Any Claim)

| Work | Relevance |
|:---|:---|
| [Aeneas (Rust to Lean)](https://github.com/AeneasVerif/aeneas) | Translates Rust (through its MIR-level LLBC) into pure Lean functions. Closest model for rank 4. |
| [A Rust-to-Lean Verification Pipeline with AI Provers (arXiv 2605.30106)](https://arxiv.org/abs/2605.30106) | Recent experience report on the Aeneas pipeline. Useful for the effort and tooling cost. |
| [LLVM Translation Validation Automated with LLMs and Lean (arXiv 2609.19583)](https://arxiv.org/pdf/2609.19583) | Translation validation per compilation instead of a one-off proof. Relevant to rank 5. |
| CompCert, CakeML | One-off proofs of whole compilers (Coq and HOL4). Show the cost of rank 6. Alive2 is the SMT-based translation validation reference for LLVM. |

> **Note:** This section comes from a shallow search pass. Before committing design effort, whoever picks this up must read each source and record what it actually claims.

---

## 5. Design Rules (Apply to Every Tier)

1. **Fail closed.** An analysis fact that cannot be proven is dropped, never assumed. A bad fact miscompiles.
2. **No default dependency.** Lean and Z3/cvc5 are opt-in tools found on `PATH`. A missing tool yields a clear "verification skipped" message, never a build failure.
3. **One semantic oracle.** `eval.rs` defines MIR semantics for tests today and for the Lean model later. Keep them in lock-step.
4. **Proof artefacts are versioned.** Generated Lean files live under a `verify/` directory and are checked in CI only by the opt-in verify job.
5. **Adopt-vs-build policy applies.** Do not write our own prover. Lean 4 and an off-the-shelf SMT solver are adopted tools. The language's own contribution is the MIR-to-model lowering.

---

## 6. Roadmap

| Phase | Deliverable | Gate to Start |
|:---|:---|:---|
| **V0** | This document, linked from `FUTURE_VERIFICATION.md`. | Now |
| **V1** | Differential test harness: run MIR through `eval.rs` and through JIT/LLVM, compare results. | Core runtime gaps closed (arrays, iteration, `len`, number formatting). |
| **V2** | MIR path-fact / range analysis in Rust, fail-closed, differential-tested. Wire into `dce` / `constant_fold` first. | V1 green. |
| **V3** | SMT-backed rewrite checking in CI for `egg_engine.rs` rules, through `agam_smt` or an adopted solver. | V2 landed. |
| **V4** | Lean model of `eval.rs` for a MIR subset, with the proof of rank-1 rewrite rules. | V3 landed, someone owns Lean expertise. |
| **V5** | `agamc verify` / `@verify` lowering MIR into Lean obligations for user functions. | V4 landed. |

---

## 7. Open Questions

1. Which SMT solver is adopted: Z3 or cvc5? Decide against `ADOPTED_DEPENDENCIES.md`.
2. Does `agam_smt` grow into the solver front-end, or does it stay a thin contract layer over an adopted solver?
3. Who owns Lean expertise on the team? Without an owner, stop at V3.
4. Does `eval.rs` cover enough of MIR (aggregates, calls, memory ops) to serve as an oracle?
