# Wickra Terminal examples

Two scenarios, in every language.

- **Synthetic feed**: a terminal with one chart panel over `Synth`, seed 1. Subscribe to
  BTC/USDT, tick twenty times, print the frame.
- **Time-machine**: six trades at 100 to 105 as a `Replay` source. Play them, ask where
  the replay stands, `Seek` back to index 2, tick forward again.

The page under [`wasm/`](wasm) shows the second one only. The programs of every binding
are run in CI, not merely compiled.

## Rust — `examples/rust/`

```bash
cargo run -p wickra-terminal-example
cargo run -p wickra-terminal-example --bin time_machine
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Builds a `Config` in Rust types and ticks it; only the last frame is asked for as JSON. |
| `src/bin/time_machine.rs` | Rewinds twice, through `command_json` and through the typed methods. |
| `src/bin/throughput.rs` | The loop without a language boundary that [BENCHMARKS.md](../BENCHMARKS.md) measures the bindings against. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-terminal-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `synth.c` | Synthetic feed, with the return code of every tick checked. |
| `time_machine.c` | Time-machine. |
| `terminal.cpp` | Synthetic feed over the RAII class of `wickra_terminal.hpp`. |

The other files there are tests of the C ABI: [`c/README.md`](c/README.md).

## C# — `examples/csharp/`

| Example | What it does |
| --- | --- |
| `Program.cs` | Synthetic feed; hands over to the second file when called with `time-machine`. |
| `TimeMachine.cs` | Time-machine, reading the frames with `System.Text.Json`. |

## Go — `examples/go/`

| Example | What it does |
| --- | --- |
| `synth_terminal.go` | Synthetic feed; `go run . time-machine` takes the other one. |
| `time_machine.go` | Time-machine. |

## R — `examples/r/`

| Example | What it does |
| --- | --- |
| `synth_terminal.R` | Synthetic feed. |
| `time_machine.R` | Time-machine; the last price comes out of the frame by regular expression. |

## Java — `examples/java/`

| Example | What it does |
| --- | --- |
| `SynthTerminal.java` | Synthetic feed. |
| `TimeMachine.java` | Time-machine, in a `try` with the terminal as its resource. |

## Python — `examples/python/`

```bash
maturin develop --release -m bindings/python/Cargo.toml
python examples/python/synth_terminal.py
```

| Example | What it does |
| --- | --- |
| `synth_terminal.py` | Synthetic feed. |
| `time_machine.py` | Time-machine. |

## Node.js — `examples/node/`

`package.json` there takes `wickra-terminal` from `../../bindings/node`, so the addon is
built first:

```bash
( cd bindings/node && npm install && npm run build )
cd examples/node && npm install && node synth_terminal.js
```

| Example | What it does |
| --- | --- |
| `synth_terminal.js` | Synthetic feed. |
| `time_machine.js` | Time-machine. |

## WASM — `examples/wasm/`

| Example | What it does |
| --- | --- |
| `index.html` | Time-machine with two buttons, *Play the recording* and *Rewind to trade 2*. |

It needs `wasm-pack` and a web server; both commands are in
[`wasm/README.md`](wasm/README.md).

## Example datasets

There are none to download: the walk comes out of its seed, and the six trades are
written in each program. For something longer to replay, take
[`golden/replay/pairwise.json`](../golden/replay/pairwise.json): eighty trades in two
markets, recorded for the parity tests.

## Building the native library

C, Go, C#, Java and R load `wickra_terminal`, the C ABI. The README in each of those
folders says where its program looks for it:

```bash
cargo build --release -p wickra-terminal-c
```
