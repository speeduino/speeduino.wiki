# Overview
* We use [PlatformIO Unit Test](https://docs.platformio.org/en/latest/advanced/unit-testing/index.html) and the [Unity](https://github.com/ThrowTheSwitch/Unity) test framework.
* Unit tests are stored in the [tests](https://github.com/speeduino/speeduino/tree/master/test) folder
* Tests should be written to run in any environment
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
  * PlatformIO CLI:
```bat
pio test -e megaatmega2560_sim_unittest
```

* Native
  * Linux: use the `native_code_coverage` PlatformIO environment (defined in Speeduino `platform.ini`)
    * Install GCC using the inbuilt Linux package manager. E.g. `apt-get` 
    * PlatformIO CLI:
```bat
pio test -e native_code_coverage
```
  * Windows
    * Install GCC using a 3rd party
      * `Msys2` (which installs `mingw64`) is known to work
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


    * PlatformIO CLI:


```bat
pio test -e mingw64_code_coverage
```

# Coverage

## Overview
* We use the built in GCC coverage generation
* This is difficult to run on device, since it uses instrumented code to write to local files
* Instead we run the unit tests on the local desktop using the [PlatformIO Native](https://docs.platformio.org/en/stable//platforms/native.html) platform
* Each test harness generates a separate set of coverage files in a test harness specific folder
  * These will overlap. E.g. test `A` and test `B` can generate coverage files for the same source file.

## `native` environment
### Libraries
### Test Harness

## CI

## Reporting