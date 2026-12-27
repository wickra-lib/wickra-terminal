# Wickra Terminal examples — Java

Two classes without a dependency beyond the [Java binding](../../bindings/java). Even
the JSON is written and searched by hand, because the terminal speaks nothing else and
the JDK has no parser for it.

```bash
cargo build -p wickra-terminal-c
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes -d examples/java/out examples/java/*.java
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir=target/debug \
     -cp "bindings/java/target/classes:examples/java/out" SynthTerminal
```

Put `TimeMachine` in place of `SynthTerminal` for the second one. Windows separates the
class path with `;`.

## The examples

| Example | What it does |
|---------|--------------|
| `SynthTerminal.java` | Prints the version and the chart panel after twenty ticks of a synthetic BTC/USDT feed. |
| `TimeMachine.java` | Plays six trades up to 105, rewinds to the second and shows the last price at each stop. |
