# Development Platforms
* The primary development platform is [PlatformIO](https://platformio.org/). This is plug & play for all environments (E.g. devices builds, unit tests): it will download all dependencies & apply appropriate tool chain flags (E.g. compiler)
* We strive for compatibility with [Arduino IDE](https://docs.arduino.cc/software/ide/), but it requires manual configuration. For a list of required libraries and compiler flags see the [CI file](https://github.com/speeduino/speeduino/blob/master/.github/workflows/pr-memory-deltas.yml).

## local.ini (PlatformIO only)
The core `platformio.ini` file should **only** contain CI settings/environments. In order to provide custom settings/environments, we use the [`extra_configs`](https://docs.platformio.org/en/latest/projectconf/sections/platformio/options/generic/extra_configs.html) PlatformIO feature. To use it, create a file named `local.ini` in the same folder as `platformio.ini` and configure as needed. `local.ini` will be ignored by Git, so is purely local to the individual developer. Example uses:
* Overriding settings in `platformio.ini`. E.g. upload port, upload command
* Adding new PlatformIO environments, either by extension or from scratch.