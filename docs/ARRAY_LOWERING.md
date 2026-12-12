# Array Literals, Indexing, and `for..in` Iterator Lowering — Design Note

> **Status:** Design Note (for evaluator review before implementation).
> **Scope:** Covers array representation, bounds checks, `escape.rs` / `StackDrop` interaction, and `for..in` lowering across `agam_hir`, `agam_mir`, `agam_codegen` (LLVM/C), and `agam_jit` (Cranelift).

---

## 1. Current State & Gaps

From bisection of `examples/hello_base_dynamic.agam`:
- `agam_hir` lowers `[90, 85, 72, 95]` to `HirExprKind::Array`, and `for x in arr:` to `MethodCall("has_next")` / `MethodCall("next")`.
- **LLVM backend:** `ArrayLiteral` lowers to `getelementptr inbounds i32, i32* 0, i64 %tmp` (`i32* 0` null base).
- **Cranelift JIT:** `StoreIndex` fails with `indexed aggregate stores are not yet supported by the Cranelift JIT slice`.
- **`has_next` / `next`:** Declared as builtins in `resolver.rs` and `llvm_emitter.rs`, but unimplemented in runtime/JIT/C.

---

## 2. Representation (`ptr + len` / Heap vs. Stack)

Represent dynamic arrays/slices uniformly as a `{ ptr: *mut T, len: i64 }` (or `{ ptr, len, cap }` for growable lists) descriptor:
- **Heap default (MIR `Op::ArcAlloc`):**
  - Allocate a backing buffer of `N * sizeof(T)` bytes (plus `{ ptr, len, cap }` header or stack-held fat struct).
  - Initialize elements `0..N` via `StoreIndex` against the allocated `ptr` (fixing the `i32* 0` null-pointer bug).
- **Stack promotion (`escape.rs`):**
  - Fixed-size array literals whose size is known at compile time and proven `NoEscape` can be promoted to stack `alloca [N x T]` + `{ ptr: &alloca[0], len: N }`.
  - Dynamic / escaping arrays remain `ArcAlloc`-managed on the heap.
- **`.len()`:**
  - Strings: `strlen(s)` (already implemented across JIT, LLVM, C).
  - Arrays: `O(1)` field load of `len` from the `{ ptr, len }` descriptor (no external call needed once represented as `{ ptr, len }`).

---

## 3. Bounds Checks

- Every `GetIndex(arr, idx)` and `StoreIndex(arr, idx, val)` lowers to:
  1. Unsigned comparison `idx_u64 < len_u64` (catches both negative indices and `idx >= len` in one check).
  2. Cold trap/panic branch on failure (`agam_bounds_panic(idx, len)`).
- **Optimization hook:** Once MIR path-fact / `scev` range analysis proves `0 <= idx < len` (e.g., inside `for..in` indexed loops), the bounds check is eliminated prior to Cranelift/LLVM lowering.

---

## 4. Interaction with `escape.rs` and `StackDrop`

- `type_needs_destruction` returns `true` for arrays/slices.
- **Fail-closed invariant:** `escape.rs` promotes `ArcAlloc` -> `Alloca` and removes `ArcRelease` **only** when `all_paths_covered_by_cleanups` proves `Op::StackDrop` covers every function exit and loop back-edge. Otherwise `ArcAlloc` + `ArcRelease` are preserved.
- **`StackDrop` lowering for arrays:**
  - If promoted to stack `alloca [N x T]` with scalar elements (`i32`, `f64`, `bool`): `StackDrop` is a no-op (stack frame unwinds).
  - If heap buffer or non-trivial elements (`Str`, structs with drop hooks): `StackDrop` must free the backing buffer (and, once nested field destruction is implemented, loop over `0..len` to drop elements).

---

## 5. Iterator Lowering for `for..in`

Instead of emitting opaque `has_next()` / `next()` method calls on arrays and ranges:
- **Ranges (`for i in a..b:`):** Desugar in `agam_hir` directly to a counted loop:
  ```text
  var i = a
  while i < b:
      <body>
      i = i + 1
  ```
- **Arrays/Slices (`for item in arr:`):** Desugar in `agam_hir` to an indexed loop:
  ```text
  let __len = arr.len()
  var __idx = 0
  while __idx < __len:
      let item = arr[__idx]
      <body>
      __idx = __idx + 1
  ```
- **Benefits:**
  1. Works identically on Cranelift JIT, LLVM, and C with zero iterator-object allocation.
  2. Exposes a canonical induction variable (`__idx` from `0` to `__len`) to `scev/` and `vectorize.rs`, enabling bounds-check elimination and SIMD vectorization.
  3. Reserves `has_next` / `next` only for user-defined trait iterators in the future.
