# String Ownership & Allocator Contract

> **Status:** Adopted Contract (allocation side unified across JIT, LLVM, and C; deallocation of temporaries deferred until tagged/ARC string headers land).

---

## 1. Single-Allocator Rule

Every heap-allocated runtime string across **all three backends** (Cranelift JIT, LLVM AOT, and C) is allocated via `libc::malloc` as a NUL-terminated byte buffer, and may only be freed via `libc::free`:

| String Producer | Backing Memory | Owner / Who Frees |
|:---|:---|:---|
| String literals (`Op::ConstString`) | Static `.rodata` / global constant | Immortal — **never** freed individually. |
| `agam_str_concat` / `rt_str_concat` | `libc::malloc(alen + blen + 1)` | Heap-owned (`libc::free`). Currently leaked until string ARC/RAII lands. |
| `agam_int_to_str` / `rt_int_to_str` | `libc::malloc(32)` | Heap-owned (`libc::free`). Currently leaked (tracked in `issues.md`). |
| `agam_float_to_str` / `rt_float_to_str` | `libc::malloc(len)` (`2..64`) | Heap-owned (`libc::free`). Currently leaked (tracked in `issues.md`). |
| `agam_bool_to_str` / `rt_bool_to_str` | `libc::malloc(5 \| 6)` | Heap-owned (`libc::free`). Follows the exact same rule as `int_to_str`. |

---

## 2. `StackDrop` & Escape-Pass Safety

- `escape.rs` emits `Op::StackDrop { value }` for promoted non-trivial `Str` locals (`Alloca` + `StackDrop`), and the backends emit `free` (or `rt_free` in JIT).
- Because all runtime string producers (`*_to_str`, `str_concat`) now use `libc::malloc` (instead of Rust's `CString::into_raw` or static literals), freeing a runtime-produced string with `libc::free` never crosses allocator boundaries.
- **Deferred invariant:** `Op::ConstString` literals still reside in static memory; before enabling automatic `StackDrop` on arbitrary `Str` locals in general user code, strings must carry an ownership tag or ARC header so `StackDrop` never calls `free` on a static literal.

---

## 3. String Length & Float Formatting Semantics

- **String length (`.len()`):** `s.len()` returns the **UTF-8 byte length** of `s` (matching `strlen` in C/LLVM and `CStr::to_bytes().len()` in JIT), not the Unicode scalar/character count. For example, `"".len() == 0` and `"héllo 🚀".len() == 11`.
- **Float formatting (`f"{x}"`):**
  - Special values: `NaN -> "NaN"`, `+inf -> "inf"`, `-inf -> "-inf"`, `-0.0 -> "-0"`, `+0.0 -> "0"`.
  - Finite non-zero values: tries `%.15g`, `%.16g`, `%.17g` in order and selects the first whose `strtod()` parses back to the exact input `f64` (C-style exponent notation, e.g. `1e+21`, `1e-07`; smallest subnormal `5e-324` formats as `4.94065645841247e-324`). This rule is identical across Cranelift JIT, LLVM AOT, and C.
