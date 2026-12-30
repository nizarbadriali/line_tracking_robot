# Line Tracking Robot

An ESP32-based autonomous robot that follows a black line using a seven-photoresistor sensor array and a PID controller that can be tuned live with potentiometer knobs.

**[Project website, with build photos and competition videos](https://assemblyweb.netlify.app/)**

![The finished robot](docs/images/final-robot.jpg)

Built by Team KANT (#69) for ECE 5 Lab 4 at UC San Diego.

## How it works

Each pass of the main loop:

1. **Reads the knobs.** Four potentiometers set speed, P, I and D, so the robot can be retuned at the track without uploading new code.
2. **Reads the sensors.** Each photoresistor is scaled to roughly 0 (white) to 100 (black) using values measured during calibration.
3. **Finds the line.** The darkest sensor and its neighbors are combined in a weighted average, giving an error from -3 (line at far left) to +3 (line at far right).
4. **Runs PID.** The error becomes a turn value, with the integral term limited to prevent wind-up.
5. **Drives the motors.** The turn value is added to the left motor's speed and subtracted from the right's. A motor reverses if its speed goes negative.

## Hardware

- ESP32 development board
- L298N dual H-bridge motor driver
- 2 DC gear motors with wheels, plus a front ball caster
- 7 photoresistors, each in a voltage divider with a 10 kΩ resistor
- 4 potentiometers
- LEDs under the front, for steady light and calibration status
- 3D-printed chassis, adapted in Onshape from the course design
- Taped light shield around the sensors

### Pin map

Left and right are as seen from behind the robot.

| Function | GPIO |
| --- | --- |
| Photoresistors, left to right | 1, 2, 3, 4, 5, 6, 7 |
| Speed / P / I / D potentiometers | 13 / 12 / 11 / 10 |
| Left motor ENA / IN1 / IN2 | 42 / 41 / 40 |
| Right motor ENB / IN3 / IN4 | 37 / 39 / 38 |
| LEDs | 46 |

## Running it

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and ESP32 board support.
2. In the Library Manager, install [**L298N** by Andrea Lombardo](https://github.com/AndreaLombardo/L298N).
3. Open [`firmware/line_follower/line_follower.ino`](firmware/line_follower/line_follower.ino), select your board and port, and upload.
4. Calibrate. This runs at every power-up or reset:
   - Hold the sensors over **white**. The LEDs blink four times, then stay on briefly while it measures.
   - When the LEDs go dark, move the sensors over **black**. About two seconds later the blinking and measurement repeat.
   - The LEDs come back on. Place the robot on the line; it starts driving after about two seconds.
5. Tune with the knobs. We kept P higher than I and D.

To debug over USB, set `PRINTALLDATA` to `1` and open the Serial Monitor at 9600 baud. Set it back to `0` before running on the track, because printing slows the control loop.

## Build

| Potentiometers | Photoresistor array |
| --- | --- |
| ![Potentiometers on a breadboard](docs/images/potentiometers.jpg) | ![Photoresistors on a breadboard](docs/images/photoresistors.jpg) |

| Motor driver and ESP32 | Hot-glue strain relief |
| --- | --- |
| ![Motors wired to the L298N](docs/images/motor-driver.jpg) | ![Glued motor solder joints](docs/images/motor-strain-relief.jpg) |

| Chassis CAD | Chassis CAD, second view |
| --- | --- |
| ![Chassis in Onshape](docs/images/chassis-cad-1.png) | ![Chassis from another angle](docs/images/chassis-cad-2.png) |

<details>
<summary>Assembled robot, before the light shield</summary>

![Assembled robot from above](docs/images/assembled-robot.jpg)

</details>

## Competition results

| Event | Result | Speed setting |
| --- | --- | --- |
| Frequency track | Passed | Middle |
| Lap counter | 3 laps | Low, to hold the line through turns |
| Drag race | Last place | Maximum |

## Repository layout

```
firmware/line_follower/   Arduino sketch
docs/images/              Build photos and CAD renders
```

## Credits

**Team KANT:** Kevin Nguyen, Alex Chrikjian, Nizar Ali, Tanzim Rahman

The firmware is based on the UCSD ECE 5 Lab 4 code (V 4.0) by MingWei Yeoh, Korey Huynh and Karcher Morris. Their header is kept in the sketch.
