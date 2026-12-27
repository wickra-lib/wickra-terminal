<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Terminal — the data-driven streaming trading terminal: one core in ten languages, a native TUI and a Web renderer" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/ci.svg)](https://github.com/wickra-lib/wickra-terminal/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-terminal)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-terminal-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/license.svg)](https://github.com/wickra-lib/wickra-terminal#license)

# Wickra Terminal — Go

---

**One core. Ten languages. Two renderers — for Go. `go get github.com/wickra-lib/wickra-terminal-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

[Wickra Terminal](https://github.com/wickra-lib/wickra-terminal) is one streaming
trading-terminal core with a native **TUI** and a **Web** front-end as two
renderers of the same logic. The core folds market events into an O(1) state and
turns panels into **view-models**; every language drives it through one tiny,
data-shaped surface — a JSON config in, command JSON in, frame view-models out.
This package is the Go binding: it consumes the C ABI hub through cgo and exposes
the `Terminal` handle with the same protocol as the native TUI and every other
binding.

## Install

```bash
go get github.com/wickra-lib/wickra-terminal-go   # cgo: with a C compiler
```

The terminal core is part of that module, compiled for each platform.

### Windows needs one more step

Building works everywhere; **running** does not. The cgo directives carry
`-Wl,-rpath` on Linux and macOS, so the bundled library is found next to the
module at run time. Windows has no PE equivalent: the loader searches the
executable's directory and `PATH`, and the DLL is in neither.

A binary built against the module therefore starts and immediately exits with
`exit status 0xc0000135` — `STATUS_DLL_NOT_FOUND`, with no message naming the
library. Point Windows at the bundled directory, or copy the DLL next to your
executable:

CI cannot catch this: `ci.yml` puts the library directory on `PATH` before
running the Go tests, which is exactly the step a `go get` consumer has no reason
to take.

### Building from this repository (contributors)

```bash
cargo build -p wickra-terminal-c --release
mkdir -p bindings/go/lib/linux_amd64                 # match your GOOS_GOARCH
cp target/release/libwickra_terminal.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...
```

## Quick start

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-terminal-go"
)

func main() {
	// Build a terminal from a JSON config (a synthetic source + a chart panel).
	term, err := wickra.New(`{"sources":[{"Synth":{"seed":1}}],` +
		`"layout":{"panels":[{"kind":"Chart","rect":{"x":0,"y":0,"w":100,"h":100}}]}}`)
	if err != nil {
		panic(err)
	}
	defer term.Close()

	// Subscribe a market, then tick: the returned frame is the panels' view-models.
	term.Command(`{"type":"Subscribe","source":0,"symbol":"BTC/USDT"}`)
	frame, _ := term.Command(`{"type":"Tick"}`)
	fmt.Println(frame)
	fmt.Println(wickra.Version())
}
```

### Building from source (contributors)

This section applies to the [wickra-terminal] source repository, not to the
published module: the released module vendors the libraries and needs none of
this. It is here because the same file is the module's page on pkg.go.dev, and a
reader who arrived there should not be sent looking for directories the module
does not contain.

In a `wickra-terminal` checkout, compile the C ABI hub and stage the library into
the per-platform directory cgo links against — paths are from the repository
root:

Then, with the library on the loader path, run `go test ./...` from
`bindings/go`.

### The command protocol

`Command` takes the same nineteen commands every binding takes, and what comes back
decides how you unmarshal it:

| Command | Effect |
|---------|--------|
| `Tick`, `Seek` | a frame that moved: into a struct with a `Panels` slice, then switch on each `panel` |
| `Subscribe`, `Unsubscribe`, `SetFocus`, `SetTimeframe`, `AddSource`, `RemoveSource`, `AddIndicator`, `RemoveIndicator`, `AddPanel`, `RemovePanel`, `MovePanel` | a frame as well, already with the change; ignore it if the next `Tick` comes anyway |
| `Feed`, `FeedDerivatives` | takes in what another goroutine sent you over a channel; the event shows with the next `Tick` |
| `ReplayPosition` | no frame but `cursor` and `length`, two integers |
| `ListIndicators` | no frame but the catalogue, about 30 kB: ask once and keep it |
| `ExportRecording`, `SetRecording` | the first answers with the events as a JSON array, ready for `os.WriteFile` |

[RENDERERS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/RENDERERS.md#the-data-driven-boundary)
has their JSON.

### Cross-language equality

`go test` replays the recorded feed of
[`golden/`](https://github.com/wickra-lib/wickra-terminal/tree/main/golden) and compares
the frame with the committed one, byte for byte.

## Benchmark

16.7 µs per `Tick` with three panels, 60 000 a second, where a Rust program without
cgo needs 14.9. `go run ./benchmarks` times it; the other languages are in
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/BENCHMARKS.md).

## Documentation

- **Go API page:** <https://terminal.wickra.org/api/go>
- **Examples:** [`examples/go/`](https://github.com/wickra-lib/wickra-terminal/tree/main/examples/go), a synthetic feed and a rewound recording
- **Feeds to connect:** [SOURCES.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/SOURCES.md)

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

[wickra-terminal]: https://github.com/wickra-lib/wickra-terminal
