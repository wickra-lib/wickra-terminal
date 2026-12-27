# Wickra Terminal examples — Go

A single `main` package: without an argument it prints a frame of the synthetic feed,
with `time-machine` it rewinds a recording. `go.mod` replaces the published module with
the [Go binding](../../bindings/go) of this checkout, and that one looks for its library
in a folder of its own:

```bash
cargo build -p wickra-terminal-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_terminal.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go
go run .
go run . time-machine
```

## The examples

| Example | What it does |
|---------|--------------|
| `synth_terminal.go` | `main`: picks the scenario, or ticks seed 1 twenty times and prints the last frame. |
| `time_machine.go` | Plays six trades, asks for `ReplayPosition`, seeks back to index 2 and goes on from there. |
