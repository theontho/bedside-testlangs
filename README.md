# bedside-testlangs

The language shootout behind [bedside](https://github.com/theontho/bedside):
the same system-stats daemon and TUI written in Zig, C, C++, Go, Odin, Nim,
Swift, Objective-C, Python, TypeScript, Java, Kotlin, C#, Common Lisp and
Rust, with the harness and measurements used to choose between them. Rust
won and became bedside; this repository keeps the comparison.

It was split out of the bedside repository on 2026-12-11 with its full git
history, so `git log` and `git blame` here go back to the first port. Paths
are unchanged from bedside (`testlangs/...`), so work based on bedside's tree
applies here as is.

## Layout

| path | what |
|---|---|
| `testlangs/<lang>/` | one port per language; each builds and tests on its own (see its README) |
| `testlangs/rust/` | a frozen copy of the Rust port as it was when the shootout ran (bedside itself has moved on) |
| `testlangs/parity/` | the parity harness: a fake daemon and the output comparison across ports |
| `tools/shootout/` | measurement scripts: build times and disk use, idle cost, latency, TUI cost, lines of code |
| `docs/SHOOTOUT.md` | the write-up and results; raw data in `docs/shootout/` |
| `docs/PARITY.md`, `docs/COMPARISON.md`, `docs/BENCHMARKS.md` | the parity audit, the Zig vs Rust comparison, and the optimization benchmarks |

## Website

The shootout pages are published from bedside, not from here:
[theontho.github.io/bedside/shootout.html](https://theontho.github.io/bedside/shootout.html)
(`site/` in bedside, built from bedside's `docs/shootout/`). A new
measurement round lands its CSVs and page changes in bedside.

## Status

The ports are frozen: they get no new features, but they must keep building
and passing their own unit tests (`.github/workflows/testlangs.yml`). New
work here is ports to new platforms (such as Windows) and new measurement
rounds.

## License

See [LICENSE](LICENSE).
