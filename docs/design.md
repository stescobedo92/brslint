# `brslint` Design Specification

## Overview
`brslint` is a high-throughput Rust static analyzer and autofixer written **100% in Blood** with zero external dependencies beyond Blood `std`.

## Performance Architecture
1. **Zero-copy file mapping & fallback:** Files are mapped read-only via `std.sys.Fs.mmap_ro_os` (`std.ReadMap`, closed immediately via linear consumption) with fallback to `std.sys.Fs.read` for empty files or virtual filesystems (`MemFs`).
2. **SWAR byte-level lexer:** Tokens are scanned directly from `[u8]` slices using 8-byte `std.bytes.load_u64_le` fast paths (`@overflow(wrap)`) into a flat SoA `TokenStream` (`kinds`, `starts`, `lens`, `flags`) with zero string allocation per token.
3. **Resilient structural arena parser:** Parses items, attributes (`#[cfg(test)]`, `#[test]`, `#[repr(C)]`, `#[allow(...)]`), scopes, control-flow blocks, calls, macros, and comparisons on flat token indices without heap-allocated recursive AST nodes, synchronizing cleanly around arbitrary Rust macro invocations.
4. **Lazy line/column resolution:** Clean files only count newlines via `std.bytes.count_byte`; `LineIndex` (`Vec<u32>` offsets + binary search) is built strictly for files that report diagnostics.
5. **Work-stealing parallelism:** Multi-file runs fan out across CPU cores using `std.tasks.par_map_dynamic` over `std.tasks.PoolTasks`.

## Rule Set
| Code | Name | Autofix | Description |
|---|---|---|---|
| `R001` | `unsafe-missing-safety` | No | `unsafe fn`, `unsafe impl`, or `unsafe { ... }` without a preceding `// SAFETY:` or `/// # Safety` comment |
| `R002` | `unwrap-in-prod` | No | `.unwrap()` outside test code (`#[test]`, `#[cfg(test)]`, `tests/`) |
| `R003` | `dbg-macro` | Yes | `dbg!(expr)` macro left in source |
| `R004` | `todo-macro` | No | `todo!(...)` or `unimplemented!(...)` outside test code |
| `R005` | `redundant-bool-cmp` | Yes | Comparison with `true` or `false` (`x == true`, `false != x`) |
| `R006` | `redundant-clone` | Yes | `.clone()` on primitive literals or parenthesized shared references `(&x).clone()` |
| `R007` | `self-comparison` | No | Pure identical LHS and RHS in comparison (`x == x`) |
| `R008` | `empty-block` | No | Empty `if`, `else`, `loop`, `while`, or `for` block with no comment inside |
| `R009` | `println-in-lib` | No | `println!` / `eprintln!` in library modules (outside `main.rs`, `build.rs`, `bin/`, and tests) |
| `R010` | `naming-convention` | No | Enforces `snake_case` (`fn`/`mod`), `UpperCamelCase` (`struct`/`enum`/`trait`/variants), and `SCREAMING_SNAKE_CASE` (`const`/`static`), skipping `extern` and `#[repr(C)]` |
| `R011` | `needless-return` | Yes | Trailing `return expr;` at the end of a function body |
| `R012` | `double-negation` | No | Double logical negation `!!expr` |

## CLI & Exit Codes
- `brslint [PATHS...] [--json] [--fix] [--stats] [--deny-warnings] [--select RULES] [--ignore RULES] [--no-gitignore]`
- Exit `0`: clean or warnings-only (when `--deny-warnings` is not set).
- Exit `1`: I/O or CLI error, or diagnostics present with `--deny-warnings`.
- Exit `2`: CLI usage error (`cli.report`).
