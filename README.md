# Arduino Smart Robot Car

An Arduino-based four-motor robotic car featuring Bluetooth control, ultrasonic obstacle avoidance, and object following. This educational robotics project demonstrates embedded C++ programming, sensor-based decision making, and PWM motor control.

## Features

- Bluetooth manual control via `SoftwareSerial`.
- Forward, backward, lateral, diagonal, rotational, and drift movement commands.
- Ultrasonic obstacle avoidance with distance-based movement decisions.
- Ultrasonic object-following mode.
- Four-channel PWM motor speed control.

## Technologies and hardware

- Arduino-compatible microcontroller (exact model not specified in the source)
- Arduino IDE / Arduino C++
- `SoftwareSerial` library
- Ultrasonic distance sensor
- Bluetooth serial module
- Four motors and compatible motor-driver circuitry (L293D mentioned in source comments)

## Project structure

```text
Arduino-Smart-Robot-Car/
├── SmartRobotCar/
│   └── SmartRobotCar.ino
├── README.md
└── .gitignore
```

## How it works

The sketch receives serial commands framed by `%` and `#`, interprets the command character, and selects a movement or operating mode. The motor-control function sets four PWM outputs and sends a direction value through a shift register interface. The ultrasonic sensor measures distance for obstacle avoidance and object-following modes.

| Mode | Function |
| --- | --- |
| Manual control | Processes Bluetooth movement commands |
| Obstacle avoidance | Checks front distance and chooses forward motion, stopping, reversing or turning |
| Object following | Adjusts motion according to the measured front distance |
| Stop | Sets motor PWM outputs to zero |

## Opening the project

Open `SmartRobotCar/SmartRobotCar.ino` in the Arduino IDE to inspect the firmware. The sketch uses `SoftwareSerial`. The exact board, wiring diagram, Bluetooth app, and motor-driver configuration were not provided with the source document.

## Project status and limitations

The sketch was recovered from a supplied PDF and formatted for GitHub. Its original executable logic has been preserved. It has not been compiled against a specific Arduino board or tested on hardware during this preparation. The source has no explicit Bluetooth-loss watchdog and does not distinguish all invalid ultrasonic readings from valid distances. These limitations should be addressed before operating a physical robot. Use adult or instructor supervision for hardware testing.

## Learning outcomes

- Embedded programming with Arduino C++
- Serial communication and command parsing
- Ultrasonic sensing and rule-based control
- Motor direction and speed management

## Source and attribution

The firmware was extracted from the project source PDF. Original authorship and licensing were not specified in that document; confirm permission and credit before publishing third-party code. No license has been assigned here.
