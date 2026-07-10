# Overview
* We use the [PlatformIO Unit Test](https://docs.platformio.org/en/latest/advanced/unit-testing/index.html) and [Unity](https://github.com/ThrowTheSwitch/Unity) test frameworks.
* Unit tests are stored in the [tests](https://github.com/speeduino/speeduino/tree/master/test) folder
* Tests should be written to run in any environment
* CI will run tests on:
  * SimAVR
  * Native (for coverage)
  * On device (AT Mega2560)

# Coverage