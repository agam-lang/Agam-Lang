# Future Verification & Formal Methods Roadmap

> **Document Type**: Verification Tier Roadmap (Present / Planned / Research)
> **Constraint**: `agam_sema` remains fast and decidable; dependent typing is **not** added to the default compiler path.

---

## Verification Tiers

| Tier | Item | Status | Notes |
|:---|:---|:---:|:---|
| **Present** | `agam_smt` (`crates/experiments/agam_smt`) | **Present** | 498-line experimental contract/solver prototype used by `sandhi.rs` for refinement checks. Not a general verification backend. |
| **Present** | `verifier.rs` (`crates/middle/agam_mir/src/verifier.rs`) | **Present** | Structural MIR invariant & stack-provenance verifier. |
| **Present** | `exhaustive.rs` (`crates/middle/agam_sema/src/exhaustive.rs`) | **Present** | Maranget pattern-coverage checker for `match` expressions. |
| **Planned** | MIR Path-Fact / Range Context (`agam_mir`) | **Planned** | Dependency-free path-sensitive interval/range narrowing on `agam_mir` CFG branches, fail-closed and differentially tested against `eval.rs`. Feeds `dce`, `constant_fold`, bounds-check removal, and `escape`. |
| **Planned** | SMT-backed `@verify` (`requires` / `ensures`) | **Planned** | Opt-in contract verification lowered from `agam_mir` path facts once `agam_smt` matures. |
| **Research** | Lean 4 MIR Export & Rewrite Proofs | **Research** | Aeneas-style opt-in extraction of pure `agam_mir` functions to Lean 4, and Lean-proven `egg_engine.rs` rewrite rules. Not scheduled; no Lean toolchain dependency in CI or normal builds. See [LEAN_INTEGRATION_RESEARCH.md](LEAN_INTEGRATION_RESEARCH.md). |

---

## Non-Goals

- **No dependent types in default builds:** Replacing `agam_sema` with Lean-style dependent type checking would make typechecking undecidable and break the fast `agamc run` edit-compile loop.
- **No unverified claims:** Only `agam_smt`, `verifier.rs`, and `exhaustive.rs` exist in the repository today; all `Planned` and `Research` rows are future work.
