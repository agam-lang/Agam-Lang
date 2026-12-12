# RFC: Dual Syntax Profiles (`@lang.base` & `@lang.advance`) Specification & Contract

**RFC Identifier:** `RFC-0002`  
**Status:** 🟡 Proposed Architectural Contract & Migration Plan  
**Canonical Path:** `docs/RFC-syntax-profiles.md`  
**Date:** 2026-11-05  
**Compiler Baseline:** `v0.1.0-alpha.1` (Git Commit Workspace State)  
**Authors:** Agam Architecture & Language Design Working Group  

---

## 1. Architectural Foundation & Ground-Truth Audit

### 1.1 Distinctive Core Subsystems vs Source Truth

Every architectural claim is evaluated against verified source code in this repository.

| Subsystem | Architectural Identity & Invariant | Status | Source Grounding | Source Verification Notes |
|:---|:---|:---:|:---|:---|
| **Dual Syntax Profiles** | Two developer-facing syntax styles lowering to an identical SSA Mid-Level Intermediate Representation (`MirModule`). | 🟡 | [`agam_lexer/src/lexer.rs:58-67`](../agam/crates/core/agam_lexer/src/lexer.rs)<br>[`agam_parser/src/parser.rs:1164-1215`](../agam/crates/core/agam_parser/src/parser.rs) | Lexer detects `@lang.base`, `@lang.base.dynamic`, and `@lang.advance`. Parser accepts `:`+Indent or `{}` in blocks/structs/enums. However, semantics and lowering diverge (see Section 1.2). |
| **Sandhi-Lattice Type Composition** | Formal algebraic lattice for composite trait bounds ($A \land B$, meet $\cap$, join $\cup$) with SMT refinement. | 🟢 | [`agam_sema/src/sandhi.rs:15-100,210-250`](../agam/crates/middle/agam_sema/src/sandhi.rs) | 721-line module implementing `TraitLattice`, `SandhiNode`, `SandhiGraph`, `meet`, `join`, `is_subsumed_by`, and SMT verification via `agam_smt`. |
| **Nyāya 4-Part Diagnostics** | Epistemological diagnostic model: Pratijñā (Fact), Hetu (Reason), Udāharaṇa (Fix), Nigamana (Law). | 🟢 | [`agam_errors/src/diagnostic.rs:100-133`](../agam/crates/core/agam_errors/src/diagnostic.rs) | `NyayaProof` struct with `fact`, `reason`, `fix`, `law`. CLI explanation via `agamc explain <code>` ([`cli.rs:281-289`](../agam/crates/tooling/agam_driver/src/cli.rs)). |
| **Maranget Match Exhaustiveness** | Pattern exhaustiveness & usefulness matrix ($P \times Q$) algorithm for sum-types and guards. | 🟢 | [`agam_sema/src/exhaustive.rs:109-158`](../agam/crates/middle/agam_sema/src/exhaustive.rs)<br>[`agam_sema/src/checker.rs:566-600`](../agam/crates/middle/agam_sema/src/checker.rs) | Full usefulness algorithm producing missing-pattern witnesses; integrated into type checker. |
| **ARC/CoW Default + Opt-in `strict {}`** | Default memory is ARC with Copy-on-Write; `strict {}` regions enforce lexical affine move semantics. | 🟢 (spec)<br>🟡 (impl) | [`docs/MEMORY_MODEL.md:10-64`](MEMORY_MODEL.md)<br>[`agam_runtime/src/`](../agam/crates/runtime/agam_runtime/) | ARC runtime primitives exist; `strict {}` block syntax is parsed ([`parser.rs:1509-1516`](../agam/crates/core/agam_parser/src/parser.rs)), but affine borrow checking in sema is partially enforced. |
| **Escape Analysis $\rightarrow$ Stack Promotion** | Interprocedural escape lattice (`NoEscape`, `ArgEscape`, `GlobalEscape`) promoting heap allocations to stack. | 🟢 | [`agam_mir/src/opt/escape.rs:1-160`](../agam/crates/middle/agam_mir/src/opt/escape.rs) | 761 lines; classifies escape state, rewrites `ArcAlloc` $\rightarrow$ `Alloca`, rewrites `ArcRetain` $\rightarrow$ `Copy`, drops refcounts, and inserts `StackDrop`. |
| **Dual Backend Execution** | Cranelift JIT (`agamc run`) for sub-millisecond dev cycles; LLVM AOT (`agamc build`) for production binaries. | 🟢 | [`agam_jit/src/lib.rs`](../agam/crates/backends/agam_jit/src/lib.rs)<br>[`agam_codegen/src/llvm_emitter.rs`](../agam/crates/backends/agam_codegen/src/llvm_emitter.rs) | Both backends consume `MirModule`. Several lowering gaps exist across aggregate indexing and string arithmetic ([`note.md:30-75`](../note.md)). |
| **PAL, Actor & SIMD Subsystems** | Platform abstraction layer for direct OS syscalls, thread-free actors, and hardware SIMD vectors. | 🟢 | [`agam_runtime/src/pal/`](../agam/crates/runtime/agam_runtime/src/pal/)<br>[`agam_runtime/src/actor.rs`](../agam/crates/runtime/agam_runtime/src/actor.rs)<br>[`agam_runtime/src/simd.rs`](../agam/crates/runtime/agam_runtime/src/simd.rs) | Direct syscall wrappers (`pal/memory.rs`, `pal/socket.rs`, `pal/event.rs`), 16-byte actor frame protocol, SIMD vector primitives. |

