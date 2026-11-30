<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Terminal — the data-driven streaming trading terminal: one core in ten languages, a native TUI and a Web renderer" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/ci.svg)](https://github.com/wickra-lib/wickra-terminal/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-terminal)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/release.svg)](https://github.com/wickra-lib/wickra-terminal/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/license.svg)](https://github.com/wickra-lib/wickra-terminal#license)

# Wickra Terminal — C / C++

---

> **▶ Live demo:** the Wickra library's own 515 indicators over real Binance market data, computed live in your browser — **[live.wickra.org](https://live.wickra.org)** · zero backend, powered by `wickra-wasm`.

**One core. Ten languages. Two renderers — for C / C++. `cargo build -p wickra-terminal-c --release` — a prebuilt shared/static library plus a generated `wickra_terminal.h`, no system dependencies.**

The C ABI hub for [wickra-terminal](https://github.com/wickra-lib/wickra-terminal): a `cdylib` + `staticlib` that every
C-capable language (C, C++, C#, Go, Java, R) links against. The surface is a
tiny, JSON-shaped data API — a handle in, command JSON in, frame JSON out.

Five exports carry all ten languages. `scripts/check_binding_surface.py` asserts
in CI that each of them reaches every binding, so a language cannot quietly fall
behind the header.

Two headers ship side by side: `wickra_terminal.h` is the ABI itself, and the
optional `wickra_terminal.hpp` wraps it in a move-only RAII `Terminal` for
exception-safe C++ lifetimes. Both travel in the same release artefact, so a
consumer downloading the ABI gets the ownership layer with it.

## Install

Grab the prebuilt header + library for your platform from the
[GitHub releases](https://github.com/wickra-lib/wickra-terminal/releases) — each archive
has `wickra_terminal.h`, the C++ wrapper where the binding ships one, and the shared/static
library — or build from source:

```bash
cargo build -p wickra-terminal-c --release
# -> target/release/libwickra_terminal.{so,dylib} or wickra_terminal.dll (+ import lib) + a staticlib
```

Then compile against the header and link the library.

### Requirements

- A C99 compiler (the header is `cpp_compat`, so C++ links against it unchanged)
- A C++17 compiler, for the optional `wickra_terminal.hpp`
- `cbindgen` to regenerate the header

### Building from this repository (contributors)

**Build.**

```bash
cargo build -p wickra-terminal-c --release
```

The library is named `wickra_terminal` (`.dll` / `.so` / `.dylib`, plus a
`.a`/`.lib` static library) under `target/release/`.

The header is generated and committed. Regenerate it with:

```bash
cbindgen --config bindings/c/cbindgen.toml --crate wickra-terminal-c \
  --output bindings/c/include/wickra_terminal.h
```

`.github/scripts/check-cbindgen.sh` verifies the committed header still matches
the Rust surface; CI runs the same script, and it skips cleanly if `cbindgen` is
not installed.

`wickra_terminal.hpp` is hand-written rather than generated, so it is not part of
that check — `scripts/check_binding_surface.py` holds it to the ABI instead, the
same way it holds every other language to it.

The C and C++ examples build from one CMake project:

```bash
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
```

**Test.**

```bash
cargo test -p wickra-terminal-c
ctest --test-dir examples/c/build -C Release --output-on-failure
```

Nine tests, four of them C++: `terminal` drives the API, `golden_cpp` replays
the shared corpus through it, `streaming_test_cpp` checks that streaming a feed
and re-folding it in one batch reach byte-identical frames, and `lifetime`
checks the ownership rules — that copying is rejected at compile time, that a
moved-from terminal is empty and throws, that 500 failed commands leave the
terminal usable, and that a failure carries the ABI's message rather than a
placeholder.

They live under `examples/c/` rather than beside this README, and that is
deliberate. The C++ surface is a header inside this binding, so its tests link
the same library the C tests link and one CMake project builds both — which is
also what the repository blueprint prescribes: *`examples/c/CMakeLists.txt`
builds the C and the C++ variants*. Compiling them the way a consumer compiles
them is the point.

## Quick start

```c
WickraTerminal *t = wickra_terminal_new(
    "{\"sources\":[{\"Synth\":{\"seed\":1}}],"
    "\"layout\":{\"panels\":[{\"kind\":\"Chart\",\"rect\":{\"x\":0,\"y\":0,\"w\":100,\"h\":100}}]}}");

char *out = NULL;
wickra_terminal_command(t, "{\"type\":\"Subscribe\",\"source\":0,\"symbol\":\"BTC/USDT\"}", &out);
wickra_terminal_free_string(out);

wickra_terminal_command(t, "{\"type\":\"Tick\"}", &out); /* out = frame JSON */
printf("%s\n", out);
wickra_terminal_free_string(out);

wickra_terminal_free(t);
```

A runnable C and C++ example lives in [`examples/c/`](https://github.com/wickra-lib/wickra-terminal/tree/main/examples/c),
built and run in CI on all three platforms via CMake and ctest.

### Surface

```c
#include "wickra_terminal.h"

WickraTerminal *wickra_terminal_new(const char *config_json);
void            wickra_terminal_free(WickraTerminal *handle);
int             wickra_terminal_command(WickraTerminal *handle,
                                        const char *cmd_json,
                                        char **out_json);
void            wickra_terminal_free_string(char *s);
const char     *wickra_terminal_version(void); /* static — do not free */
```

- `wickra_terminal_new` builds a terminal from a JSON config; returns `NULL` on a
  null or invalid argument.
- `wickra_terminal_command` applies a command JSON and writes the resulting frame
  JSON to `*out_json`. Returns `0` (`WICKRA_TERMINAL_OK`) on success, `-2`
  (`WICKRA_TERMINAL_ERR`) with the error message in `*out_json`, or `-1`
  (`WICKRA_TERMINAL_ERR_NULL`) if a required pointer is null.
- The caller owns `*out_json` and frees it with `wickra_terminal_free_string`.
- Panics never cross the boundary: every entry point that runs code wraps it
  in `catch_unwind` and returns an error instead. The release profile is
  `panic = "unwind"` precisely so that it can -- with `abort` there would be
  nothing to catch, and a panic in the core would take the host process with
  it. A test reads this crate's own source and fails if an entry point is
  added without one.

### C++: the ownership layer

C++ can call the ABI directly — `wickra_terminal.h` is already
`extern "C"`-guarded — and for a long time that was the whole C++ story. What it
cannot do directly is *own* anything: every handle and every returned string has
to be freed by hand, on every path including the ones an exception takes.
`wickra_terminal.hpp` adds ownership and nothing else. It declares no indicator
logic, holds no state of its own, and compiles to the calls a careful author
would have written. It just makes the careless version impossible.

```cpp
#include "wickra_terminal.hpp"

namespace wickra::terminal {

class Error : public std::runtime_error {
    int code() const noexcept;              // WICKRA_TERMINAL_ERR / _ERR_NULL
};

class Terminal {
    explicit Terminal(const std::string &config_json);   // throws Error
    std::string command(const std::string &cmd_json);    // throws Error
    bool valid() const noexcept;                         // false after a move

    Terminal(Terminal &&) noexcept;                      // move-only
    Terminal(const Terminal &) = delete;
};

std::string version();

}
```

What the header guarantees, and what each guarantee is there to prevent:

- **The handle has one owner.** Copying is deleted, because two owners of one
  handle would free it twice. Moving is allowed and leaves the source empty, so
  a moved-from destructor is a no-op.
- **A returned string is always freed.** `wickra_terminal_command` allocates on
  both exits — a frame on success, an error message on failure — and the failure
  exit throws. A guard frees it however the scope is left.
- **A failure is an exception.** `Error` carries the ABI's own message and its
  status code, rather than a return code a caller can ignore.
- **A moved-from `Terminal` throws** rather than passing a null handle across
  the boundary.
- **A panic does not unwind into C++.** The C ABI catches at its entry points;
  the release profile is `panic = "unwind"` precisely so it can.

```cpp
#include "wickra_terminal.hpp"
#include <cstdio>

using wickra::terminal::Terminal;

int main() {
    Terminal term(
        R"({"sources":[{"Synth":{"seed":1}}],)"
        R"("layout":{"panels":[{"kind":"Chart","rect":{"x":0,"y":0,"w":100,"h":100}}]}})");

    (void)term.command(R"({"type":"Subscribe","source":0,"symbol":"BTC/USDT"})");

    std::string frame;
    for (int i = 0; i < 20; i++) {
        frame = term.command(R"({"type":"Tick"})");
    }
    std::printf("%s
", frame.c_str());
}
```

`CMAKE_CXX_STANDARD` is 17; the header uses a nested namespace and
`[[nodiscard]]`.

### The command protocol

Every binding drives the same nineteen commands, and the frame that comes back is
the same JSON in all of them:

| Command | Effect |
|---------|--------|
| `Tick` | Poll every source, fold what arrived, return the frame |
| `Subscribe` / `Unsubscribe` | Add or drop a market on one source |
| `SetFocus` | Choose the market the panels render |
| `AddSource` / `RemoveSource` | Attach or detach a feed at run time |
| `Seek` | Rewind or fast-forward a replay source (the time machine) |
| `Feed` | Hand an event to a `Manual` source from the host |
| `FeedDerivatives` | Fold a derivatives update -- funding, open interest, positioning, mark/index/futures -- into a market |
| `AddIndicator` / `RemoveIndicator` | Track or drop an indicator on every market |
| `SetTimeframe` | Set the bar size the candle-input indicators are fed at |
| `ListIndicators` | The catalogue: every indicator, profile and bar type this build accepts, each with its default parameters |
| `ReplayPosition` | Where a replayable source stands, for a time-machine scrubber. Answers `0/0` for a source that is not a recording |
| `ExportRecording` / `SetRecording` | Save the recorded events in the shape `Replay` takes, and turn recording on or off |
| `AddPanel` / `RemovePanel` / `MovePanel` | Place a panel on the layout, take one off, or move and resize one -- the layout is no longer fixed at start-up |

`ListIndicators` is the one command that answers rather than renders, and each
row carries `needs_reference`, which marks the pairwise indicators that compare
two markets and so require a `reference` symbol in their spec. A row for one of
the two friendly aliases also carries `alias_of` naming the canonical kind it
builds, so `Macd` and `MacdIndicator` read as one indicator rather than two.

A frame is `{"panels": [...]}`, one entry per configured panel, each tagged with
its `panel` kind — `chart`, `book`, `tape`, `watchlist`, `footprint`, `profile`, `bars`. See
[`docs/`](https://github.com/wickra-lib/wickra-terminal/tree/main/docs) for the panel and source references.

### Cross-language equality

The same config and the same command sequence produce a byte-identical frame in
Rust, Python, Node.js, WASM, C, C++, C#, Go, Java and R. That is not an aspiration:
[`golden/`](https://github.com/wickra-lib/wickra-terminal/tree/main/golden) holds a recorded feed and the expected frame,
and every binding's test suite asserts its own output against that one file.

## Benchmark

`benchmarks/` reports this binding's throughput over the shared core. It measures
the call overhead of the C ABI itself, not a cross-library ratio (the same Rust core runs
under every binding) — see the repository
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/BENCHMARKS.md) for the
numbers, the machine and how each harness is run.

## Documentation

The full guide, the spec reference and the API documentation live in the main
repository and the documentation site:

- **Repository:** <https://github.com/wickra-lib/wickra-terminal>
- **Docs** (guides, spec reference, cookbook): <https://terminal.wickra.org>
- **C and C++ API page:** <https://terminal.wickra.org/api/c>
- **Runnable example:** [`examples/c/`](https://github.com/wickra-lib/wickra-terminal/tree/main/examples/c)

- **Repository:** <https://github.com/wickra-lib/wickra-terminal>
- **Panels, sources, renderers, streaming:** [`docs/`](https://github.com/wickra-lib/wickra-terminal/tree/main/docs)
- **Cookbook:** [`docs/Cookbook.md`](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/Cookbook.md)
- **Built on Wickra:** <https://github.com/wickra-lib/wickra> · <https://docs.wickra.org>

Wickra Terminal ships native bindings for Python, Node.js, WASM and Rust, plus a C ABI hub that any
C-capable language (C, C++, C#, Go, Java, R) links against — all forwarding to the
same data-driven, `unsafe`-forbidden Rust core.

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
