Outside of device based debugging, the simplest way to debug is via unit tests. There are 2 straightforward ways to debugging a unit test:

# Using `SimAVR`. 
The advantage of this approach is that it provides a device like environment; however, it is more restrictive:
1. In order to give a reasonable debugging experience, the code needs to be built with debug symbols. 
2. The symbols consume flash, which the simulated device (Mega2560) doesn't have
3. So we need to turn off features in order to reduce flash consumption.

To debug a unit test in SimAVR, you will need to edit `local.ini` as follows:
1

# Using the `native` environment