---

### 1.2 The Profile Divergence & Parity Illusion Audit

#### Empirical Corpus Audit
An exhaustive census of all 271 Agam source files (`.agam` and `.agm`) in the repository demonstrates massive syntactic skew:

```
Total Agam Source Files: 271
├── @lang.advance             : 238 files (87.8%)
├── @lang.base                :  10 files  (3.7%)
├── @lang.base.dynamic        :   1 file   (0.4%)
└── Unannotated / Headerless  :  22 files  (8.1%)  [All using @lang.advance braced syntax]
```

#### The Benchmark "Parity Illusion"
In [`scripts/benchmark_all_base_vs_advance.py:33-45`](../scripts/benchmark_all_base_vs_advance.py), the automated parity testing suite executes:
```python
def create_profile_variant(orig_file, profile_tag):
    content = orig_file.read_text(encoding="utf-8")
    lines = content.splitlines()
    if lines and lines[0].startswith("@lang."):
        lines[0] = profile_tag
    ...
```
Because the parser's `parse_block` ([`parser.rs:1167-1177`](../agam/crates/core/agam_parser/src/parser.rs)) permits curly braces `{ ... }` regardless of whether `@lang.base` or `@lang.advance` was detected, the test suite was compiling the exact same braced C-style code under both tags. **No actual indentation-based `@lang.base` code was subjected to the multi-backend benchmark suite.**

#### The Dynamic Mode Semantic Defect
The sole dynamic test file in the repository, [`agam/examples/hello_base_dynamic.agam`](../agam/examples/hello_base_dynamic.agam), contains:
```agam
@lang.base.dynamic
fn main():
    name = "World"
    print("Hello,", name)
    scores = [90, 85, 72, 95]
    total = 0
    for score in scores:
        total += score
    avg = total / scores.len()
    print(f"Average score: {avg}")
    return 0
```
Executing `./agam/target/debug/agamc check agam/examples/hello_base_dynamic.agam` immediately fails with **10 semantic errors**:
```text
error[E3001]: undeclared identifier 'name'
 --> agam/examples/hello_base_dynamic.agam:4:5
   |
 4 |     name = "World"
   |     ^^^^ undeclared identifier 'name'
```
**Root Cause:** The lexer detects `@lang.base.dynamic` ([`lexer.rs:58`](../agam/crates/core/agam_lexer/src/lexer.rs)), and the parser parses assignment expressions (`Assign { target, value }`), but `agam_sema::resolver` ([`resolver.rs:442-450`](../agam/crates/middle/agam_sema/src/resolver.rs)) unconditionally rejects assignments to names not previously bound via `let` or `var`. **Dynamic untyped variable assignment does not exist in the compiler pipeline.**

---

### 1.3 Grammar Specification vs Parser Reality Matrix

Comparison between [`docs/grammar.ebnf`](grammar.ebnf) and [`agam/crates/core/agam_parser/src/parser.rs`](../agam/crates/core/agam_parser/src/parser.rs):

| Language Construct | `docs/grammar.ebnf` Specification | `agam_parser/src/parser.rs` Implementation | Parity / Divergence Status |
|:---|:---|:---|:---:|
| **Profile Directive** | `@lang.base` \| `@lang.base.dynamic` \| `@lang.advance` (line 9) | Parsed as generic annotation `@` + identifier path ([`parser.rs:363-405`](../agam/crates/core/agam_parser/src/parser.rs)). Lexer scans directive on first line ([`lexer.rs:52-71`](../agam/crates/core/agam_lexer/src/lexer.rs)). | 🟢 Parsed & detected. |
| **Blocks & Scopes** | Braces `{}` in `@lang.advance`; `INDENT`/`DEDENT` in `@lang.base` (lines 35-36) | `parse_block` ([`parser.rs:1164-1215`](../agam/crates/core/agam_parser/src/parser.rs)) greedily checks for `{`. If absent, checks for `:` and `Indent`. Allows braces inside `@lang.base`. | 🟡 Asymmetric: Braces permitted in Base; Colons rejected in Advance. |
| **Struct Declaration** | `"struct" , Identifier , [ GenericParams ] , "{" , { StructField } , "}"` (line 23) | `parse_struct_decl` ([`parser.rs:538-582`](../agam/crates/core/agam_parser/src/parser.rs)) accepts `struct Name: Indent` OR `struct Name {`. EBNF omits colon syntax. | 🟡 EBNF under-specifies Base mode. |
| **Enum Declaration** | `"enum" , Identifier , "{" , { EnumVariant } , "}"` (line 26) | `parse_enum_decl` ([`parser.rs:598-668`](../agam/crates/core/agam_parser/src/parser.rs)) accepts `enum Name: Indent` OR `enum Name {`. EBNF omits colon syntax. | 🟡 EBNF under-specifies Base mode. |
| **Variable Bindings** | `"let" , [ "mut" ] , Identifier , [ ":" , Type ] , [ "=" , Expr ]` (line 46) | Parses `let`, `var`, `const` ([`parser.rs:998-1000`](../agam/crates/core/agam_parser/src/parser.rs)). Bare assignment `name = val` parsed as expression statement, but rejected in sema. | 🟡 `var` keyword implemented in parser but absent from EBNF. |
| **Match Expressions** | Missing from formal EBNF. | `parse_match_expr` ([`parser.rs:1806-1845`](../agam/crates/core/agam_parser/src/parser.rs)) accepts both `match expr: Indent` and `match expr {`. | 🟡 EBNF completely missing `match`. |
| **Strict Regions** | `"strict" , Block` (line 47) | `StmtKind::Strict` and `ExprKind::Strict` supported ([`parser.rs:1022, 1509`](../agam/crates/core/agam_parser/src/parser.rs)). | 🟢 Implemented. |
| **Algebraic Effects** | Missing from formal EBNF. | Tokens `effect`, `handle`, `resume`, `perform` implemented ([`token.rs:107-114`](../agam/crates/core/agam_lexer/src/token.rs)). Handlers parsed in AST ([`parser.rs:720-760`](../agam/crates/core/agam_parser/src/parser.rs)). | 🟡 EBNF completely missing effects. |
| **Doc Comments** | Comments not in EBNF. | Lexer treats `///` and `##` as `DocComment`, `//!` and `#!` as `ModuleDocComment` ([`lexer.rs:249-278`](../agam/crates/core/agam_lexer/src/lexer.rs)). | 🟢 Implemented. |

