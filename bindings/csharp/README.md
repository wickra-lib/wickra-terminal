<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Terminal — the data-driven streaming trading terminal: one core in ten languages, a native TUI and a Web renderer" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/ci.svg)](https://github.com/wickra-lib/wickra-terminal/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-terminal)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/nuget.svg)](https://www.nuget.org/packages/WickraTerminal)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/license.svg)](https://github.com/wickra-lib/wickra-terminal#license)

# Wickra Terminal — C#

---

**One core. Ten languages. Two renderers — for C#. `dotnet add package WickraTerminal` — prebuilt native library, no system dependencies.**

.NET bindings for the [wickra-terminal](https://github.com/wickra-lib/wickra-terminal) data-driven core, over the Wickra
C ABI hub via P/Invoke. Build a `Terminal` from a JSON config, drive it with
command JSON, read back frame view-models — the same protocol as the native TUI
and every other binding.

## Install

```bash
dotnet add package WickraTerminal
```

### Requirements

- .NET 8.0 or newer
- The native `wickra_terminal` library on the loader path (the package ships it;
  a source build stages it, see below)

### Building from this repository (contributors)

```bash
cargo build -p wickra-terminal-c            # produces the native wickra_terminal library
dotnet test bindings/csharp/WickraTerminal.Tests
dotnet run --project examples/csharp        # the runnable example
```

Tests and example take `wickra_terminal` from the Cargo target directory and put it
beside their own output.

## Quick start

```csharp
using WickraTerminal;

using var term = new Terminal(
    "{\"sources\":[{\"Synth\":{\"seed\":1}}]," +
    "\"layout\":{\"panels\":[{\"kind\":\"Chart\",\"rect\":{\"x\":0,\"y\":0,\"w\":100,\"h\":100}}]}}");

term.Command("{\"type\":\"Subscribe\",\"source\":0,\"symbol\":\"BTC/USDT\"}");
string frame = term.Command("{\"type\":\"Tick\"}");
Console.WriteLine(frame);
Console.WriteLine(Terminal.Version());
```

### API

A `Terminal` is made from a config string and lives in a `using`. `Command` returns
the frame as a string for `System.Text.Json`; a config or a command that makes no
sense throws. `Terminal.Version()` is static.

`Terminal` implements `IDisposable` and carries a finaliser, so `using` is the
intended form but a dropped handle is still reclaimed.

### The command protocol

A WPF or Avalonia window sends the same nineteen commands as the TUI. Which control
would send which:

| Command | Effect |
|---------|--------|
| `Tick` | a `DispatcherTimer`: every elapse gives the frame to redraw from |
| `Subscribe`, `Unsubscribe`, `SetFocus`, `SetTimeframe` | the symbol list and the box beside it that picks `1m` or `4h` |
| `AddPanel`, `MovePanel`, `RemovePanel` | dragging, resizing and closing a tile of the window |
| `ListIndicators`, `AddIndicator`, `RemoveIndicator` | an "add indicator" dialog: the first fills its list, the others act on the choice |
| `SetRecording`, `ExportRecording` | a record button, and *Save as*: the export is the text of the file |
| `ReplayPosition`, `Seek` | a slider under the chart, its value and its movement |
| `AddSource`, `RemoveSource` | opening and closing a feed from a menu |
| `Feed`, `FeedDerivatives` | no control at all: prices your own .NET client received |

The JSON of each is in
[RENDERERS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/RENDERERS.md#the-data-driven-boundary).

### Cross-language equality

The xUnit suite replays the feed recorded in
[`golden/`](https://github.com/wickra-lib/wickra-terminal/tree/main/golden) and wants
exactly the frame that is stored next to it.

## Benchmark

16.5 µs from `Command` to a three-panel frame, 60 700 of them a second. A display at
144 Hz asks for one every 6 900 µs. Setup and the other bindings:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/BENCHMARKS.md).

## Documentation

- **C# API page:** <https://terminal.wickra.org/api/csharp>
- **Examples:** [`Program.cs` and `TimeMachine.cs`](https://github.com/wickra-lib/wickra-terminal/tree/main/examples/csharp)
- **The fields to draw, panel by panel:** [PANELS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/PANELS.md)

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
