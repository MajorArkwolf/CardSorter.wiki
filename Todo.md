List of Todo's for the entire project including Hardware, software and integration

## Running software
- Find a way to easily distribute updates to the system if need be.
- Keep logs of states when things fail.

## Software
- Database to store discovered cards.
- Unknown pile output file with a way to quickly insert them into a db once identified.
- A way to know if a card is upside down or face down (face down cards should go into the unknown pile)
- Running total of cards in each pile and a way to easily reset a pile to 0 when full.
- Feature: integrate with Home Assistant to track state (MQTT maybe?)

## Circuit System
- Calibration system (needed for the photovoltaic sensor)
- Un-hard code values that are currently being set inside circuit-constructor
- Get power supply setup to power the boards.
- Finalise communication method with boards (serial, network, mixture, etc)

## Feeder System
- Implement speed control via pwn for Motor Controller
- Make an easy connect/disconnect plug for the motor
- Research how the motor will behave when distributing cards

## Capture System
- Better mount setup for the top section to avoid slipping off.
- Fix connectors required to a structure and tidy cables

## Distribution System
- Finish construction of the slides
- Mount stepper motor
- Implement stepper motor controller in software
- Fix Arduino to structure
- Design how this system will mount to the existing system.
- Research if stepper motor will need a calibration step (2 hair switches on top and bottom?)