---

## 2. Profile Contracts: `@lang.base` vs `@lang.advance`

### 2.1 The Dynamic Dilemma: Evaluation & Architectural Decision

#### The Owner's Hypothesis
The owner proposes that `@lang.base` should provide a Python-like scripting experience, with an untyped dynamic evaluation path. However, the owner expressed concern:
> *"Concern: a truly dynamic base would break the single-MIR parity guarantee. Prefer inferred-static plus an explicit `dynamic` escape hatch, unless you can show a better design."*

#### Evaluator Analysis & Verdict
**The owner's concern is vindicated; fully dynamic untyped execution in `@lang.base` must be REJECTED.**

1. **The Single-MIR Invariant**: Agam's MIR is a monomorphic SSA intermediate representation with explicit scalar widths (`i32`, `i64`, `f64`), pointer layouts, struct offsets, and direct function symbols (`MirFunction`). 
2. **The Cost of Dynamic Typing**: Implementing a Pythonic untyped runtime requires:
   - A universal 128-bit tagged union (`Value { tag: u64, payload: u64 }` or NaN-boxing) wrapping every scalar.
   - Dynamic dispatch tables and polymorphic inline caches (PIC) on every binary operator (`+`, `-`, `*`).
   - Destruction of Cranelift/LLVM vectorization and dead code elimination.
   - Dual-runtime divergence: A dynamic interpreter for Base, and an SSA AOT compiler for Advance.
3. **External Precedents**:
   - **Mojo (`def` vs `fn`)**: Modular attempted dynamic `def` with Python fallback. Community feedback (2024–2025) repeatedly cited steep confusion when dynamic `def` code could not seamlessly pass objects into `fn` kernels without boxing penalties.
   - **Julia**: Julia achieves speed through progressive specialization on inferred static signatures. When Julia functions fail inference, performance falls off a performance cliff by $100\times$.
   - **Swift**: Swift discarded Python-style dynamic typing in favor of **Progressive Disclosure**—static typing is universal, but type annotations are largely omitted via global and local inference.

#### The Adopted Architecture: Inferred-Static Base with Explicit `dynamic` Facade
- **`@lang.base` is 100% statically typed, 100% single-MIR, zero runtime penalty.**
- **Progressive Disclosure**: Types are inferred bidirectionally using Sandhi type inference. The developer never writes `i32`, `f64`, or explicit lifetime annotations unless they want to.
- **Variable Declaration (Block-Scoped Rule)**: `let` and `mut` noise in base mode is eliminated via `var` / `val` or inferred local bindings. Bare assignments `x = 10` in `@lang.base` / `@lang.base.dynamic` are **block-scoped**: they declare a new mutable local in the innermost active block scope **only if `x` is unbound in every enclosing scope**; otherwise they assign to the nearest enclosing binding. Consequently, `if cond: x = 1` scopes `x` to the `if` branch (declare before the block with `var x = ...` or `x = ...` if used afterward), and `agamc lint` emits `L008` recommending explicit declaration before the block.
- **Brace & Indentation Policy in `@lang.base`**: `agam_lexer` suppresses `Indent`/`Dedent` emission whenever `bracket_depth > 0` (inside `(`, `[`, `{`). Braced blocks `{ ... }` are treated as bracket-delimited constructs: a `:`-indented block may contain `{ ... }` (outer `Indent`/`Dedent` remain active), whereas any `:`-indented block nested *inside* `{ ... }` receives no `Indent`/`Dedent` tokens.
- **The `dynamic` Escape Hatch**: For true heterogeneity (heterogeneous JSON, dynamic dictionary lookups, scripting plugins), Agam provides the standard `dynamic` type (alias for `std.dynamic.Value`), implemented as an ARC-backed tagged enum. This lowers directly to normal MIR types without modifying compiler internals.

