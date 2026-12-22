# simplefoc/Arduino-FOC

> **Arduino library** for field-oriented control of BLDC and stepper motors, across multiple microcontrollers.

## The problem
FOC control is complex to write and existing solutions are tied to specific hardware.
Changing microcontroller or sensor often means rewriting everything.

## What it actually does
The motor classes read a sensor, compute the phases and drive a PWM driver.
The low-level code is specific to each family: STM32, ESP32, Teensy, RP2040, SAMD and others.
Torque, velocity and position loops, with optional current sensing.
`Commander` allows tuning over the serial port.

## How it is wired
```mermaid
flowchart TD
  base["FOCMotor.cpp"] --> bldc["BLDCMotor.cpp"]
  base --> step["StepperMotor.cpp"]
  sens["src/sensors/"] --> bldc
  bldc --> drv["src/drivers/"]
  drv --> hws["hardware_specific/"]
  bldc --> cs["src/current_sense/"]
  cmd["Commander.cpp"] --> bldc
```

## Trying it
```bash
cd #Arduino libraries folder
git clone https://github.com/simplefoc/Arduino-FOC.git
```

## Cost and gotchas
Free MIT library, but motor, driver, sensor and board have to be bought.
Contributions go to the `dev` branch.

## What it is not
Not a plug-and-play product: loop tuning and wiring are your responsibility.
Not limited to official SimpleFOC boards.

## Alternatives
No alternative named in the README.

## For you
Skip for a data / AI / MLOps profile: this is embedded and robotics, useful only for a hardware project.
