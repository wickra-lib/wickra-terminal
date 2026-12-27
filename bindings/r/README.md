<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Terminal — the data-driven streaming trading terminal: one core in ten languages, a native TUI and a Web renderer" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/ci.svg)](https://github.com/wickra-lib/wickra-terminal/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-terminal)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/license.svg)](https://github.com/wickra-lib/wickra-terminal#license)

# Wickra Terminal — R

---

**One core. Ten languages. Two renderers — for R. `install.packages("wickraterminal", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

The state behind a trading terminal, as R data: configure panels and feeds in JSON, ask
for a frame, and get order book, tape, chart and indicators of one moment.

## Install

From r-universe:

```r
install.packages("wickraterminal", repos = "https://wickra-lib.r-universe.dev")
```

### Requirements

- R 4.1 or newer and a C toolchain (Rtools on Windows). The terminal core itself is
  fetched during the installation, or taken from the two variables below.

### Building from this repository (contributors)

```bash
cargo build -p wickra-terminal-c --release
export WKTERM_INC="$PWD/bindings/c/include"      # header directory
export WKTERM_LIB="$PWD/target/release"          # library directory
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R             # put target/release on PATH so the library loads
```

`run_tests.R` is both the behavioural suite and the golden-parity check.

In the browser (webR, r-universe's WebAssembly build) the package installs and loads, but it
cannot run: a live terminal needs sockets and a TTY, which webR has not, and every call says
so. Use it from a native R session.

## Quick start

```r
library(wickraterminal)

config <- paste0(
  '{"sources":[{"Synth":{"seed":1}}],',
  '"layout":{"panels":[{"kind":"Chart","rect":{"x":0,"y":0,"w":100,"h":100}}]}}'
)

term <- wkterm_new(config)
wkterm_command(term, '{"type":"Subscribe","source":0,"symbol":"BTC/USDT"}')
frame <- wkterm_command(term, '{"type":"Tick"}')
cat(frame, "\n")
cat(wkterm_version(), "\n")
```

### API

| Name | Returns |
|------|---------|
| `wkterm_new(config_json)` | An external pointer; raises on an invalid config |
| `wkterm_command(terminal, cmd_json)` | The frame JSON; raises on an invalid command |
| `wkterm_version()` | The library version |

The handle is an external pointer with a registered finaliser, so R's garbage
collector releases the native terminal — there is no explicit close.

### The command protocol

From R the terminal is mostly a way to look into a recording: `Seek` to a point, `Tick`,
read the panels, plot them yourself. `wkterm_command` knows the same nineteen commands
as every other binding. How often a script needs them:

| Command | Effect |
|---------|--------|
| `Seek`, `Tick`, `ReplayPosition` | in the loop: go to an event, take a step, see how many are left |
| `Subscribe`, `SetFocus`, `SetTimeframe`, `AddIndicator`, `AddPanel` | once at the top, unless the config string says it already |
| `Feed`, `FeedDerivatives` | once per row, when the data comes out of a data frame of yours |
| `ListIndicators` | in the console, to find the name and the parameters of an indicator |
| `AddSource`, `RemoveSource`, `Unsubscribe`, `RemoveIndicator`, `RemovePanel`, `MovePanel` | seldom: a new `wkterm_new` with another config is as short |
| `SetRecording`, `ExportRecording` | for a live feed you want to analyse later; `writeLines` saves the answer |

What each one carries is in
[RENDERERS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/RENDERERS.md#the-data-driven-boundary).

### Cross-language equality

`run_tests.R` compares the frame of the recorded feed with
[`golden/expected/`](https://github.com/wickra-lib/wickra-terminal/tree/main/golden/expected),
which Rust wrote.

## Benchmark

22.4 µs per tick, 7.5 more than Rust: that is R's interpreter around the call, not the
call. 44 700 frames a second remain. The harness is in `benchmarks/`, the table in
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/BENCHMARKS.md).

## Documentation

- **R API page:** <https://terminal.wickra.org/api/r>
- **Examples:** [`synth_terminal.R` and `time_machine.R`](https://github.com/wickra-lib/wickra-terminal/tree/main/examples/r)
- **State and bars behind a frame:** [STREAMING.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/STREAMING.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-terminal/blob/main/SECURITY.md>.

## Disclaimer

This software is provided "as is", without warranty of any kind. It is a research
and engineering tool, **not financial advice**. Trading carries risk of loss. Run
in paper mode and against exchange testnets, and review the code before risking
real capital.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-terminal/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-terminal/blob/main/LICENSE-MIT) at your option.