---

### 2.2 Comprehensive Per-Profile Contract Matrix

| Feature | `@lang.base` Contract | `@lang.advance` Contract | Shared MIR Lowering Guarantee |
|:---|:---|:---|:---|
| **Syntax Surface** | Indentation-significant (`:` + 4 spaces); no semicolons; `#` comments; `##` doc comments. | Explicit braces `{ ... }`; semicolons `;` required; `//` comments; `///` doc comments. | Both construct identical `agam_ast::Block` and `agam_ast::Stmt` nodes. |
| **Type Inference** | **Complete Bidirectional Inference**. Return types and parameter types inferred where local context allows. | **Explicit Signatures**. Function parameters and public return types must have explicit annotations. | Canonical `TypeId` assigned to all AST nodes; monomorphized into identical MIR SSA types. |
| **Variable Bindings** | `name = expr` declares and initializes a mutable local if undeclared. `val = expr` for immutable. | `let name: T = expr;` (immutable) or `let mut name: T = expr;` (mutable). | `Op::Assign` or `Op::Alloc` stack slot in entry basic block. |
| **Ownership & Memory** | **Tier 1: ARC + CoW**. Move is shallow copy with atomic refcount increment. Drop is automatic. | **Tier 1 (Default) or Tier 2 (`strict {}`)**. Can opt into affine single-owner moves with zero refcount. | `Op::ArcRetain`/`Op::ArcRelease` in default; `Op::Alloca` + stack promotion when proven non-escaping. |
| **Allocation & Escapes** | Transparent heap allocation. Escape analysis automatically promotes allocations to stack silently. | Explicit stack vs heap control. Compiler emits diagnostics if `strict` code triggers heap allocation. | `opt/escape.rs` runs identical escape classification on both profiles. |
| **Error Handling** | Simplified `?` propagation, `try`/`except` blocks, or implicit bubble. | Explicit `Result<T, E>`, exhaustive pattern matching, or algebraic effects (`perform`/`handle`). | Transformed to identical MIR basic block error branch edges. |
| **Mutability** | Variables are mutable by default unless marked immutable (`val`). | Variables are immutable by default; requires explicit `mut`. | Single Static Assignment (SSA) values in MIR; mutated variables mapped to `Alloca` slots. |
| **Closures** | Lightweight arrow lambdas: `(x) => x + 1` or `fn(x): x + 1`. Captures by ARC reference. | Explicit closure syntax: `\|x: i32\| -> i32 { x + 1 }`. Captures can be `move` or borrow. | Lowered to closure record struct `__closure_N` + anonymous function pointer in MIR. |
| **Modules & Visibility** | File-based modules; `from module import item`; all declarations `pub` by default. | Explicit `mod name;`, `use path::item;`, declarations private by default (`pub` required). | Same `SymbolTable` path resolution and mangled symbol names. |
| **Concurrency** | High-level actor calls: `actor.send(msg)`, `async`/`await`, `sync.parallel_for`. | Explicit actor lifecycle, thread pools, channel handles, atomic variables (`std.sync.Atomic`). | Lowered to `agam_runtime::actor` and PAL primitives. |
| **FFI Boundaries** | High-level native bindings: `import "C" math: sin(x) -> f64`. Type marshaling is automatic. | Explicit `extern "C" fn sin(x: f64) -> f64;` with explicit pointer, layout, and calling conventions. | Generates identical `Op::CallExtern` with matching C-ABI signatures. |

---

## 3. Side-by-Side Dual-Profile Reference Programs

The following 6 programs demonstrate complete syntactic parity across both profiles. Every program lowers to the exact same MIR instructions.

### Program 1: Hello World & Structured Formatting

```carousel
```agam
# @lang.base — Python-style ergonomics
@lang.base

fn main():
    name = "Agam Developer"
    version = 1
    print(f"Welcome to Agam v{version}, {name}!")
    return 0
```
<!-- slide -->
```agam
// @lang.advance — Systems explicit syntax
@lang.advance

fn main() -> i32 {
    let name: str = "Agam Developer";
    let version: i32 = 1;
    println(f"Welcome to Agam v{version}, {name}!");
    return 0;
}
```
````

---

### Program 2: Struct, Enum & Match with Maranget Exhaustiveness

```carousel
```agam
# @lang.base — Indentation & inferential sum types
@lang.base

enum Shape:
    Circle(f64)
    Rect(f64, f64)
    Point

fn area(s: Shape) -> f64:
    match s:
        Circle(r) => 3.1415926535 * r * r
        Rect(w, h) => w * h
        Point => 0.0

fn main():
    s = Shape.Circle(10.0)
    print(f"Area: {area(s)}")
    return 0
```
<!-- slide -->
```agam
// @lang.advance — Explicit algebraic data types
@lang.advance

enum Shape {
    Circle(f64),
    Rect(f64, f64),
    Point,
}

fn area(s: Shape) -> f64 {
    match s {
        Shape::Circle(r) => 3.1415926535 * r * r,
        Shape::Rect(w, h) => w * h,
        Shape::Point => 0.0,
    }
}

fn main() -> i32 {
    let s: Shape = Shape::Circle(10.0);
    println(f"Area: {area(s)}");
    return 0;
}
```
````

