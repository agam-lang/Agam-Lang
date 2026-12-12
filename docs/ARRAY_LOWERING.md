# Array Literals, Indexing, and `for..in` Iterator Lowering — Design & Decision Record

> **Status:** Decision Record (verified against `agam-lang/agam` `main`; pending evaluator sign-off before implementation).
> **Scope:** Covers list vs. fixed array types, ARC/CoW layout, bounds failure semantics, element typing, non-trivial element drops, `for..in` / range / slicing semantics, and the incremental implementation plan across `agam_sema`, `agam_hir`, `agam_mir`, `agam_codegen`, and `agam_jit`.

---

## Decision Record

### 1. List (Growable) vs. Fixed Array: Types, Layouts & Literal Typing

**Decision:** Keep two distinct types in `agam_sema`: fixed-size `[T; N]` (`Type::Array { element, size }`, `agam_sema/src/types.rs:33`) and growable/slice list `List<T>` / `[T]` (`Type::Slice(element)`, `agam_sema/src/types.rs:35`). A fixed `[T; N]` is an inline value/stack buffer `{ T[N] }` (stack `alloca` when `NoEscape` or inside `strict`), whereas a growable list `[T]` is an ARC-managed handle `{ ptr: *mut AgamArrayHeader<T> }` where the heap header stores `{ atomic_refcount: u64, len: i64, cap: i64, data: [T] }` (or out-of-line `data: *mut T` so realloc/growth doesn't invalidate the handle if mutated in place through CoW). In `@lang.base`, an unannotated literal `[1, 2, 3]` types as growable `List<T>` (`Type::Slice(T)`) so `.push()`/`.len()` work naturally; in `@lang.advance`, `[1, 2, 3]` defaults to `Type::Slice(T)` unless contextually typed as `[T; N]` (`let a: [i32; 3] = [1, 2, 3]`), matching `checker.rs:274–282` once `checker.rs` emits `Type::Array` / `Type::Slice` instead of `fresh_var()`.

**MIR ops needed:**
- `Op::ArrayAlloc { elem_ty: TypeId, len: ValueId, cap: ValueId }` (or `Op::ArcAlloc { name, ty }` + `Op::ArrayInit { len, cap, elem_ty }` for growable heap lists; `Op::Alloca` for fixed `[T; N]`).
- `Op::ArrayLen { object: ValueId }` (loads `len` from header for `Type::Slice` or returns compile-time `N` for `[T; N]`).
- `Op::GetIndex { object: ValueId, index: ValueId }` and `Op::StoreIndex { object: ValueId, index: ValueId, value: ValueId }` (already in `agam_mir/src/ir.rs:102,123`, currently unimplemented/broken in `agam_jit/src/lib.rs:1301–1304` and `llvm_emitter.rs:2956–3020`).

---

### 2. ARC / Copy-on-Write (CoW) & `StackDrop` Interaction

**Decision:** Align directly with `docs/MEMORY_MODEL.md` (§2.1–2.2): every heap list buffer has a preceding atomic header `{ refcount: AtomicU64, len: i64, cap: i64, elem_size: i64 }` initialized with `refcount = 1` by `Op::ArcAlloc`. Binding `b = a` or passing `a` as an argument emits `Op::ArcRetain { value }` (incrementing `refcount` atomically; `ir.rs:114`), so `a` and `b` share the backing buffer until mutation. On any mutating operation (`b[0] = 1`, `b.push(x)`), the runtime checks `refcount == 1`; if `refcount > 1`, `Op::CowClone` / CoW helper allocates a fresh buffer of `len` elements, copies the payload (retaining elements if non-trivial), decrements the old `refcount`, and updates `b`'s slot before writing. Inside `strict { ... }` blocks (`MEMORY_MODEL.md` §2.2), moves are affine and `Op::ArcRetain`/`ArcRelease` are omitted; `escape.rs` may promote non-escaping `ArcAlloc` lists to stack `Op::Alloca` + `Op::StackDrop` (with CoW skipped since refcount is provably 1), failing closed via `all_paths_covered_by_cleanups` (`escape.rs:330–495`).

**MIR ops needed:**
- Existing `Op::ArcAlloc`, `Op::ArcRetain`, `Op::ArcRelease`, `Op::StackDrop` (`agam_mir/src/ir.rs:111–118`).
- `Op::EnsureUnique { slot_or_val: ValueId, elem_ty: TypeId }` (emitted before mutating `Op::StoreIndex` / `push` in Tier-1 ARC mode; elided inside `strict` or after `escape.rs` stack promotion).

---

### 3. Bounds Failure Semantics & Interaction with Actors / `strict`

**Decision:** Bounds failure on `idx < 0 || idx >= len` (tested via a single unsigned compare `(u64)idx >= (u64)len`) triggers a deterministic **abort/trap** (`agam_bounds_panic(i64 idx, i64 len, const char* file, i64 line)` printing `panic: index out of bounds: index {idx} out of range for length {len}` to `stderr` and calling `abort()` / `ud2` trap), **not** C++/Rust stack unwinding. Because Agam has no general exception unwinding in MIR/JIT/LLVM (`EffectPerform` is algebraic-effect dispatch, not unwinding), trapping guarantees identical failure behavior across Cranelift JIT, LLVM AOT, and C. In `strict` blocks, the exact same bounds check applies unless `scev/` or future path-fact range analysis statically proves `0 <= idx < len` and elides it; inside actors, a bounds trap terminates the faulting actor process cleanly (per OS/process isolation) without corrupting shared memory or skipping parent-level supervision.

**MIR ops needed:**
- `Op::BoundsCheck { index: ValueId, len: ValueId }` (or lowered directly in MIR as branch to a cold block calling `Op::Call { callee: "agam_bounds_panic", args: [index, len] }` + `Terminator::Unreachable`). Keeping `Op::BoundsCheck` as an explicit MIR op lets `dce`/range analysis elide it cleanly before backend lowering.

---

### 4. Element Typing: Homogeneous Inferred, Mixed Error, & `dynamic`

**Decision:** Array literals are **homogeneously typed** via bidirectional unification: `checker.rs:274–280` already creates `elem_ty = self.types.fresh_var()` and constrains every element `t` against `elem_ty` (`"array elements must have same type"`). Mixed-type literals like `[1, "two"]` must emit a compile-time `TypeError` showing the expected vs. mismatched element index/type (e.g., `E2003: mismatched types in array literal: element 1 has type 'str', expected 'i32'; use 'dynamic' for heterogeneous lists`). Empty literals `[]` require contextual type inference (`let xs: [i32] = []`) or else report `cannot infer element type for empty list`. When the element type is explicitly `dynamic` (`let xs: [dynamic] = [1, "two"]`, or coerced via `dynamic`), elements are boxed into the adopted `serde_json::Value`-backed `dynamic::Value` tagged enum (`RFC-syntax-profiles.md`), making the array homogeneous at the MIR level (`[Value]`).

**MIR ops needed:**
- No extra array ops for typed arrays; `checker.rs:281` must return `self.types.insert(Type::Slice(elem_ty))` (or `Type::Array` when fixed) instead of `self.types.fresh_var()`.
- For `[dynamic]`, boxing casts `Op::Cast { value, target_ty: DynamicValue }` before `Op::StoreIndex`.

---

### 5. Non-Trivial Elements (`Str`, Structs) & `escape.rs` Promotion Guard

**Decision:** Arrays of scalar primitives (`i8`..`i64`, `u8`..`u64`, `f32`, `f64`, `bool`, `char`) require only buffer deallocation (`free(header)` when heap-allocated, no-op when stack-promoted). Arrays whose elements are non-trivial (`Str`, structs with drop hooks, or nested arrays) require **element-wise destruction**: `StackDrop` (and `ArcRelease` at `refcount == 0`) must invoke a generated/runtime loop over `0..len` dropping each element before freeing the array buffer. **Interim soundness invariant:** Until element-wise drop loops and tagged `Str` ownership (`STRING_OWNERSHIP.md`) are implemented, `escape.rs` must extend `is_untagged_str_type` (`escape.rs:102`) recursively (`contains_untagged_str_or_nested_drop`) and **decline to promote** any `ArcAlloc` array or struct whose element/field type is `Str` or another non-scalar aggregate—preventing `StackDrop` from leaking nested elements or calling `free` on static `ConstString` literals.

**MIR ops needed:**
- `Op::DropArrayElements { object: ValueId, elem_ty: TypeId }` (or emitted loop in `StackDrop` / `ArcRelease` lowering when `type_needs_destruction(elem_ty)`).
- Updated `type_needs_promotion_guard(ty)` predicate in `escape.rs`.

---

### 6. `for..in`, Range Semantics, Negative Indexing & Slicing

**Decision:**
- **Bind-once `for..in`:** `hir/lower.rs:450–510` currently evaluates `iterable` once into `__iter_N`, which is good, and must keep that single binding (`let __arr = <expr>`) when desugaring to an indexed loop (`let __len = __arr.len(); var __idx = 0; while __idx < __len: let item = __arr[__idx]; ...; __idx += 1`).
- **Mutation during iteration:** In Tier-1 ARC/CoW mode, binding `let __arr = <expr>` retains `__arr` (`refcount++`) for the duration of the loop, so **mutating the user variable inside the loop triggers CoW on that variable**, meaning the loop naturally iterates over the **pre-loop snapshot** without iterator invalidation or out-of-bounds UB (`__len` stays valid!).
- **Range semantics (`ExprKind::Range` at `ast/expr.rs:117`):** `a..b` is half-open `[a, b)` (empty if `a >= b`); `a..=b` is inclusive `[a, b]` (empty if `a > b`). **Bug fix required in `hir/lower.rs:370–420`:** today `a..=b` emits `while i <= end { ...; i = i + 1 }`, which overflows into an infinite loop when `end == i64::MAX` (or `i32::MAX`). Fix by guarding the increment or rewriting inclusive loops with a `do-while` / `if i == end { break }` check before `i += 1`. Open-ended ranges (`a..` / `..b`) in `for..in` are a compile-time error (`start` and `end` required in `for..in`).
- **Negative indexing & slicing (`a[-1]`, `a[1:3]`):** **Not supported in v1.** Out-of-bounds negative indices trap via the unsigned bounds check `(u64)idx >= (u64)len`. Python slice syntax `a[1:3]` is not in `agam_parser` (`ExprKind::Index` takes a single `Expr` and `:` is not a range operator); defer explicit `.slice(start, end)` / `a[start..end]` to post-v1.

**MIR ops needed:**
- `Op::ArrayLen { object }` + `Op::BoundsCheck` + `Op::GetIndex` inside a normal `while` CFG (eliminating `has_next` / `next` calls for arrays and ranges).

---

### 7. Minimal Implementation Order (5 Shippable Steps) & Cross-Backend Tests

1. **Step 1 — Typed Array `Alloca` / `ArrayAlloc` + `GetIndex` / `StoreIndex` (Scalars, Fixed & Heap):**
   - Fix `checker.rs:281` to emit `Type::Slice(elem_ty)` / `Type::Array`, fix `mir/lower.rs:491` to allocate real storage (`ArrayAlloc` / stack buffer instead of null `Op::Alloca`), and implement `GetIndex`/`StoreIndex` on LLVM, C, and Cranelift JIT (`agam_jit/src/lib.rs:1301–1304`).
   - *Cross-backend test:* `[10, 20, 30]` literal creation, `a[0]`, `a[2] = 99`, `print(a[2])` across JIT, LLVM, and C.
2. **Step 2 — `.len()` on Arrays + Unsigned Bounds Check (`agam_bounds_panic`):**
   - Implement `Op::ArrayLen` and `Op::BoundsCheck` across JIT, LLVM, and C.
   - *Cross-backend test:* `scores = [90, 85, 72, 95]; print(scores.len())` (prints `4`), plus an out-of-bounds test (`a[10]` and `a[-1]`) asserting non-zero trap/abort on all three backends.
3. **Step 3 — `for..in` Indexed Loop & Range Overflow Fix (`hir/lower.rs`):**
   - Desugar `for x in arr:` to bind-once `__arr` + indexed `while` loop; fix `a..=i64::MAX` infinite loop in `hir/lower.rs:370–420`.
   - *Cross-backend test:* `examples/hello_base_dynamic.agam` (with `avg` printed as `85.5` once float div/cast is used, or `total` = `342`) + `for i in 0..=3` + side-effecting `for x in make_arr()` evaluated once across JIT, LLVM, and C.
4. **Step 4 — ARC Header, `ArcRetain`/`ArcRelease`, & CoW on Mutation (`b = a; b[0] = 1`):**
   - Implement runtime `{ refcount, len, cap, data }` header and `Op::EnsureUnique` CoW clone on `StoreIndex` across JIT, LLVM, and C, plus `escape.rs` guard rejecting arrays of `Str`/structs.
   - *Cross-backend test:* `a = [1, 2, 3]; b = a; b[0] = 99; print(f"{a[0]} {b[0]}")` prints `1 99` on all three backends, plus snapshot iteration when `a` is mutated inside `for x in a:`.
5. **Step 5 — Growable `.push()` / `.pop()` & Non-Trivial Element Drop Loop:**
   - Implement capacity doubling on `push` (with CoW) and element-wise drop on `refcount == 0` / `StackDrop`, lifting the `escape.rs` array-of-`Str` restriction only after tagged `Str` ownership lands.
   - *Cross-backend test:* `xs = [1]; xs.push(2); print(xs.len())` and array-of-strings drop test across JIT, LLVM, and C.

---

## Rejections & Corrections to the Original Draft (`docs/ARRAY_LOWERING.md`)

1. **Rejected: Mixing fixed `[T; N]` and growable `[T]` under one `{ ptr, len }` layout.** Fixed arrays and growable lists have different mutability/growth requirements and must be distinct types (`Type::Array` vs `Type::Slice`) with distinct layouts (`[N x T]` vs ARC `{ refcount, len, cap, data }`).
2. **Rejected: Evaluating `arr.len()` and `arr[__idx]` directly on `<expr>` in the `for..in` desugar.** The original draft §5 omitted binding `let __arr = <expr>` once, which would re-evaluate side-effecting expressions on every iteration and break CoW snapshot semantics.
3. **Rejected: Omitting ARC/CoW header and `EnsureUnique` CoW trigger.** The original draft §2–§4 did not include `refcount` or `b = a; b[0] = 1` CoW behavior required by `docs/MEMORY_MODEL.md`.
4. **Rejected: Allowing `escape.rs` to promote arrays containing `Str` or nested non-trivial structs before element-wise drop & tagged strings exist.** `escape.rs` must decline promotion for any aggregate containing `Str` or nested drop-needing elements until Step 5 + `STRING_OWNERSHIP.md` tags land.
5. **Rejected: Unfixed `a..=b` range desugaring.** `hir/lower.rs:370–420` already exists for ranges and has a real overflow/infinite-loop bug at `end == i64::MAX` that must be fixed in Step 3.
