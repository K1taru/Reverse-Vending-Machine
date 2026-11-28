# Reverse Vending Machine

**Turn accepted plastic and metal items into credits for drinking water.**

This Arduino prototype is designed for people to place a recyclable item at a collection chute, see whether it is accepted, and earn a credit after depositing it. Three credits let someone press a button to dispense water. Unused credits stay available to the next person while the machine remains powered.

## What it does

- **Checks each item:** Sensors look for an object and classify it as metal, plastic, or a material the machine rejects.
- **Sorts accepted items:** A servo driven chute and flapper direct metal and plastic into separate bins. A vibration reading confirms the drop before a credit is added.
- **Tracks water credits:** Each confirmed item earns one credit. The button activates the pump when at least three credits are available.
- **Shows progress:** A 20 × 4 LCD displays prompts, credits, and dispensing status; the serial monitor prints sensor readings for troubleshooting.

This is a hardware prototype. Classification depends on sensor placement and calibration, and the credit count is stored only in memory; resetting or powering off the Arduino clears it.

## Tech stack

![Arduino](https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)

| Technology | Role |
| --- | --- |
| Arduino and C++ sketches | Read sensors, control the sorting servos and pump relay, and manage credits. |
| `Wire`, `LiquidCrystal_I2C`, and `Servo` libraries | Drive the I²C display and servo motors. |
| Proximity, IR, gas, and vibration sensors | Detect and classify items, then confirm a deposit. |
| 20 × 4 LCD, relay, and water pump | Show instructions and dispense water when credits are redeemed. |

## Getting started

1. Review the [materials list](docs/Materials.md) and [wiring guide](docs/Wiring_Guide.md) before connecting the hardware. The [wiring diagram](docs/Wiring%20Diagram.md) shows the v5 pin layout.
2. Install the Arduino IDE and a `LiquidCrystal_I2C` library compatible with the sketch's `lcd.init()` interface. `Wire` and `Servo` are also included by the sketch.
3. Open [`src/RVM_v5.1/RVM_v5.1.ino`](src/RVM_v5.1/RVM_v5.1.ino) in the Arduino IDE, select the board and port for your hardware, then upload it.
4. Check the sensor readings in the serial monitor at **9600 baud**. Adjust the gas threshold, servo positions, and timing constants near the top of the sketch for the assembled machine.

The repository also keeps earlier sketches in [`src/`](src/) for reference. Wiring documentation is written for v5; verify pin assignments against the sketch you upload. Follow the wiring guide's power instructions, especially for the four servos and pump.

> **Safety and liability disclaimer:** These guides and sketches are provided for educational purposes. Building, wiring, and operating the system is at your own risk. You are responsible for checking the instructions, components, and local electrical requirements before use. The project author is not liable for injury, property damage, equipment damage, crop loss, or other losses arising from use of this project.

## How the prototype works

The IR sensor first detects the presence of an item. The sketch then checks the other sensors to choose a material class. Accepted items open the chute and move the flapper toward the appropriate bin. A vibration signal confirms the deposit; if none arrives before the timeout, the machine closes the chute without awarding a credit. Pressing the dispense button with three or more credits runs the pump for a configured duration and subtracts three credits.

The [system mechanics notes](docs/System%20Mechanics.md) describe the intended physical layout and user flow.

## Testing and troubleshooting

Upload [`test/Test_4_Sensors.ino`](test/Test_4_Sensors.ino) to inspect the gas, IR, inductive, and capacitive sensor readings on the LCD and serial monitor. The [wiring guide](docs/Wiring_Guide.md#testing--verification) has hardware checks and troubleshooting steps. The repository does not include automated tests or a hardware validation report.

## License

Released under the [MIT License](LICENCE).