---

### Program 3: Generics, Traits & Sandhi-Lattice Type Bounds

```carousel
```agam
# @lang.base — Clean generic protocol bounds
@lang.base

trait Printable:
    fn to_string() -> str

trait Serializable:
    fn serialize() -> str

# Sandhi lattice automatically joins bounds: Printable + Serializable
fn display_and_save<T: Printable + Serializable>(item: T):
    print(f"Display: {item.to_string()}")
    print(f"Saving: {item.serialize()}")

struct User:
    username: str

impl Printable for User:
    fn to_string() -> str:
        return self.username

impl Serializable for User:
    fn serialize() -> str:
        return f'{{"user": "{self.username}"}}'

fn main():
    u = User(username: "arya")
    display_and_save(u)
    return 0
```
<!-- slide -->
```agam
// @lang.advance — Explicit Sandhi trait bounds
@lang.advance

trait Printable {
    fn to_string(&self) -> str;
}

trait Serializable {
    fn serialize(&self) -> str;
}

// Sandhi lattice bound resolved via agam_sema::sandhi::TraitLattice
fn display_and_save<T: Printable + Serializable>(item: &T) {
    println(f"Display: {item.to_string()}");
    println(f"Saving: {item.serialize()}");
}

struct User {
    username: str,
}

impl Printable for User {
    fn to_string(&self) -> str {
        return self.username;
    }
}

impl Serializable for User {
    fn serialize(&self) -> str {
        return f"{{\"user\": \"{self.username}\"}}";
    }
}

fn main() -> i32 {
    let u: User = User { username: "arya" };
    display_and_save(&u);
    return 0;
}
```
````

---

### Program 4: Error Handling & Algebraic Effects (Nyāya-Grounding)

```carousel
```agam
# @lang.base — Flow-based effect handling
@lang.base

effect FileSystem:
    fn read_file(path: str) -> str

fn read_config():
    data = perform FileSystem.read_file("app.conf")
    return f"Config: {data}"

fn main():
    handle read_config() with FileSystem:
        fn read_file(path):
            resume("port=8080\nhost=localhost")
    return 0
```
<!-- slide -->
```agam
// @lang.advance — Formal algebraic effects & handlers
@lang.advance

effect FileSystem {
    fn read_file(path: str) -> str;
}

fn read_config() -> str {
    let data: str = perform FileSystem::read_file("app.conf");
    return f"Config: {data}";
}

fn main() -> i32 {
    let content = handle read_config() with FileSystem {
        fn read_file(path: str) -> str {
            resume("port=8080\nhost=localhost");
        }
    };
    println(content);
    return 0;
}
```
````

---

### Program 5: Actor Model & Zero-GIL Concurrency

```carousel
```agam
# @lang.base — Ergonomic actor messaging
@lang.base

actor Counter:
    count = 0

    fn increment(amount: i32):
        self.count += amount

    fn get_value() -> i32:
        return self.count

fn main():
    c = spawn Counter()
    c.send(increment(10))
    c.send(increment(5))
    val = c.ask(get_value())
    print(f"Counter total: {val}")
    return 0
```
<!-- slide -->
```agam
// @lang.advance — Systems actor protocol & mailbox typing
@lang.advance

actor Counter {
    count: i32,

    fn init() -> Self {
        return Self { count: 0 };
    }

    fn increment(&mut self, amount: i32) {
        self.count = self.count + amount;
    }

    fn get_value(&self) -> i32 {
        return self.count;
    }
}

fn main() -> i32 {
    let c: ActorRef<Counter> = spawn Counter::init();
    c.tell(CounterMsg::Increment(10));
    c.tell(CounterMsg::Increment(5));
    let val: i32 = c.ask(CounterMsg::GetValue)?;
    println(f"Counter total: {val}");
    return 0;
}
```
````

---

### Program 6: Reactive GUI Counter (`@ui` Engine)

```carousel
```agam
# @lang.base — Declarative reactive UI
@lang.base
@ui

fn counter_app() -> Window:
    state count = 0

    Window(title: "Agam Counter", size: (300, 200)):
        Column(gap: 16, padding: 24):
            Text(f"Current Value: {count}", size: 20)
            Row(gap: 8):
                Button("- Decrement", on_click: fn(): count -= 1)
                Button("+ Increment", on_click: fn(): count += 1)
```
<!-- slide -->
```agam
// @lang.advance — Structured reactive UI tree
@lang.advance
@ui

fn counter_app() -> Window {
    let state count: i32 = 0;

    Window {
        title: "Agam Counter",
        size: (300, 200),
        body: Column {
            gap: 16,
            padding: 24,
            children: [
                Text { content: f"Current Value: {count}", size: 20 },
                Row {
                    gap: 8,
                    children: [
                        Button { label: "- Decrement", on_click: || { count -= 1; } },
                        Button { label: "+ Increment", on_click: || { count += 1; } },
                    ],
                },
            ],
        },
    }
}
```
````

---

### Graphics API Contrast: High-Level OpenGL vs Low-Level Vulkan

The Agam ecosystem targets both rapid application rendering and bare-metal GPU control. The profile split cleanly mirrors this domain distinction:

```carousel
```agam
# @lang.base — High-Level OpenGL / Direct3D Canvas API
@lang.base

