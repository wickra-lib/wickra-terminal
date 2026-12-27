<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Terminal — the data-driven streaming trading terminal: one core in ten languages, a native TUI and a Web renderer" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/ci.svg)](https://github.com/wickra-lib/wickra-terminal/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-terminal)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-terminal)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-terminal/license.svg)](https://github.com/wickra-lib/wickra-terminal#license)

# Wickra Terminal — Java

---

**One core. Ten languages. Two renderers — for Java. `org.wickra:wickra-terminal` — prebuilt native library inside the jar, no JNI, no system dependencies.**

JVM bindings for the [wickra-terminal](https://github.com/wickra-lib/wickra-terminal) data-driven core, over the Wickra
C ABI hub using the Foreign Function & Memory API (FFM/Panama). Build a
`Terminal` from a JSON config, drive it with command JSON, read back frame
view-models — the same protocol as the native TUI and every other binding.

No JNI shim: FFM calls the C ABI directly, so there is no second native artefact
to build or ship.

## Requirements

- A JVM with a finalized FFM API — `maven.compiler.release` 22
- Nothing else: the jar has the native `wickra_terminal` library in it and unpacks it to
  a temporary file. `-Dnative.lib.dir=<dir>` makes it load one of your own instead

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-terminal</artifactId>
  <version>0.2.4</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-terminal:0.2.4")
```

### Building from this repository (contributors)

```bash
cargo build -p wickra-terminal-c     # produces the native wickra_terminal library
mvn -f bindings/java/pom.xml test    # loads it from target/debug via native.lib.dir
```

In that build `pom.xml` sets `native.lib.dir` to the workspace's `target/debug`; the
release pipeline puts one library per platform into the jar.

## Quick start

```java
import org.wickra.terminal.Terminal;

try (Terminal term = new Terminal(
        "{\"sources\":[{\"Synth\":{\"seed\":1}}]," +
        "\"layout\":{\"panels\":[{\"kind\":\"Chart\",\"rect\":{\"x\":0,\"y\":0,\"w\":100,\"h\":100}}]}}")) {
    term.command("{\"type\":\"Subscribe\",\"source\":0,\"symbol\":\"BTC/USDT\"}");
    String frame = term.command("{\"type\":\"Tick\"}");
    System.out.println(frame);
    System.out.println(Terminal.version());
}
```

### API

`new Terminal(config)` throws if the config is wrong; `command(json)` returns the
frame; `close()`, best left to try-with-resources, ends the feeds it opened.
`Terminal.version()` is static.

`Terminal` implements `AutoCloseable`, so try-with-resources is the intended form.

### The command protocol

All state lives in the `Terminal`; what you send are small JSON strings such as
`{"type":"Tick"}`.
[RENDERERS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/RENDERERS.md#the-data-driven-boundary)
has the JSON for the same nineteen commands the other languages send. A command the
core does not know throws. By the fields they carry beside `type`, which is what a
string builder in Java has to get right:

| Command | Effect |
|---------|--------|
| `Tick`, `ListIndicators`, `ExportRecording` | nothing else: these three can be `static final` strings |
| `Subscribe`, `Unsubscribe`, `SetFocus` | `source`, a number from 0, and `symbol` as `BTC/USDT` |
| `Seek`, `ReplayPosition` | `source`; the first also wants the `index` to go to |
| `AddSource`, `RemoveSource` | `spec` for a new feed, `id` for the one to close |
| `Feed`, `FeedDerivatives` | `source` with an `event`, or with `symbol` and `update` |
| `AddIndicator`, `RemoveIndicator` | `spec` to add, `label` such as `Sma(20)` to drop |
| `AddPanel`, `MovePanel`, `RemovePanel` | `spec`; `index` and `rect`; `index`, counted from zero |
| `SetTimeframe`, `SetRecording` | `timeframe` such as `4h`; `capacity`, or `null` to stop |

### Cross-language equality

A JUnit test feeds the recording under
[`golden/`](https://github.com/wickra-lib/wickra-terminal/tree/main/golden) to this
binding and expects the frame Rust wrote there.

## Benchmark

Java draws 62 400 frames a second from a three-panel terminal, 16.0 µs each, only
1.2 µs more than Rust calling itself. Nearly all of it is JSON and view-models, see
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/BENCHMARKS.md).

## Documentation

- **Java API page:** <https://terminal.wickra.org/api/java>
- **Examples:** [`SynthTerminal.java` and `TimeMachine.java`](https://github.com/wickra-lib/wickra-terminal/tree/main/examples/java)
- **The fields of each panel:** [PANELS.md](https://github.com/wickra-lib/wickra-terminal/blob/main/docs/PANELS.md)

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
