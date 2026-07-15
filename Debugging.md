Outside of device based debugging, the simplest way to debug is via unit tests. Below are 2 methods to debug unit tests:

# Using `SimAVR`. 
The advantage of this approach is that it provides a device like environment; however, it is more restrictive:
1. In order to give a reasonable debugging experience, the code needs to be built with debug symbols. 
2. The symbols consume flash, which the simulated device (Mega2560) doesn't have
3. So we need to turn off features in order to reduce flash consumption.

To debug a unit test in SimAVR, you will need to edit [`local.ini`](https://github.com/speeduino/speeduino/wiki/Development-Platforms#localini-platformio-only) as follows:

```ini
; An environment for SimAVR based debugging
[env:megaatmega2560-Og-sim]
; Extend the pre-existing SimAVR based unit test environment
extends = env:megaatmega2560_sim_unittest
; Set PlatformIO to debug mode  
build_type = debug
; No need to load the firmware onto a device
debug_load_cmds =
debug_load_mode = manual
; Doh!
debug_tool = simavr
; **The test harness to debug**
debug_test = test_init
; Compile flags
debug_build_flags =
    ; This eliminates some code to make room for debug symbols
    -D SMALL_FLASH_MODE
    ; Only compile in a single decoder definition to make room for debug symbols.
    ; Grep for more detail
    -D SMALL_FLASH_DECODER=1
    ; Improve the debug experience: turn off optimizations and build in debug symbols 
    -O0 -g
    ; Improve the debug experience: turn off inlineing
    -fno-inline -fno-default-inline
; Turn off any conflictiing flags
build_unflags = ${env:megaatmega2560_sim_unittest.build_unflags} -flto -funroll-loops -Os
```

You should now swap to the new environment (`megaatmega2560-Og-sim` in the example above), begin debugging (`F5` in VSCode) and the debugger will break at the first line of the chosen test harness (the `debug_test` setting, `test_init` in the example above).

# Using the `native` environment
The `native` environment and it's derivatives are described [here](https://github.com/speeduino/speeduino/wiki/Unit-Testing#running-tests-locally). It is more versatile than `SimAVR` (E.g. the default is 8 injectors and 8 coils) and the same environment can be used for full featured testing *and* debugging.

You will still need to edit the environment in `local.ini` to set which test to debug (the `debug_test` setting). E.g.
```ini
; An environment for native-like debugging of unit tests
[env:native_code_coverage_debug]
extends = env:native_code_coverage
debug_test = test_aux
```