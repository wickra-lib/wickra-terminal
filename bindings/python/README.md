<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Terminal — the data-driven streaming trading terminal: one core in ten languages, a native TUI and a Web renderer" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/ci.svg)](https://github.com/wickra-lib/wickra-terminal/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-terminal)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/pypi.svg)](https://pypi.org/project/wickra-terminal/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/license.svg)](https://github.com/wickra-lib/wickra-terminal#license)

# Wickra Terminal — Python

---

**One core. Ten languages. Two renderers — for Python. `pip install wickra-terminal` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Python bindings for the [wickra-terminal](https://github.com/wickra-lib/wickra-terminal) data-driven core, built with
PyO3. Build a `Terminal` from a JSON config, drive it with command JSON, read back
frame view-models — the same protocol as the native TUI and every other binding.

## Install

```bash
pip install wickra-terminal
```

### Requirements

- Python 3.9 or newer (one abi3 wheel covers every later minor)
- No runtime dependencies

### Building from this repository (contributors)

```bash
maturin develop --release
pytest bindings/python/tests -q
```

## Quick start

```python
import json
from wickra_terminal import Terminal

term = Terminal(json.dumps({
    "sources": [{"Synth": {"seed": 1}}],
    "layout": {"panels": [{"kind": "Chart", "rect": {"x": 0, "y": 0, "w": 100, "h": 100}}]},
}))

term.command(json.dumps({"type": "Subscribe", "source": 0, "symbol": "BTC/USDT"}))
frame = json.loads(term.command(json.dumps({"type": "Tick"})))
print(frame["panels"][0])
```

### API

`Terminal(config_json)` and its `command(cmd_json)` take strings from `json.dumps` and
raise `ValueError` for a config or a command they cannot use. The version is
`wickra_terminal.__version__`.

The package ships `py.typed` and `__init__.pyi`, so type checkers see the real
signatures instead of `Any`.

A `Terminal` is bound to the thread that created it: it owns non-`Send` feed
sources, so the pyclass is `unsendable`.

### The command protocol

A notebook drives the terminal with the same nineteen commands as the TUI does. In the
order a session tends to need them:

| Command | Effect |
|---------|--------|
| `ListIndicators` | first look: every name with its default parameters, ready for a `DataFrame` |
| `AddSource`, `Subscribe`, `SetFocus` | bring in a recording or a live feed and choose the market |
| `AddIndicator`, `SetTimeframe`, `AddPanel` | say what to compute, on which bars, and which panels to answer with |
| `Tick` | one step; `json.loads(frame)["panels"]` is the state after it |
| `ReplayPosition`, `Seek` | jump to the minute you care about and look again |
| `Feed`, `FeedDerivatives` | rows of your own data, one event a call, instead of a recording |
| `SetRecording`, `ExportRecording` | keep a live session and put it into a file for the next notebook |
| `RemoveIndicator`, `RemovePanel`, `MovePanel`, `Unsubscribe`, `RemoveSource` | tidy up without building a new `Terminal` |

[RENDERERS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/RENDERERS.md#the-data-driven-boundary)
shows the JSON.

### Cross-language equality

pytest plays the recording of
[`golden/`](https://github.com/wickra-lib/wickra-terminal/tree/main/golden) into this
package and compares the resulting frame with the stored one as text.

## Benchmark

62 100 ticks a second, 16.1 µs each; PyO3 adds 1.2 of them. `json.loads` on your side
is not included. `benchmarks/` has the script and
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/BENCHMARKS.md)
the comparison.

## Documentation

- **Python API page:** <https://terminal.wickra.org/api/python>
- **Examples:** [`synth_terminal.py`, `time_machine.py`](https://github.com/wickra-lib/wickra-terminal/tree/main/examples/python)
- **Recipes:** [Cookbook.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/Cookbook.md)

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
