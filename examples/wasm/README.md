# Wickra Terminal WASM examples

`index.html` is the shortest page that drives the terminal's core: no framework, no
build tool, no socket. It keeps a recording of six trades in the page and has two
buttons, *Play the recording* and *Rewind to trade 2*, and shows the last price, the
closed bars and the frame JSON behind them.

## Build

```bash
wasm-pack build bindings/wasm --target web
```

The page imports `bindings/wasm/pkg/wickra_terminal_wasm.js` and calls `await init()`
once before the first `new Terminal(config)`.

## Serve

A module script does not load from `file://`, so serve the repository root:

```bash
python -m http.server 8000     # http://localhost:8000/examples/wasm/index.html
```

## See also

- [`web/`](../../web) — the full renderer: the same package under Vue, with a Binance
  WebSocket feeding a `Manual` source.
- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the npm package, for a
  page with a bundler.
