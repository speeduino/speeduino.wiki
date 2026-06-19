Continuous Integration (CI) is implemented using GitHub Actions. At the time of writing, the following actions are in place:

| **Action**              | **Purpose**                                                                                           | **PR Push** | **Master Push** |
|-------------------------|-------------------------------------------------------------------------------------------------------|:-----------:|:---------------:|
| Build Firmware Images   | Build the firmware images for all supported devices. I.e. compile and link check for all environments |      X      |        X        |
| Unit Test Code Coverage | Run all unit tests, upload code coverage results and validate coverage metrics                        |      X      |        X        |
| Codespell               | Check for spelling errors in the code                                                                 |      X      |        X        |
| Create Release          |                                                                                                       |             |                 |
| DOxygen                 | Generate documentation from code comments                                                             |             |                 |
| Misra checks            | DEPRECATED: Run CppCheck and gather all MISRA violations (to be replaced by SonarQube)                |      X      |        X        |
| Memory Deltas           | Generate flash & RAM deltas versus master, post as PR comment                                         |      X      |                 |
| Simulator Unit Tests    | Run all unit tests on SimAVR.                                                                         |      X      |        X        |
| Upload INI              | Upload `speeduino.ini` to HyperTuner                                                                  |             |        X        |
| Validate INI            | Run `speeduino.ini` through the HyperTuner ini validator                                              |      X      |                 |
# Unit Test Coverage