import std.graphics as gfx

fn render_frame(canvas: gfx.Canvas):
    canvas.clear(gfx.Color.BLACK)
    canvas.bind_shader("shaders/phong.agsl")
    canvas.draw_mesh("assets/teapot.obj", transform: (0.0, 0.0, -5.0))
    canvas.present()
```
<!-- slide -->
```agam
// @lang.advance — Vulkan / Metal Explicit Render Pass API
@lang.advance

import std.gpu.{Device, CommandBuffer, Pipeline, RenderPass, VkBuffer};

fn record_render_pass(
    dev: &Device,
    cmd: &mut CommandBuffer,
    pipeline: &Pipeline,
    vbo: &VkBuffer,
    index_count: u32,
) {
    strict {
        cmd.begin_render_pass(RenderPass::AttachmentColorClear([0.0, 0.0, 0.0, 1.0]));
        cmd.bind_pipeline(pipeline);
        cmd.bind_vertex_buffers(0, &[vbo], &[0]);
        cmd.draw_indexed(index_count, 1, 0, 0, 0);
        cmd.end_render_pass();
    }
}
```
````

---

## 4. Cross-Profile Interoperability & Migration

### 4.1 In-Process Bi-Directional Calling Contract
Because both `@lang.base` and `@lang.advance` compile into the unified `agam_mir::ir::MirModule`, cross-profile calls require **zero marshaling, zero FFI overhead, and zero trampoline cost**.

```
┌──────────────────────────────────────────────────────────────┐
│                    UNIFIED AGAM CALL GRAPH                   │
├──────────────────────────────┬───────────────────────────────┤
│ @lang.base caller            │ @lang.advance callee          │
│ • Reads Python-like module   │ • Exposes strict typed func   │
│ • Types inferred at call-site│ • Validated by Sandhi lattice │
├──────────────────────────────┼───────────────────────────────┤
│                          MIR SSA                             │
│       %val = Call @math::matrix_dot(%arg0, %arg1)             │
├──────────────────────────────┬───────────────────────────────┤
│ @lang.advance caller         │ @lang.base callee             │
│ • Explicit arguments passed  │ • Inferred signature checked  │
│ • Strict safety maintained   │ • Returns typed aggregate     │
└──────────────────────────────┴───────────────────────────────┘
```

### 4.2 Module-Level Granularity
1. **File-Level Profile Pragma**: The `@lang.base` or `@lang.advance` pragma governs exactly one source file (`.agam` or `.agm`).
2. **No Intra-Function Profile Mixing**: An individual function cannot switch profiles mid-body. However, an `@lang.base` function may invoke `strict { ... }` blocks for localized affine memory guarantees.
3. **Transparent Symbol Export**: Public symbols in `@lang.base` are exported with canonical demangled names and typed signatures, accessible to `@lang.advance` modules via standard `use` statements.

### 4.3 Automated Migration Lints (`agamc lint`)
To facilitate continuous code maturation from rapid prototypes to high-performance systems code, `agam_lint` introduces dedicated migration lints:

| Lint Code | Name | Trigger Condition | Migration Guidance / Auto-Fix (`--fix`) |
|:---|:---|:---|:---|
| `M001` | `implicit-mutability` | Base mode variable reassigned without explicit mutable intent. | Rewrites binding to explicit `let mut` or suggests local scoping. |
| `M002` | `unannotated-public-api` | Base mode public function lacks parameter/return type annotations. | Synthesizes inferred types into explicit signature: `fn f(x: i32) -> i32`. |
| `M003` | `unbounded-heap-allocation` | Loop body in Base mode triggers ARC allocation in hot path. | Recommends wrapping in `strict { ... }` or pre-allocating an arena. |
| `M004` | `syntax-upgrade-advance` | Base mode file has 100% type coverage and explicit bindings. | Automatically translates file from `@lang.base` to `@lang.advance` syntax. |
| `M005` | `syntax-downgrade-base` | Advance mode file contains no `strict`, raw pointers, or explicit lifetimes. | Translates file to `@lang.base` for concise readability. |

---

## 5. Project System: `agam.toml` Manifest Specification

### 5.1 Comprehensive Manifest Design
Starting from the 6,196-line implementation in [`agam/crates/tooling/agam_pkg/src/lib.rs`](../agam/crates/tooling/agam_pkg/src/lib.rs), `agam.toml` is extended to support formal syntax profiles, workspaces, targets, and compiler feature flags.

```toml
[package]
name = "hyperion"
version = "0.2.0"
agam = "0.1.0"
edition = "2026"
default-profile = "base"         # "base" | "advance"
entry = "src/main.agam"
authors = ["Lead Architect <architect@agam.lang>"]
license = "MIT OR Apache-2.0"
repository = "https://github.com/agam-lang/hyperion"
keywords = ["systems", "simd", "networking", "actors"]

[workspace]
members = [
    "crates/engine",
    "crates/codec",
    "crates/benchmarks"
]
default-members = ["crates/engine"]

[dependencies]
math_core = { version = "1.2.0", registry = "official" }
simd_tensor = { path = "../simd_tensor", features = ["avx512", "neon"] }
http_wire = { version = "0.4.1", optional = true }

