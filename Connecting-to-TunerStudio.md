Tuner Studio is the recommended tuning interface for the Speeduino. It runs on Windows, Mac and linux and provides configuration, tuning and logging capabilities.

Once you have the firmware compiled and uploaded to your Arduino, you're ready to setup Tuner Studio in order to configure and monitor it. If you haven't yet compiled and uploaded the firmware, refer to the [Compiling and Installing firmware](https://github.com/noisymime/speeduino/wiki/Compiling-and-Installing-firmware) page.

# Downloading Tuner Studio
If you haven't already, grab a copy of Tuner Studio from: [http://www.tunerstudio.com/index.php/downloads](http://www.tunerstudio.com/index.php/downloads)
If you find Tuner Studio to be useful, please consider paying for a license. This is a fantastic program from a single developer that rivals the best tuning software in the world, it's worth the money.

# *Windows Users Only*
There is a bug in the rxtx serial library used by TunerStudio that prevents connection in Windows (OSX and Linux are fine). I am working on a more permanent fix, but in the mean time please perform the following additional steps (Make sure TunerStudio isn't running):
* After installing TunerStudio, open the directory c:\Program Files (x86)\EFIAnalytics\TunerStudioMS\lib
* Rename the file rxtxSerial.dll to something like rxtxSerial.dll.old
* Copy the patched version of rxtxSerial.ddl from the speeduino\reference directory to the above TunerStudioMS\lib directory

# Setting up your project
### Create new project
When you first start TunerStudio, you'll need to setup a new project which contains the settings, tune, logs etc. On the start up screen, select 'Create new project'

![](https://raw.githubusercontent.com/noisymime/speeduino/master/reference/wiki/TS_1.png)

Give you project a name and select the directory you want the project to be stored in. Tuner Studio then requires a firmware definition file in order to communicate with the arduino. Tick the 'Other / Browse' button.

![](https://raw.githubusercontent.com/noisymime/speeduino/master/reference/wiki/TS_2.png)

Then browse to the Speeduino source directory, enter the reference subfolder and select the latest version of the Speeduino ini file (v0.1 at the time of writing, but this will like be a higher number in the future).

![](https://raw.githubusercontent.com/noisymime/speeduino/master/reference/wiki/TS_3.png)

### Configuration options
Set the configuration parameters for your project. These can be changed any time later on, so don't worry if you don't have them at this time. 

![](https://raw.githubusercontent.com/noisymime/speeduino/master/reference/wiki/TS_4.png)

### Comms settings
Select your comms options. The exact port name will depend on which operating system you are running and this will be the same as in the Arduino IDE. Baud rate should be 115200.

![](https://raw.githubusercontent.com/noisymime/speeduino/master/reference/wiki/TS_5.png)

And that's it! Tuner Studio should now attempt to connect to the Arduino and show a realtime display of the ECU. 