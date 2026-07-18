# Overview
This document uses the [C4 Model[https://c4model.com/) terminology & diagram style.

# Context
```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    %% Define System Context Elements
    firmware["<b>Firmware</b><br/>[Software System]<br/>Speeduino Firmware"]
    cpu["<b>CPU</b><br/>[Hardware System]<br/>CPU. E.g. ATmega2560, ARM Cortex-M7"]
    board["<b>Board</b><br/>[Hardware System]<br/>Board and shield hosting the CPU. E.g. Arduino Mega 2560 Rev3, Teensy 4.1"]
    eeprom["<b>EEPROM</b><br/>[Hardware System]<br/>Permanent Storage"]
    
    veh_output["<b>Vehicle Hardware (Output)</b><br/>[Hardware System]<br/>Various outputs. E.g. injectors, idle stepper motor"]
    veh_demand["<b>Vehicle Hardware (On Demand)</b><br/>[Hardware System]<br/>Sensors that are read on demand. E.g. Throttle Position Sensor"]
    veh_interrupt["<b>Vehicle Hardware (Interrupt)</b><br/>[Hardware System]<br/>Sensors that send interrupts. E.g. Crank Position Sensor, Cam Position"]

    %% Styles to mimic C4 colors
    classDef software fill:#1061B0,stroke:#0D5091,color:#ffffff,rx:5;
    classDef hardware fill:#8C8496,stroke:#736782,color:#ffffff,rx:5;
    classDef boardStyle fill:#23A2D9,stroke:#0E7DAD,color:#ffffff,rx:10;
    
    class firmware software;
    class cpu,veh_output,veh_demand,veh_interrupt hardware;
    class board,eeprom boardStyle;

    %% Relationships
    firmware -->|Runs on| cpu
    cpu -->|Is Hosted By| board
    board -->|Pin Definitions| firmware
    firmware <-->|I/O| board
    
    board -->|Reads| veh_demand
    veh_interrupt -->|Interrupts| board
    board -->|Writes| veh_output
    eeprom -->|Is Hosted By| board
```

# Components