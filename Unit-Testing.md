# Overview
* We use [PlatformIO Unit Test](https://docs.platformio.org/en/latest/advanced/unit-testing/index.html) and the [Unity](https://github.com/ThrowTheSwitch/Unity) test framework.
* Unit tests are stored in the [tests](https://github.com/speeduino/speeduino/tree/master/test) folder
* Tests should be written to run in any environment
* Tests should follow standard best practices. E.g. [FIRST](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices#characteristics-of-good-unit-tests).
* CI will run tests on:
  * SimAVR
  * Native (for coverage)
  * On device (AT Mega2560)
* The `UNIT_TEST` pre-processor symbol can be used to conditionally compile code
* [`unit_testing.h`](https://github.com/speeduino/speeduino/blob/master/speeduino/unit_testing.h) contains helpers to simplify unit testing. E.g. use `TESTABLE_STATIC` instead of `static` to make an internally linked variable or function accessible by unit test code

## Running tests locally
Unit tests can be run locally using:
* SimAVR
  * Available for Linux & Windows (Mac)
  * Use the `megaatmega2560_sim_unittest` PlatformIO environment (defined in Speeduino `platform.ini`)
  * PlatformIO CLI: `pio test -e megaatmega2560_sim_unittest`

* Native
  * Linux: use the `native_code_coverage` PlatformIO environment (defined in Speeduino `platform.ini`)
    * Install GCC using the inbuilt Linux package manager. E.g. `apt-get` 
    * PlatformIO CLI: `pio test -e native_code_coverage`
  * Windows
    * Install GCC using a 3rd party
      * `Msys2` (which installs `mingw64`) is known to work
    * PlatformIO CLI: `pio test -e mingw64_code_coverage`
    * `mingw64` requires additional linker flags
      * Add a new environment to [`local.ini`](https://github.com/speeduino/speeduino/wiki/Development-Platforms#localini-platformio-only):
```ini
[env:mingw64_code_coverage]
extends = env:native_code_coverage
build_flags =
    ${env:native_code_coverage.build_flags} 
    ; Required to prevent 'undefined reference' & 'too many sections' errors
    -Wa,-mbig-obj
```

# Coverage

## Overview
* We use the built in GCC coverage generation
* This is difficult to run on device, since it uses instrumented code (which uses flash) to write to local files (typically not available)
* Instead we run the unit tests on the local desktop using the [PlatformIO Native](https://docs.platformio.org/en/stable//platforms/native.html) platform
  * Note that the test code and the code being tested are unmodified; only the environment they run *within* changes
* Each test harness generates a separate set of coverage files in a test harness specific folder
  * These will overlap. E.g. test `A` and test `B` can generate coverage files for the same source file.

### Libraries
The coverage environment needs to simulate enough of an Arduino environment for the tests to run without error:
* The [ArduinoNativeFake](https://github.com/adbancroft/ArduinoNativeFake) library does most of the heavy lifting
* A [custom library](https://github.com/speeduino/speeduino/tree/master/lib/ArduinoFake) fills in the other missing pieces:
  * AT Mega2560 wiring
  * A pre-emptive timer class that the native "board" implementation consumes

### Test Runners
There are 2 implementations of the top level test runner:
* One for [hardware devices](https://github.com/speeduino/speeduino/blob/master/test/test_harness_device.h) (and simulators)
* One for [native builds](https://github.com/speeduino/speeduino/blob/master/test/test_harness_native.h).
  * This consumes the libraries described above to provide a simulated Arduino device environment
* Both provide an implementation of the `TEST_HARNESS` macro; the appropriate implementation is selected at compile time via conditional compilation.
  * See any of the test `main.cpp` files for examples of how to use this.

## CI
* Runs all tests under the `native_code_coverage` environment
* Uses `gcovr` to consolidate the GCC generated coverage files
* Uploads the resulting coverage data to the coverage reporting system (currently [Codecov.io](https://app.codecov.io/gh/speeduino/speeduino))

## Running Coverage Locally
The CI coverage YAML is designed to be run locally using [ACT](https://github.com/nektos/act). When run with `act`:
1. It will **not** upload coverage data to the coverage reporting system.
2. It will publish code coverage, in multiple formats, to the folder set by the `--artifact-server-path` parameter

You can set variables to control the code coverage behavior:
* `NO_MULTI_CHANNEL`. Set to 1 to only run tests using 8 injection and 8 ignition channels - useful to speed up the run
* `PIO_CMD_PARAM`. Passed as is to the `pio test` command - also useful to speed up the run by limiting the test harnesses to run.

Example `act` command lines:
* `act push -W .\.github\workflows\code-coverage.yml --artifact-server-path .pio --use-new-action-cache`
  * Run everything: mimics the CI run, publishing the code coverage results to the `.pio` folder
* `act push -W .\.github\workflows\code-coverage.yml --artifact-server-path .pio --use-new-action-cache --var "NO_MULTI_CHANNEL=1" --var "PIO_CMD_PARAMS=--filter test_aux"`
  * Run the `test_aux` test harness using an 8x8 channel configuration *only*, publishing the code coverage results to the `.pio` folder

