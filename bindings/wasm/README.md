<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Terminal — the data-driven streaming trading terminal: one core in ten languages, a native TUI and a Web renderer" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/ci.svg)](https://github.com/wickra-lib/wickra-terminal/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-terminal)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/npm.svg)](https://www.npmjs.com/package/wickra-terminal-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/license.svg)](https://github.com/wickra-lib/wickra-terminal#license)

# Wickra Terminal — WASM

---

**One core. Ten languages. Two renderers — for WASM. `npm install wickra-terminal-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

WebAssembly bindings for the [wickra-terminal](https://github.com/wickra-lib/wickra-terminal) data-driven core, built
with wasm-bindgen. This is the binding the web renderer runs on: build a
`Terminal` from a JSON config, drive it with command JSON, read back frame
view-models — the same protocol as the native TUI and every other binding.

The native exchange client cannot run in a browser sandbox, so the core's `live`
feature is disabled here. The web renderer opens its own WebSocket and hands the
events in through the `Feed` command, which is why `Feed` matters more to this
binding than to any other.

## Install

```bash
npm install wickra-terminal-wasm
```

### Requirements

- `wasm-pack` and the `wasm32-unknown-unknown` target
- A bundler or an ES-module-capable browser for the `web` target

### Building from this repository (contributors)

**Build.**

```bash
wasm-pack build bindings/wasm --target web                        # for the browser
wasm-pack build bindings/wasm --target nodejs --out-dir pkg-node  # for the test suite
```

The `web` target is what [`web/`](https://github.com/wickra-lib/wickra-terminal/tree/main/web) imports; the `nodejs`
target is the only form `require()` can load, which is what the tests run against.

**Test.**

```bash
node --test bindings/wasm/tests/*.test.cjs
```

## Quick start

```js
// The npm package is wasm-pack's bundler build (Vite with vite-plugin-wasm, webpack 5).
// A --target web build has a default export instead: await init() before the first call.
import { Terminal, version } from "wickra-terminal-wasm";

const term = new Terminal(JSON.stringify({
  sources: [{ Synth: { seed: 1 } }],
  layout: { panels: [{ kind: "Chart", rect: { x: 0, y: 0, w: 100, h: 100 } }] },
}));

term.command(JSON.stringify({ type: "Subscribe", source: 0, symbol: "BTC/USDT" }));
const frame = JSON.parse(term.command(JSON.stringify({ type: "Tick" })));
console.log(frame.panels[0], version());
```

### API

`new Terminal(config)` and `term.command(json)` throw on JSON they cannot use.
`version()` works without a terminal. JavaScript does not collect WebAssembly memory:
call `term.free()` when the view is closed.

`free()` is not optional housekeeping: wasm-bindgen hands out a pointer with no
finaliser, so a terminal dropped without it leaks its linear-memory allocation
for the lifetime of the page. Anything that rebuilds a terminal — a config
change, a source swap — must release the old one.

### The command protocol

The page sends the same nineteen commands as the native TUI, and two of them carry it:
hand each message of your WebSocket in with `Feed`, then `Tick` once per animation frame.

| Command | Effect |
|---------|--------|
| `Feed`, `FeedDerivatives` | in `onmessage`: a trade, a book update, a funding rate becomes state |
| `Tick` | in `requestAnimationFrame`: the view-models to put on the canvas |
| `AddSource`, `RemoveSource`, `Subscribe`, `Unsubscribe` | `Manual`, `Replay` and `Synth` work here; `Live` is native only |
| `SetFocus`, `SetTimeframe`, `AddPanel`, `MovePanel`, `RemovePanel` | clicks and drags on the page |
| `ListIndicators`, `AddIndicator`, `RemoveIndicator` | a search box over the catalogue; its answer is about 30 kB, so fetch it once |
| `SetRecording`, `ExportRecording` | the visitor's session as a string for a `Blob` download |
| `Seek`, `ReplayPosition` | an `<input type="range">` over that recording |

[`examples/wasm/index.html`](https://github.com/wickra-lib/wickra-terminal/blob/main/examples/wasm/index.html)
uses four of them, [RENDERERS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/RENDERERS.md#the-data-driven-boundary)
describes all.

### Cross-language equality

`node --test` runs the recording of
[`golden/`](https://github.com/wickra-lib/wickra-terminal/tree/main/golden) through the
`nodejs` build and expects the native frame, so what the TUI shows the page shows too.

## Benchmark

WebAssembly is the slowest way in, 27.6 µs per tick against 14.9 in Rust: every string
is copied into linear memory and out again. For a page that draws sixty times a second
that is less than two thousandths of its time
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://terminal.wickra.org/api/wasm>
- **A page to start from:** [`examples/wasm/index.html`](https://github.com/wickra-lib/wickra-terminal/blob/main/examples/wasm/index.html)
- **A whole application:** the renderer in [`web/`](https://github.com/wickra-lib/wickra-terminal/tree/main/web), WebSocket included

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
