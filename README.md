# Programmable Robotic Arm with Arduino
<p align="center">
  <img src="robotic-arm-banner.gif" alt="Programmable Robotic Arm: 3 servo joints, 5 saved positions, Arduino Uno" width="100%">
</p>

<p align="center">
  <img alt="Arduino Uno" src="https://img.shields.io/badge/Arduino-Uno-1C1F26">
  <img alt="Servos: 3x SG90" src="https://img.shields.io/badge/Servos-3x%20SG90-E2482D">
  <img alt="Saved positions: 5" src="https://img.shields.io/badge/Saved%20positions-5-12805C">
</p>
A low-cost cardboard robotic arm with three servo joints. You move it by turning three potentiometers, save up to five positions with a button, and then have the arm replay them in order.

Built by a team of four third-year Electronics and Communication Engineering students in 2022.

## Features

- **Manual control:** one potentiometer for each servo
- **Record:** a push button saves the current position of all three servos
- **Replay:** a second push button repeats the saved positions in order
- **Status LEDs:** five LEDs show which positions have been saved
- **Cheap to build:** cardboard frame and hobby servos

## How it works

```mermaid
flowchart LR
    P[3 potentiometers] -->|Analog inputs A0-A2| U[Arduino Uno]
    B[2 push buttons: save and replay] --> U
    U -->|Control signals| S[3 SG90 servos]
    U --> L[5 status LEDs]
    V[Battery pack] -->|Power| S
```

1. Turn the potentiometers. The Arduino reads each voltage and moves the matching servo.
2. Press the save button to store the position. The next LED lights up.
3. Repeat for up to five positions.
4. Press the replay button, and the arm moves through the saved positions.

## Components

| Component | Quantity |
|---|---|
| Arduino Uno and USB cable | 1 |
| Tower Pro SG90 servo motor | 3 |
| Rotary potentiometer | 3 |
| 12 mm push button | 2 |
| LED | 5 |
| 221 ohm resistor (LEDs) | 5 |
| 10k ohm resistor (buttons) | 2 |
| 10 uF capacitor | As needed |
| Battery pack (4 x AAA, 6 V) | 1 |
| Breadboard and jumper wires | - |
| Cardboard for the frame | - |

## Wiring

| Part | Connection |
|---|---|
| Potentiometers | Outer pins to 5V and GND, middle pins to A0, A1 and A2 |
| Servos | Power from the battery pack, signal wires to Arduino digital pins |
| LEDs | Arduino digital pins, each through a 221 ohm resistor |
| Buttons | Arduino digital pins, each with a 10k ohm resistor |

The digital pin numbers are set at the top of the sketch. Connect the battery ground to the Arduino ground, or the servos will not respond correctly.

## Getting started

1. Build the frame and wire the circuit as shown above.
2. Open the `.ino` sketch in the Arduino IDE.
3. Select **Arduino Uno** as the board, then choose the correct port.
4. Upload the sketch.
5. Set a position with the potentiometers and press the save button. Repeat, then press replay.

## Limitations

- The SG90 servos and cardboard frame can only lift small, light objects.
- The arm has no position feedback or object sensing, so it repeats the saved moves whatever is in front of it.

## Future work

- Wireless control with an HC-05 Bluetooth module or NodeMCU, including gesture control
- Stronger metal-gear servos, such as the MG995, for heavier loads
- Ultrasonic and color sensors to detect and sort objects

## Team

Government College of Technology, Coimbatore.

- Sivanesh M
- Mukilan A K
- Gowtham R
- Antosanjay S

