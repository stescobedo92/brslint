# `brslint`

An extremely fast Rust linter and safe autofixer written **100% in Blood** with zero external dependencies beyond Blood's standard library.

## Features
- **Zero-copy file I/O:** Memory-maps Rust source files read-only via `std.sys.Fs.mmap_ro_os` (`std.ReadMap`), with clean fallback for empty/virtual files.
- **SWAR byte-level lexer:** Scans `[u8]` directly using 8-byte `std.bytes.load_u64_le` fast paths into a flat SoA `TokenStream` (no per-token string allocations). Correctly handles raw strings (`r#"..."#`), byte/C strings (`b"..."`, `c"..."`), lifetimes (`'a`, `'static`), and nested block comments (`/* /* ... */ */`).
- **Flat arena structural AST:** Parses items, attributes (`#[cfg(test)]`, `#[test]`, `#[repr(C)]`, `#![allow(...)]`, `#[allow(...)]`), scopes, blocks, calls, macros, and comparisons into a contiguous `AstArena` (`Vec<AstNode>`), staying resilient across arbitrary Rust macros.
- **Lazy line resolution:** Clean files only count newlines via `std.bytes.count_byte`; `LineIndex` binary-search tables are built only when a file has diagnostics.
- **Work-stealing multi-core execution:** Fans out files across CPU cores via `std.tasks.par_map_dynamic` (`std.tasks.PoolTasks`).
- **Atomic safe `--fix`:** Converges nested autofixes in memory and replaces files atomically via `std.sys.Fs.write_atomic`.

## Measured Performance (Native Windows x86-64)
Tested on Windows 11 (12th Gen Intel Core i9-12900K) with the release `brslint.exe` binary over **400 Rust files** (**278,400 lines**, **6.03 MiB** total, full directory walk + `mmap` + lexing + AST parsing + 12 rules; 24 rules supported since `0.2.0`):
- **Elapsed:** `32.16 ms` – `39.08 ms`
- **Throughput:** **154.37 – 187.63 MiB/s**, **7.12M – 8.66M lines/s**, **10,233 – 12,438 files/s**

## Rules
| Code | Name | Default | Autofix | Description |
|---|---|---|---|---|
| `R001` | `unsafe-missing-safety` | On | No | `unsafe fn`, `unsafe impl`, or `unsafe { ... }` missing a preceding `// SAFETY:` or `/// # Safety` comment |
| `R002` | `unwrap-in-prod` | On | No | `.unwrap()` outside test code (`#[test]`, `#[cfg(test)]`, `tests/`) |
| `R003` | `dbg-macro` | On | Yes | `dbg!(expr)` macro left in source (`dbg!(a + b)` -> `(a + b)`) |
| `R004` | `todo-macro` | On | No | `todo!(...)` or `unimplemented!(...)` outside test code |
| `R005` | `redundant-bool-cmp` | On | Yes | Comparison with `true`/`false` (`x == true` -> `x`, `x == false` -> `!x`) |
| `R006` | `redundant-clone` | On | Yes | `.clone()` on literals (`42.clone()`) or shared references (`(&x).clone()`) |
| `R007` | `self-comparison` | On | No | Pure identical LHS and RHS in comparison (`x == x`, `arr[0] != arr[0]`) |
| `R008` | `empty-block` | On | No | Empty `if`, `else`, `loop`, `while`, or `for` block with no comment inside |
| `R009` | `println-in-lib` | On | No | `println!` / `eprintln!` in library code (outside `main.rs`, `build.rs`, `bin/`, and tests) |
| `R010` | `naming-convention` | On | No | `snake_case` (`fn`/`mod`), `UpperCamelCase` (`struct`/`enum`/`trait`/variants), `SCREAMING_SNAKE_CASE` (`const`/`static`), skipping `extern` and `#[repr(C)]` |
| `R011` | `needless-return` | On | Yes | Trailing `return expr;` at the end of a function body (`return expr;` -> `expr`) |
| `R012` | `double-negation` | On | No | Double logical negation `!!expr` |
| `R013` | `panic-in-prod` | On | No | `panic!(...)` outside test code (`#[test]`, `#[cfg(test)]`, `tests/`) |
| `R014` | `expect-in-prod` | Optional | No | `.expect(...)` outside test code (opt-in via `--select R014`, `--select all`, or `#[warn(clippy::expect_used)]`) |
| `R015` | `empty-expect` | On | No | `.expect("")` with an empty message string |
| `R016` | `unreachable-in-prod` | Optional | No | `unreachable!(...)` outside test code (opt-in via `--select R016`, `--select all`, or `#[warn(clippy::unreachable)]`) |
| `R017` | `assert-constant` | On | No | `assert!(true)` / `assert!(false)` / `debug_assert!(...)` with a constant boolean condition |
| `R018` | `while-true` | On | Yes | `while true { ... }` (`while true` -> `loop`) |
| `R019` | `redundant-parens` | On | Yes | Unnecessary parentheses around expressions, conditions, statements, returns, and call arguments |
| `R020` | `wildcard-imports` | On | No | Glob imports `use module::*;` (allows `use super::*;` inside test code) |
| `R021` | `broad-allow` | On | No | Broad `#![allow(warnings)]`, `#![allow(all)]`, or `#[allow(clippy::all)]` attributes |
| `R022` | `missing-panic-reason` | On | No | `#[should_panic]` without `expected = "..."` |
| `R023` | `hardcoded-path` | On | No | Hardcoded absolute filesystem paths in string literals (e.g. `C:\Users\...`, `/Users/...`, `/home/...`) |
| `R024` | `todo-comment` | On | No | `TODO`, `FIXME`, and `HACK` notes in line or block comments |

Suppressions work with `#![allow(...)]` and `#[allow(...)]` using either `brslint` codes/names (`R002`, `unwrap-in-prod`) or common Clippy/rustc aliases (`clippy::unwrap_used`, `clippy::dbg_macro`, `non_snake_case`, etc.). Optional rules (`R014`, `R016`) can be enabled via `--select R014,R016`, `--select all`, or in-source `#[warn(...)]` / `#[deny(...)]` attributes.

## Usage
```sh
brslint [OPTIONS] [PATH]...

Options:
      --json            Output diagnostics and stats as JSON
      --fix             Apply safe automatic fixes atomically
      --stats           Report throughput statistics (files/s, lines/s, MB/s)
  -D, --deny-warnings   Exit with code 1 when any diagnostics are found
      --no-gitignore    Disable .gitignore filtering during traversal
      --select <RULES>  Enable only listed rules (codes or names)
      --ignore <RULES>  Disable listed rules (codes or names)
  -h, --help            Print help
  -V, --version         Print version
```

## Build & Verify
```sh
blood check
blood lint
blood test
blood build brslint.main -o brslint.exe
```