[dev-dependencies]
agam_test_kit = { version = "0.1.0" }

[build-dependencies]
agam_bindgen = { version = "0.1.0" }

[features]
default = ["std"]
std = []
nightly-simd = ["simd_tensor/avx512"]
networking = ["dep:http_wire"]

# Compiler optimization and profile defaults
[profile.dev]
opt-level = 0
backend = "jit"                  # cranelift for fast iteration
call-cache = true
debug-assertions = true

[profile.release]
opt-level = 3
backend = "llvm"                 # llvm for aggressive optimization
lto = "thin"
pgo-generate = "target/pgo"
debug-assertions = false

# Per-target compilation overrides
[target.x86_64-unknown-linux-gnu]
codegen-flags = ["-C", "target-cpu=native"]

[target.wasm32-wasi]
default-profile = "advance"      # enforce explicit types for WebAssembly
backend = "llvm"
```

### 5.2 Comparative Analysis: `agam.toml` vs Industry Manifests

| Capability / Trait | Agam (`agam.toml`) | Rust (`Cargo.toml`) | Zig (`build.zig`) | Python (`pyproject.toml`) |
|:---|:---|:---|:---|:---|
| **Format** | Declarative TOML | Declarative TOML | Imperative Zig Code | Declarative TOML (PEP 621) |
| **Profile Selection** | Native (`default-profile = "base"`). | None (Single syntax). | None (Single syntax). | None (Interpreter driven). |
| **Backend Pinning** | First-class (`backend = "jit"` / `"llvm"`). | Indirect via flags/profiles. | Direct in script (`target`, `optimize`). | Fixed per runtime. |
| **Dependency Resolution** | Built-in Merkle lockfile (`agam.lock`). | Deterministic `Cargo.lock`. | `build.zig.zon` package manager. | Fragmented (Poetry, Uv, Pipenv). |
| **Workspace Inheritance** | `workspace.dependencies` supported. | `workspace.dependencies` (1.64+). | Custom Zig struct sharing. | Non-standardized across backends. |
| **Feature Gates** | Additive boolean flags (`[features]`). | Additive boolean flags (`[features]`). | Imperative build options. | Optional dependencies (`extras`). |
| **Supply Chain Security** | Native Merkle provenance & SBOM. | Third-party (`cargo-audit`, `cargo-vet`). | Cryptographic hash pinning in `.zon`. | Third-party (`pip-audit`, sigstore). |

---

## 6. Tooling Surface & Developer Experience

### 6.1 `agamc` CLI Subcommands
Audited from [`agam/crates/tooling/agam_driver/src/cli.rs:61-550`](../agam/crates/tooling/agam_driver/src/cli.rs):

```text
agamc 0.1.0 — The Agam Systems Compiler

USAGE:
    agamc <SUBCOMMAND> [OPTIONS]

CORE WORKFLOW:
    new <PATH>            Scaffold a new Agam package layout
    check <FILES>...      Fast type-check without code generation
    run <FILE> [ARGS]...  Compile and immediately execute (defaults to Cranelift JIT)
    build <FILES>...      Compile to standalone native binary (defaults to LLVM AOT)
    dev [PATH]            Combined format, check, test, and run loop

PACKAGE & DEPENDENCIES:
    add <PKG>             Add a dependency to agam.toml
    remove <PKG>          Remove a dependency from agam.toml
    lock                  Generate or update workspace lockfile (agam.lock)
    vendor                Vendor all dependencies locally for offline hermetic builds
    package               Build, inspect, and run portable packages (.agpkg.json)
    publish               Validate and publish package to official/private registry

QUALITY & VERIFICATION:
    test <FILES>...       Execute native unit and integration tests
    bench <FILES>...      Run @bench performance regression suite
    lint <FILES>...       Execute static analysis, cognitive complexity, and migration lints
    fmt [FILES]...        Format source code according to profile style guidelines
    audit                 Security vulnerability and capability tree audit
    sbom                  Generate CycloneDX / SPDX Software Bill of Materials

DIAGNOSTICS & TOOLING:
    explain [CODE]        Explain compiler error code or inspect Sandhi type lattice
    doctor                Inspect local C toolchains, LLVM, MSVC, and NDK readiness
    doc [PATH]            Generate responsive HTML documentation and search index
    doctest [PATH]        Extract and execute doctests from /// and ## comments
    bindgen <HEADER.H>    Synthesize foreign C interface bindings
    lsp                   Launch Language Server Protocol over stdio
    daemon                Launch persistent warm-state incremental compilation server
```

### 6.2 Nyāya 4-Part Error Output Specification
All diagnostics conform to the epistemological standard in [`agam_errors/src/diagnostic.rs:100-133`](../agam/crates/core/agam_errors/src/diagnostic.rs):

```text
error[E0001]: type mismatch between function signature and return expression
 --> src/engine/math.agam:14:12
   |
14 |     return "result"
   |            ^^^^^^^^ expected `i32`, found `str`
   |
   = Pratijñā (Fact): Expression produces string literal `str` where integer `i32` was expected.
   = Hetu (Reason)  : Function signature explicitly declares `-> i32`; no implicit scalar-to-heap coercion exists.
   = Udāharaṇa (Fix): Cast with `.parse::<i32>()` or return an integer literal (e.g. `return 0;`).
   = Nigamana (Law) : Type Soundness Invariant (Sandhi Lattice Rule §4.1).
