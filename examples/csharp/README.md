# Wickra Terminal examples — C#

One console project, `SynthTerminal.csproj`, with two scenarios behind it: a synthetic
BTC/USDT walk, and a six-trade recording that is rewound. It references the
[C# binding](../../bindings/csharp) of this checkout, which loads the library you
build first:

```bash
cargo build -p wickra-terminal-c --release
```

## Run

```bash
dotnet run --project examples/csharp -c Release
dotnet run --project examples/csharp -c Release -- time-machine
```

CI runs both on Linux, macOS and Windows.

## The examples

| Example | What it does |
|---------|--------------|
| `Program.cs` | Ticks a `Synth` source twenty times and prints the version and the last chart frame as JSON. |
| `TimeMachine.cs` | Plays prices 100 to 105, sends `Seek` to index 2 and ticks on from there, reading `last` with `System.Text.Json` after each step. |
