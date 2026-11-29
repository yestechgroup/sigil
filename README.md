# sigil

> [!IMPORTANT]
> **This repository is archived. sigil now lives in
> [yestechgroup/pherolang](https://github.com/yestechgroup/pherolang).**
> The code was imported at this repository's last commit, `0e1e4b1`
> (Epic RN, [yestechgroup/pherolang#391](https://github.com/yestechgroup/pherolang/issues/391);
> [ADR 0012](https://github.com/yestechgroup/pherolang/blob/main/docs/adr/0012-rune-is-an-in-tree-surface.md)).
> `.rosetta` is a first-class Phero Lang surface there. This repository is
> read-only: open issues and pull requests against pherolang.
>
> | Here | In pherolang |
> |---|---|
> | `sigil-syntax` (parser, lowering) | `phero-syntax` (`phero_syntax::rune::parse_rune`, `format_rune`) |
> | `sigil-model` | `crates/phero-rune-model` |
> | `sigil-resolve` | `crates/phero-rune-resolve` |
> | `sigil-diag` | `crates/sigil-diag` (staged: spans moved to `phero-parser`, codes to the `phero-diagnostics` registry) |
> | `sigil-cli` (`sigil check`/`model`) | `pherolang check` / `pherolang ir [--exact]` / `pherolang fmt` (`phero_driver::rune`) |
> | `sigil-lsp` | `pherolang lsp` (`crates/phero-lsp`) and the VS Code extension in `editors/vscode` |
> | `tests/` conformance and oracle fixtures, the CDM snapshot | `tests/rune/` |
> | `scripts/oracle_compare.py`, `scripts/fetch-cdm.sh` | `scripts/rune/` |
> | `tools/oracle-dumper` | `tools/rune-oracle-dumper`, run by the `scripts/ci-local.sh rune-oracle` deep gate |
> | `docs/` | `docs/rune/` |

A native-Rust toolchain for the [Rune DSL](https://rune.finos.org) — the
language of `.rosetta` files used by the FINOS
[rune-dsl](https://github.com/finos/rune-dsl) project (formerly Rosetta).

Sigil treats the Java implementation as the **behavioural oracle** and
reproduces Rune's semantics on native Rust foundations: a spanned AST from a
[chumsky](https://crates.io/crates/chumsky) parser, a parser-independent
semantic model mirroring Rune's Ecore metamodel, name resolution matching
Xtext scoping rules, and a canonical JSON model dump compared
differentially against the Java implementation.

See [docs/compatibility.md](docs/compatibility.md) for the concept matrix,
milestones and diagnostic codes. Embedding the crates as a library (e.g.
pinned by git rev)? See [docs/api-stability.md](docs/api-stability.md) for
the compatibility boundary and pinning expectations.

## Status

- **Milestone 1 (model + resolution)**: parses all 31 `.rosetta` files in the
  rune-dsl repository; resolves type/annotation references across files with
  Xtext-faithful scoping; diagnostics with real source spans.
- **Milestone 2 (expressions)**: full expression grammar with a
  parser-independent IR, precedence-faithful parsing, a pretty-printer with
  proptest round-trip verification, and type-level `condition` support.
- **Milestone 2.5 (functions, rules, reports)**: `func` (inputs/output/
  aliases/operations/post-conditions/dispatch), `reporting`/`eligibility
  rule`, `report`, `rule source`, `schema`, `body`/`corpus`/`segment`,
  `metaType` — with function-scoped name resolution mirroring the Java
  implementation. `W0001` is retired; the full language surface parses.
- **Milestone 3 (LSP)**: `sigil-lsp` on `lsp-server` — incremental sync,
  publishDiagnostics, documentSymbol, cross-file definition, hover,
  context-aware completion, references, workspace symbols; VS Code
  extension in `editors/vscode`; see [docs/lsp.md](docs/lsp.md).
- **Differential testing**: 6 oracle fixtures (incl. an 88-condition
  expression corpus) match the Java implementation's resolved EMF model
  exactly.

## Workspace

| Crate | Purpose |
| --- | --- |
| `sigil-diag` | spans, source files, diagnostics |
| `sigil-syntax` | chumsky parser → spanned AST → lowering |
| `sigil-model` | semantic model (Ecore-mirroring IR, parser-free) |
| `sigil-resolve` | symbol tables, scoping, resolution diagnostics |
| `sigil-cli` | the `sigil` binary |

## Usage

```sh
cargo run -p sigil-cli -- parse model.rosetta   # syntax check
cargo run -p sigil-cli -- check model.rosetta   # parse + resolve
cargo run -p sigil-cli -- model  model.rosetta  # canonical model JSON
```

## Tests

```sh
cargo test                      # unit + conformance corpus
UPDATE_EXPECT=1 cargo test -p sigil-cli --test conformance   # regenerate fixtures
```

## Benchmarks

```sh
cargo bench
```

Criterion benchmarks covering the pipeline stages (`parse`, `lower`,
`resolve`, and the full `model` pipeline — parse + lower + resolve +
canonical JSON, i.e. what `sigil model` does) and the language server's
full-workspace reanalysis path (one `didChange` → re-parse + re-resolve of
every document; see [docs/lsp.md](docs/lsp.md)). Inputs: the vendored
rune-dsl "hero model" (`crates/sigil-cli/benches/data/hero-model/`) and a
synthetic generated 7.3k-line model
(`crates/sigil-cli/benches/data/synthetic/`).

Baseline medians from one development machine (Intel Xeon Gold 6140,
Linux, rustc 1.98) — absolute numbers are hardware- and load-dependent;
treat them as an order-of-magnitude reference only. CI runs benchmarks
non-blocking with a reduced sample size, purely for regression eyeballing.

| Benchmark | Input | Median |
| --- | --- | --- |
| `hero_model/parse` | 2 files, 158 lines | ~15 ms |
| `hero_model/lower` | 2 files | ~31 µs |
| `hero_model/resolve` | 2 files + builtin library | ~11 ms |
| `hero_model/model` | 2 files, full pipeline | ~30 ms |
| `synthetic_large/parse` | 1 file, 7,326 lines | ~110 ms |
| `synthetic_large/lower` | 1 file | ~1.4 ms |
| `synthetic_large/resolve` | 1 file + builtin library | ~23 ms |
| `synthetic_large/model` | 1 file, full pipeline | ~192 ms |
| `lsp_did_change_reanalysis/2_files` | 2 files, ~260 lines | ~20 ms |
| `lsp_did_change_reanalysis/12_files` | 12 files, ~1,460 lines | ~90 ms |

## Oracle (differential testing)

Requires a JDK (21) and Maven. The dumper loads `.rosetta` files with the
official Java implementation (`com.regnosys.rosetta` 9.58.1 from Maven
Central, builtins included) and dumps a normalized JSON view of the EMF
model; `scripts/oracle_compare.py` diffs it against `sigil model`.

```sh
cargo build -p sigil-cli
python3 scripts/oracle_compare.py tests/oracle/*.rosetta
```

The first run downloads the Maven dependency tree (~600 jars, several
minutes). Known oracle-version caveats are documented in
[docs/compatibility.md](docs/compatibility.md).

## License

Apache-2.0. The embedded builtin `.rosetta` files
(`crates/sigil-resolve/builtin/`) and the vendored grammar
(`docs/reference/`) come from the FINOS rune-dsl project (Apache-2.0).
