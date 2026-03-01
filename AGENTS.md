# AGENTS.md

## Cursor Cloud specific instructions

This is **openXsensor (oXs)** — an Arduino embedded firmware project (C/C++) for RC aircraft telemetry. There are no web services, databases, package managers, or test frameworks.

### Toolchain

- **arduino-cli** is installed at `~/bin/arduino-cli`. Ensure `~/bin` is on your `PATH`.
- **Arduino AVR core** (`arduino:avr`) is installed for compiling sketches targeting ATmega328-based boards.

### Building

Compile the main sketch (default config targets FrSky SPORT with MS5611 baro + voltage):

```sh
arduino-cli compile --fqbn arduino:avr:pro:cpu=16MHzatmega328 /workspace/openXsensor
```

Alternative board targets: `arduino:avr:uno`, `arduino:avr:pro:cpu=8MHzatmega328`.

There are also two auxiliary simulation sketches:

```sh
arduino-cli compile --fqbn arduino:avr:pro:cpu=16MHzatmega328 /workspace/openXsensor/Simulate_Multiplex_Rx
arduino-cli compile --fqbn arduino:avr:pro:cpu=16MHzatmega328 /workspace/openXsensor/Simulate_Hott_Rx
```

### Configuration

Sensor and protocol options are configured via `#define` directives in:
- `openXsensor/oXs_config_basic.h` (protocol, sensors to enable)
- `openXsensor/oXs_config_advanced.h` (pin assignments, sensitivity, thresholds)

### Gotchas

- There are **no automated tests or linting tools** in this project. Validation is done by successful compilation.
- This is bare-metal firmware — there is no "run" step possible without physical Arduino hardware. The "hello world" equivalent is a successful compile.
- Changing `PROTOCOL` in `oXs_config_basic.h` (e.g., to `HOTT`, `MULTIPLEX`, `JETI`) may require enabling/disabling related `#define`s to avoid `#error` directives.
- The project targets 8-bit AVR (ATmega328P). Flash and RAM usage are tightly constrained.
