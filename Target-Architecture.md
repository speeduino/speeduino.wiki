# Overview
This page captures the target architecture for the Speeduino firmware:
* This is the future state: we're not here yet.
* It uses the [C4 Model](https://c4model.com/) terminology & diagram style.

# [System Context](https://c4model.com/diagrams/system-context)
![Context](images/Firmware-Context.drawio.svg)

# [Components](https://c4model.com/diagrams/component)
![Container](images/Container-Diagram.drawio.svg)

## Controller
Each controller:
* Implements the control algorithm for a piece of functionality. E.g. the fan.
* The per-controller control algorithm is implementation defined.
  * Simple (E.g. on/off), complex (E.g. closed loop), user select-able etc.
* Should be as self contained as possible.

At a minimum, each controller exposes functions to:
1. Initialize. This is run on device startup: pins are setup, any other one-off choices made etc.
2. Control. This is called regularly by the orchestrator. E.g. on every loop

# How to edit the diagrams
1. Clone the wiki
2. Edit the appropriate `.drawio.svg` file. E.g. using [draw.io](https://app.diagrams.net/)
3. Commit your changes
