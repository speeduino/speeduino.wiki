# Inputs
## Crank sensor
This is arguably the most important sensor for Speeduino to function correctly. The signal going to the arduino needs to be a 0v-5v square wave series of pulses representing teeth on a wheel running at crank (or cam) speed. This wheel must have a 'missing' tooth in order to provide position information as well as the engine RPM. Tested wheels currently are 4-1, 12-1 and 36-1. 60-2 wheels may also work, but have not been tested. 

A VR sensor can be used, however as the v0.1 board does not contain any sort of conditioner, an external module will be needed. The JBPerf dual VR conditioner (http://forum.jbperf.com/viewtopic.php?f=6&t=1089) has been tested to work, however any similar module that outputs a 0v-5v square wave should work fine. 

## TPS
TPS sensor must be of the 3 wire potentiometer type, rather than the 2 wire on/off switches found on some throttles. If your TPS is a 3 wire sensor then it will almost certainly work, but remember to calibrate it within Tuner Studio when you first plug it in.

## MAP (Manifold Pressure)
Recommended MAP sensor is the MPX4250 from Freescale. The V0.2 board will have a built-in version of this available, however this can be added on the v0.1 board if needed.
Other sensors can and will work just fine, but you will need to calibrate these within TunerStudio against a different set of values. 

## Temperature Sensors (CLT and IAT)
Any standard 2-wire thermistor sensor can be used for these temperature functions. Calibration of these sensors can be performed through the Tools menu in TunerStudio. 

Note that the V0.1 board does not have a bias resistor for the voltage divider circuit. The value for this resistor can be altered in the calibration dialog. 

# Outputs
## Injectors
The drivers on the V0.1 and v0.2 boards are designed to work with High-Z injectors. These are injectors whose impedance is greater than about 8 Ohms. If you are running Low-Z injectors (Below 5 Ohm) you will need to install series resistors on these to avoid damaging the board. 

## Coils
Current versions of the Speeduino are designed to work with low (logic) level 'smart' coils only. Attaching them directly to a traditional high current (2-pin) sensor WILL cause damage to your arduino. A good run down of coil types can be found at: [http://www.msextra.com/doc/ms3/ignition.html#coils](http://www.msextra.com/doc/ms3/ignition.html#coils)
Generally you should look for 4 pin coils as these will always be logic level, however some 3-pin coils are also of this variety. GM LS1/2 coils are highly recommended and can usually be obtained easily and cheaply. 
