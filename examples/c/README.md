# Wickra Terminal — C / C++ examples

Two examples in C, one in C++, and beside them the tests that hold the C ABI to its
word. They need the generated
[`wickra_terminal.h`](../../bindings/c/include/wickra_terminal.h), the C++ ones also
[`wickra_terminal.hpp`](../../bindings/c/include/wickra_terminal.hpp), and no JSON
library.

## Build the library

From the workspace root:

```sh
cargo build -p wickra-terminal-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/synth.c -I bindings/c/include -L target/release -lwickra_terminal -lm -o synth
LD_LIBRARY_PATH=target/release ./synth        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/synth.c -I bindings/c/include target/release/wickra_terminal.dll -lm -o synth.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `synth.c` | Ticks a synthetic feed twenty times, checks each return code and prints the last frame. |
| `time_machine.c` | Plays a recording to its end, seeks back and ticks on. |
| `terminal.cpp` | The program of `synth.c` with the `Terminal` class: exceptions instead of codes, nothing to free. |

## The tests beside them

| File | What it holds |
|------|---------------|
| `golden.c`, `golden.cpp` | The frames of [`golden/`](../../golden), compared byte for byte. |
| `streaming_test.c`, `streaming_test.cpp` | Folding event by event and re-folding with `Seek` end in the same bytes. |
| `recorder_test.c` | What `ExportRecording` returns is what a `Replay` source accepts. |
| `lifetime.cpp` | A C++ handle has one owner, and a returned string is freed on the throwing path too. |

## Usage shape

A string that `wickra_terminal_command` hands out belongs to the caller, also when the
call failed: `synth.c` frees it with `wickra_terminal_free_string` on both paths. The
return codes are listed in [`bindings/c/README.md`](../../bindings/c/README.md).