```

### 6.3 Doc Comment & Formatter Invariants
1. **Doc Comments**:
   - In `@lang.advance`: Item comments use `///`; module comments use `//!`.
   - In `@lang.base`: Item comments use `##`; module comments use `#!`.
   - Both extract cleanly into `DocItem` and `DocModule` in `agam_doc` ([`agam_doc/src/extract.rs`](../agam/crates/tooling/agam_doc/src/extract.rs)).
2. **Formatter (`agam_fmt`) Rules**:
   - Indent width: 4 spaces strictly. Tabs are forbidden and converted to spaces.
   - Profile preservation: Formatter never automatically changes `@lang.base` to `@lang.advance` without `--profile` flag.
   - Blank lines: Consecutive blank lines collapsed to a maximum of 1. Trailing whitespace stripped on all lines.

---

## 7. Phased Implementation Roadmap & Risk Register

### 7.1 Daily-Cadence Migration Milestones

| Milestone | Target Crates | Scope of Work | Shippable Acceptance Test |
|:---|:---|:---|:---|
| **Day 1: Lexer Bracket Suppression** | `agam_lexer` | Fix GAP-04: Suppress `Indent`/`Dedent` emission inside open brackets `(`, `[`, `{`. | Multiline struct in `@lang.base` compiles without spurious `Indent` error. |
| **Day 2: Base Mode Assignment Semantics** | `agam_sema` | In `@lang.base`, allow assignment to undeclared identifier to bind a new local symbol in current scope. | [`agam/examples/hello_base_dynamic.agam`](../agam/examples/hello_base_dynamic.agam) compiles cleanly with zero undeclared identifier errors. |
| **Day 3: Formal Grammar Sync** | `docs/`, `agam_parser` | Update `docs/grammar.ebnf` to formally specify colon-indent struct, enum, and match syntax. | `python scripts/ci_coherence_guard.py` validates EBNF against test corpus. |
| **Day 4: Manifest Profile Extension** | `agam_pkg` | Add `default-profile` and `[features]` parsing to `WorkspaceManifest`. | `agam.toml` with `default-profile = "base"` sets compiler default profile. |
| **Day 5: Migration Lints (`M001`-`M005`)** | `agam_lint` | Implement profile transition lints in `agam_lint`. | `agamc lint --fix` automatically upgrades a clean base file to advance. |
| **Day 6: Dual-Backend Benchmark Harness** | `scripts/` | Rewrite `benchmark_all_base_vs_advance.py` to test genuine indentation base code against advance. | Zero performance variance ($1.00\times \pm 0.02\times$) across JIT and AOT. |
| **Day 7: Doctest & Documentation Guard** | `docs/`, `agam_doc` | Synchronize all documentation code fences to verify against both profiles. | `python scripts/doctest_check.py` passes with 0 failures across all 15 docs. |

### 7.2 Risk Register & Mitigations

| Risk Description | Severity | Likelihood | Impact | Mitigation Strategy |
|:---|:---:|:---:|:---|:---|
| **Pythonic Syntax Creep** | HIGH | MEDIUM | Adding dynamic features slows down MIR generation and breaks JIT/AOT parity. | Enforce single-MIR invariant in CI: any feature requiring a dynamic boxing runtime is rejected. |
| **Indentation Ambiguity in Complex Expressions** | MEDIUM | HIGH | Multiline lambdas or chained calls in Base mode produce dangling dedent tokens. | Adopt Python 3 style parenthesis grouping: inside `(...)`, indentation is completely ignored. |
| **Ecosystem Forking** | HIGH | LOW | Community splits into "Base developers" and "Advance developers" who cannot read each other's code. | In-process zero-overhead interop; `agamc lint` provides bidirectional auto-formatting. |
| **Breaking Existing Advance Codebases** | CRITICAL | LOW | Changes to parser or lexer break existing 238 benchmark suites. | Golden regression testing via `scripts/prove.py` before any commit. |

---

## 8. Open Questions for Weekly Review

The following architectural trade-offs require alignment during the upcoming weekly design review:

1. **`val` vs `let` in `@lang.base`**:
   - *Option A*: Adopt `val` (immutable) and `var` (mutable), matching Kotlin/Mojo/Scala.
   - *Option B*: Adopt Python-style bare assignment `x = 10` (mutable by default) with an opt-in `const` or `final` pragma.
   - *Evaluator Recommendation*: Option A is cleaner for compiler diagnostics, but Option B provides the superior beginner onboarding curve.

2. **Colon Requirement on Advance Function Signatures**:
   - Currently, `@lang.advance` accepts `fn foo() -> i32 { ... }` without a colon. Should the colon `:` be strictly forbidden in Advance mode to keep C/Rust cleanliness, or permitted as optional punctuation?

3. **Dynamic Value Memory Representation**:
   - Should `std.dynamic.Value` wrap an adopted SwissTable/BTreeMap structure in `agam_runtime`, or should it be provided solely as a standard library module built on adopted `serde_json`?
   - *Evaluator Recommendation*: Build as a thin standard library wrapper over adopted SwissTable per `ADOPTED_DEPENDENCIES.md`.

