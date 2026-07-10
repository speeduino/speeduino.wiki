# Overview
* We use the [PlatformIO Unit Test](https://docs.platformio.org/en/latest/advanced/unit-testing/index.html) and the [Unity](https://github.com/ThrowTheSwitch/Unity) test framework.
* Unit tests are stored in the [tests](https://github.com/speeduino/speeduino/tree/master/test) folder
* Tests should be written to run in any environment
* CI will run tests on:
  * SimAVR
  * Native (for coverage)
  * On device (AT Mega2560)
* The `UNIT_TEST` pre-processor symbol can be used to conditionally compile code
* The [`unit_testing.h`](https://github.com/speeduino/speeduino/blob/master/speeduino/unit_testing.h) contains helpers to simplify unit testing. E.g. use `TESTABLE_STATIC` instead of `static` to make an internally linked variable or function accessible by unit test code

# Coverage
## Overview
Libraries
## `native` environment
## CI
## Reporting