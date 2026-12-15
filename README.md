# 🐢 Tortuga — Thrust Vector Control Rocket

Tortuga is an amateur model rocket that steers itself. A flight computer reads its orientation and tilts the motor on a two-axis gimbal (pitch and roll) to keep the rocket pointed straight up, with no fins needed for stability.

This repo contains the flight software, the flight computer PCB, and the design notes for the rocket.

> **Status:** 🚧 In development. The flight computer is being redesigned to add pyro channels for parachute deployment.

---

## ✨ Features

- **Active stabilization:** a PID controller drives pitch and roll gimbal servos from IMU data
- **Flight state machine:** `IDLE (launchpad) → TAKEOFF → ASCENT → APOGEE → DESCENT → LANDING`
- **Data logging:** sensor and state data is logged to the Teensy's onboard microSD card
- **Pyro-fired parachute deployment:** the flight computer fires the ejection charge at apogee instead of using the motor's ejection charge
- **Safe arming:** a relay in series with each pyro MOSFET keeps the channel dead until it's armed over Bluetooth on the pad
- **Arming feedback:** a status LED and buzzer show what state the rocket is in
- **Adjustable gimbal limit:** the maximum gimbal deflection (DOF limit) is a single config value
- **Modular code:** a dedicated pins file and a layout that lets new features be added without restructuring

---

## 🔧 Hardware

| Component | Purpose |
|---|---|
| **Teensy 4.1** | Flight computer (with onboard microSD for logging) |
| **MPU6050** | 6-axis IMU (gyro and accelerometer) for orientation |
| **BMP280** | Barometric pressure sensor for altitude and apogee detection |
| **2× servos** | Pitch and roll motor gimbal |
| **MOSFET pyro channel(s)** | Fire the ejection charge |
| **SRD-05VDC-SL-C relay** | Hardware arm/disarm in series with the pyro MOSFET |
| **Bluetooth module** | Arming on the pad |
| **Status LED + buzzer** | State and arming feedback |

### Airframe
- **Diameter:** 76 mm
- **Motor:** Estes F15-4
- **Mass budget:** about 595 g total (tight! Bulkheads and ejection get roughly 20–30 g)
- **Recovery:** parachute deployed by a flight-computer-fired pyro charge

### PCB
The current flight computer PCB is built around breakout boards, with MOSFET pyro channels added. A bare-chip version is planned for later. Design files are in 

---

## 💻 Software

Written in **C++** using **PlatformIO** in VS Code. Adafruit libraries are used where possible.

### Project structure

```
Tortuga-Thrust-Vector-Control/
├── include/
│   ├── pins.h          # All pin assignments in one place
│   └── config.h        # Tunables: gimbal limit, PID gains, thresholds
├── src/
│   ├── main.cpp        # Setup + main loop
│   ├── state_machine   # Flight states and transitions
│   ├── sensors         # IMU + barometer reading and filtering
│   ├── control         # PID controller + gimbal output
│   ├── logger          # microSD data logging
│   └── pyro            # Arming + ejection charge firing
├── hardware/           # PCB and CAD files
├── sim/                # PID tuning simulator (planned)
└── platformio.ini
```

> Update this tree to match your actual files.

### Build and upload

1. Install [VS Code](https://code.visualstudio.com/) and the [PlatformIO extension](https://platformio.org/install/ide?install=vscode).
2. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/Tortuga-Thrust-Vector-Control.git
   ```
3. Open the folder in VS Code. PlatformIO installs the dependencies automatically.
4. Plug in the Teensy 4.1, then click **Upload** (→) in the PlatformIO toolbar.

### Flight states

| State | Entered when | What happens |
|---|---|---|
| `IDLE` | Power on | Sensors calibrate, waits on the pad, can be armed over Bluetooth |
| `TAKEOFF` | Launch acceleration detected | Logging speeds up, TVC turns on |
| `ASCENT` | Motor burning / coasting up | PID keeps the rocket vertical |
| `APOGEE` | Altitude stops increasing | Pyro fires, parachute deploys |
| `DESCENT` | After deployment | TVC off, logging continues |
| `LANDING` | Altitude stable on the ground | Data saved, buzzer helps you find the rocket |

---

## ⚠️ Safety

- Pyro channels stay **disarmed** until the rocket is on the pad and armed over Bluetooth.
- Never power the board with the ejection charge connected while you're working on it.
- Follow the [NAR Model Rocket Safety Code](https://www.nar.org/safety-information/model-rocket-safety-code/) and fly at an organized launch.
- Ground-test the ejection system before flying.

---

## 🗺️ Roadmap

- [ ] Finish the PCB redesign with MOSFET pyro channels
- [ ] Redesign the AV bay
- [ ] Build a PID simulator for tuning the TVC controller
- [ ] Flight tests
- [ ] Compare a PID controller with a reinforcement-learning controller (fly both and write it up)
- [ ] Bare-chip flight computer PCB

---

## Photos

<img width="606" height="752" alt="image" src="https://github.com/user-attachments/assets/1eb7347e-d0d7-43f5-b5bd-7bec03709b7c" />
<img width="3024" height="4032" alt="IMG_0652" src="https://github.com/user-attachments/assets/98111242-bc1d-4b3c-8db8-f7791db4745f" />
<img width="677" height="862" alt="image" src="https://github.com/user-attachments/assets/c28aa67f-69c6-43f5-b459-690186f63ed1" />
<img width="1208" height="502" alt="image" src="https://github.com/user-attachments/assets/cb316e36-d836-4932-a6a9-0efb9659a61a" />
<img width="1362" height="953" alt="image" src="https://github.com/user-attachments/assets/4db845dd-03eb-4fc9-82e6-9474cca82499" />


## 📄 License

This project is licensed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.
