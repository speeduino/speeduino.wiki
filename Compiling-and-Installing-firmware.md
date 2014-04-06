With the goal of maximum simplicity in mind, the process of compiling and installing the firmware is reasonably straightforward.

# Requirements
* A Windows, Mac or linux PC
* [The Arduino IDE](http://arduino.cc/en/Main/Software). Current target platform is the 1.0.x series IDE, however compatibility with the 1.5.x series should be OK. 
* A copy of the latest Speeduino codebase. Using git to clone the repo is recommended as you can get updates easily, however you can also download a [point in time snapshot ZIP](https://github.com/noisymime/speeduino/archive/master.zip) if you'd prefer
* Recommended: A copy of [TunerStudio](http://www.tunerstudio.com/index.php/downloads) to test that the firmware has uploaded successfully

# Compiling the firmware
* Once the IDE is installed, you will need to copy the digitalIOPerformance library from the speeduino 'libs' directory into the Arduino libraries directory. You will need to copy the entire digitalIOPerformance folder to this location.
    * On Windows this is: My Documents\Arduino\libraries
    * On Mac this is: Documents/Arduino/libraries/
* Start the IDE, select File->Open, navigate to the location you downloaded Speeduino to and open this.
* Set the board type: Tools->Board->Arduino Mega 2560 or Mega ADK (This is the only board currently supported)
* Click the 'Verify' icon in the top left corner (Looks like a tick)
At this point you should have a compiled firmware! If you experience a problem during the compile, see the Troubleshooting section below

# Installing
Once you've successfully compiled the firmware, installation on the board is trivial.
* Plug in your Mega 2560 to a free USB port
* If you're running Windows and this is the first time you've used an Arduino, you may need to install the FTDI drivers from http://www.ftdichip.com/Drivers/VCP.htm. These are installed automatically on OSX.
* Select the serial port to upload to: Tools->Serial Port
* Hit the Upload button from the top left corner (Looks like an arrow point to the right)
Assuming all goes well, the firmware is loaded onto your board and you are right to go! You can test this by starting TunerStudio and attempting to connect. See [Connecting to TunerStudio](https://github.com/noisymime/speeduino/wiki/Connecting-to-TunerStudio) for more details

* Troubleshooting
Coming soon