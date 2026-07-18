# Overview
This document uses the [C4 Model[https://c4model.com/) terminology & diagram style.

# Context
```mermaid
C4Context
    title Speeduino System Context
    
    Enterprise_Boundary(b0, "Firmware") {
        System_Ext(veh_output, "Vehicle Hardware (Output)", "Various outputs.<br>E.g. injectors, idle stepper motor")
        System_Ext(veh_demand, "Vehicle Hardware (On Demand)", "Sensors that are read on demand.<br>E.g. Throttle Position Sensor")
        System_Ext(veh_interrupt, "Vehicle Hardware (Interrupt)", "Sensors that send interrupts.<br>E.g. Crank Position Sensor, Cam Position")

        System(firmware, "Firmware", "Speeduino Firmware")
        System(board, "Board", "Board and shield hosting the CPU.<br>E.g. Arduino Mega 2560 Rev3, Teensy 4.1")
        System_Ext(eeprom, "EEPROM", "Permanent Storage")

        System(cpu, "CPU", "E.g. ATmega2560, ARM Cortex-M7")

        Rel(firmware, cpu, "Runs on")
        Rel(cpu, board, "Is Hosted By")
        Rel(board, firmware, "Pin Definitions")
        BiRel(firmware, board, "I/O")
        
        Rel(board, veh_demand, "Reads")
        Rel(veh_interrupt, board, "Interrupts")
        Rel(board, veh_output, "Writes")
        Rel(eeprom, board, "Is Hosted By")
    
        UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
    }
```

# Components
<img width="1442" height="904" alt="Speeduino Container Diagram" src="https://github.com/user-attachments/assets/deac4178-6504-42a0-b3a3-fe6c567524b8" />
