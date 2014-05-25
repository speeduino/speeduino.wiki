# Inputs
## Crank sensor

## TPS

## MAP (Manifold Pressure)

## Temperature Sensors (CLT and IAT)
Any standard 2-wire thermistor sensor can be used for these functions. Calibration of these sensors can be performed through the Tools menu in TunerStudio. 

Note that the V0.1 board does not have a bias resistor for the voltage divider circuit. The value for this resistor can be altered in the calibration dialog. 

# Outputs
## Injectors
The drivers on the V0.1 

## Coils
Current versions of the Speeduino are designed to work with low (logic) level 'smart' coils only. Attaching them directly to a traditional high current (2-pin) sensor WILL cause damage to your arduino. A good run down of coil types can be found at: [http://www.msextra.com/doc/ms3/ignition.html#coils](http://www.msextra.com/doc/ms3/ignition.html#coils)
Generally you should look for 4 pin coils as these will always be logic level, however some 3-pin coils are also of this variety. GM LS1/2 coils are highly recommended and can usually be obtained easily and cheaply. 
