# Fuzzing Wickra Terminal

Coverage-guided fuzzing for every path that takes bytes from outside the
process: a config file, a feed, and the JSON command boundary the ten bindings
drive.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # the one the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `feed_event` | The event-parsing path: arbitrary bytes are deserialized as the public `Event` type and as a feed (a `Vec<Event>`). |
| `state_fold` | The state fold: arbitrary bytes are parsed as a feed and folded into a fresh `AppState`. |
| `view_model` | The data-driven command boundary: a synth terminal is driven with arbitrary command JSON. |
| `config_parse` | The config-parsing path: arbitrary bytes are parsed as a TOML config, a JSON config, and used to construct a terminal. |
| `registry_drive` | The generated registry: construct a registered kind with arbitrary parameters and drive it across all nine input families. |

The last one has already paid for itself. It found that an indicator period of 10^20
aborted the process, because the indicator asked for a buffer of that size; such a
period is now an error of the config.

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu feed_event
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu state_fold
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu view_model
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu config_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu registry_drive
```

They stop at a crash or at Ctrl+C. CI gives the four parsers 30 seconds each and the
registry, with its five hundred kinds, 60:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu registry_drive -- -max_total_time=60
```

A config, a command or an event that makes no sense has to come back as an `Err`. A
terminal is left running for days, so no input may end it.
