# Wickra Terminal examples — R

Two scripts on `wkterm_new` and `wkterm_command`, without a JSON package: the config is
pasted together and the last price read out with a regular expression. They run with any
installed `wickraterminal`. For the [package](../../bindings/r) and the core of this
checkout:

```bash
cargo build -p wickra-terminal-c --release
export WKTERM_INC="$PWD/bindings/c/include" WKTERM_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKTERM_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/synth_terminal.R
Rscript examples/r/time_machine.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `synth_terminal.R` | Twenty ticks of the synthetic feed, then the version and the raw frame. |
| `time_machine.R` | Prices 100 to 105 as a `Replay` source; `Seek` goes back to the second trade, one more `Tick` forward again. |
