<div align="center">

# KızılElma – Gazebo Harmonic Model

**A flight-ready 1:5 scale model of the Bayraktar KIZILELMA unmanned combat aircraft<br/>
for Gazebo Harmonic, fully wired for ArduPilot (ArduPlane) software-in-the-loop flight.**

![Gazebo Harmonic](https://img.shields.io/badge/Gazebo-Harmonic%20(gz--sim%208)-F58113)
![ArduPilot](https://img.shields.io/badge/ArduPilot-ArduPlane%20SITL-0B5CAD)
![SDF](https://img.shields.io/badge/SDF-1.9-6E7781)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/autonomous%20circuit-tested-2EA44F)
[![License: MIT](https://img.shields.io/badge/license-MIT-0A7BBB)](LICENSE)

<img src="docs/images/01_front_three_quarter.png" alt="KIZILELMA 1:5 model" width="88%"/>

</div>

## About

KızılElma is a detailed, physically simulated model of the KIZILELMA jet-powered unmanned combat aircraft,
built from scratch at 1:5 scale (2.90 m long, 2.00 m wingspan, 15 kg). It is not just a 3D model – every
moving surface is a real joint driven by a servo, the aerodynamics come from sixteen lift/drag surfaces,
and the ArduPilot plugin connects it to ArduPlane, so it can take off from a runway, fly missions and land
by itself.

Clone it, copy one folder, and in a few minutes you can watch it fly an autonomous circuit around the
included test airfield.

## Highlights

- ✈️ **16 separately exported parts** – detailed visual meshes (49k triangles) with a single texture atlas,
  plus lightweight collision meshes (1.1k triangles). All parts share one frame, so they drop into place
  in Gazebo *and* in Blender.
- 🎛️ **Real moving surfaces** – all-moving canards, flaps (used as elevons), ailerons and twin canted
  rudders, each on its own hinge with a position servo.
- 🛞 **Retractable tricycle landing gear** with a steerable nose wheel, rolling wheels and lock-like strut
  servos; the gear retracts and deploys automatically by altitude.
- 🌬️ **Aerodynamics** from 16 `LiftDrag` blocks (wing strips, canards, fins, control-surface deflection,
  fuselage lift and parasitic drag) and a 0–90 N `Thruster` engine.
- 🤖 **Ready for ArduPilot** – tuned ArduPlane parameters, servo mapping, 1 kHz IMU and lock-step
  ArduPilot plugin: runway takeoff, waypoint navigation, automatic landing and fly-by-wire all work.
- 🛫 **Test world and mission included** – a 1.3 km runway at ArduPilot's default SITL location and a
  ready-made autonomous circuit (takeoff → 6 waypoints → runway landing).
- 📐 **Fully documented** – dimensions, mass and inertia of every part, hinge axes, aerodynamic
  coefficients and channel mapping in [docs/SPECIFICATIONS.md](docs/SPECIFICATIONS.md).

## Gallery

| | |
|:---:|:---:|
| <img src="docs/images/06_gazebo_on_runway.png" width="100%"/><br/>On the runway in Gazebo | <img src="docs/images/07_gazebo_in_flight.png" width="100%"/><br/>Airborne over the runway |
| <img src="docs/images/09_gazebo_gear_retracted.png" width="100%"/><br/>In flight, landing gear retracted | <img src="docs/images/08_gazebo_rear_view.png" width="100%"/><br/>Rear view in Gazebo |
| <img src="docs/images/03_parts.png" width="100%"/><br/>The 16 parts, one file each | <img src="docs/images/05_collision_meshes.png" width="100%"/><br/>Simplified collision meshes |
| <img src="docs/images/04_control_surfaces.png" width="100%"/><br/>Canards, flaps, ailerons and rudders | <img src="docs/images/13_landing_gear.png" width="100%"/><br/>Retractable landing gear |
| <img src="docs/images/02_rear_three_quarter.png" width="100%"/><br/>Rear three-quarter view | <img src="docs/images/11_front_view.png" width="100%"/><br/>Front view |
| <img src="docs/images/10_side_view.png" width="100%"/><br/>Side view | <img src="docs/images/12_top_view.png" width="100%"/><br/>Top view |

## Quick start

You need **Ubuntu 22.04**, **Gazebo Harmonic**, **ArduPilot SITL** and the **ardupilot_gazebo** plugin.
If you don't have them yet, the [installation guide](INSTALLATION.md#2-install-the-prerequisites) walks you
through every step.

**1. Install the model**

```bash
cd ~
git clone https://github.com/onurrsen/KizilElma-Gazebo-Harmonic-Model.git
mkdir -p ~/gz_models
cp -r ~/KizilElma-Gazebo-Harmonic-Model/kizilelma ~/gz_models/
echo 'export GZ_SIM_RESOURCE_PATH=$HOME/gz_models:$GZ_SIM_RESOURCE_PATH' >> ~/.bashrc
echo 'export GZ_SIM_SYSTEM_PLUGIN_PATH=$HOME/ardupilot_gazebo/build:$GZ_SIM_SYSTEM_PLUGIN_PATH' >> ~/.bashrc
source ~/.bashrc
```

**2. Start Gazebo** (terminal 1)

```bash
gz sim -v4 -r ~/gz_models/kizilelma/worlds/kizilelma_runway.sdf
```

**3. Start ArduPilot** (terminal 2)

```bash
cd ~/gz_models/kizilelma/ardupilot
~/ardupilot/Tools/autotest/sim_vehicle.py -v ArduPlane -f plane --model JSON --add-param-file=kizilelma.parm --console --map
```

**4. Fly** – wait for `EKF3 IMU0 is using GPS`, then type in terminal 2:

```text
wp load kizilelma_circuit.waypoints
mode auto
arm throttle
```

KIZILELMA accelerates down the runway, lifts off after about 80 m, retracts its gear, flies the circuit at
25 m/s, lowers the gear on approach, lands on the runway and disarms – all in about three minutes.

For the step-by-step tests (model validation, moving each joint by hand, manual FBWA flight, landing gear
switch) and troubleshooting, see **[INSTALLATION.md](INSTALLATION.md)**.

## How it works

```mermaid
flowchart LR
    subgraph GZ["Gazebo Harmonic"]
        direction TB
        M["kizilelma model<br/>18 links · 17 joints"]
        LD["16 × LiftDrag"]
        JPC["12 × JointPositionController<br/>(surfaces, steering, gear)"]
        TH["Thruster (0–90 N)"]
        IMU["IMU (1 kHz)"]
        AP["ArduPilotPlugin"]
        M --- LD & JPC & TH & IMU
        IMU --> AP
        AP --> JPC & TH
    end
    AP <-->|"JSON over UDP<br/>lock-step"| SITL["ArduPlane SITL<br/>kizilelma.parm"]
    SITL <-->|MAVLink| GCS["MAVProxy console and map<br/>(or QGroundControl / Mission Planner)"]
```

ArduPlane computes eight servo outputs (ailerons, canards as elevator, throttle, rudders, two elevons,
nose wheel steering, landing gear). The ArduPilot plugin turns each PWM value into a joint angle or a thrust
command and publishes it on the model's Gazebo topics; Gazebo simulates the physics and sends the IMU and
position data back, step by step. The full channel table is in
[SPECIFICATIONS.md § 8](docs/SPECIFICATIONS.md#8-ardupilot-channels-and-gazebo-topics).

## Specifications at a glance

| | | | |
|---|---|---|---|
| **Scale** | 1:5 | **Mass** | 15.0 kg |
| **Length** | 2.896 m | **Wingspan** | 2.000 m |
| **Height** | 0.705 m | **Wing area** | 1.548 m² |
| **Cruise airspeed** | 25 m/s | **Minimum safe airspeed** | ≈ 18 m/s |
| **Thrust** | 0–90 N | **Control surface travel** | ±25° |
| **Visual / collision triangles** | 49,104 / 1,146 | **Physics step** | 1 ms |

## Repository layout

```text
KizilElma-Gazebo-Harmonic-Model/
├── kizilelma/                        the Gazebo model – copy this folder to ~/gz_models
│   ├── model.config
│   ├── model.sdf                     links, joints, LiftDrag, servos, thruster, ArduPilot plugin
│   ├── meshes/
│   │   ├── visual/                   16 detailed parts (.dae) + kizilelma_atlas.png texture
│   │   └── collision/                16 simplified collision parts
│   ├── worlds/
│   │   └── kizilelma_runway.sdf      test world with a 1.3 km runway
│   └── ardupilot/
│       ├── kizilelma.parm            ArduPlane parameters
│       └── kizilelma_circuit.waypoints   autonomous circuit: takeoff → 6 waypoints → landing
├── docs/
│   ├── SPECIFICATIONS.md             dimensions, mass & inertia, joints, aerodynamics, channels
│   └── images/                       renders and Gazebo screenshots
├── INSTALLATION.md                   installation and testing guide
├── LICENSE                           MIT License
└── README.md
```

## Documentation

| Document | Contents |
|---|---|
| [INSTALLATION.md](INSTALLATION.md) | Prerequisites, installation, five step-by-step tests with expected results, using the model in your own world, troubleshooting, verified configurations |
| [docs/SPECIFICATIONS.md](docs/SPECIFICATIONS.md) | Axes and origin, overall dimensions, every part's size and centre, hinge axes and limits, mass and inertia, LiftDrag coefficients, ArduPilot channel mapping, known limitations |

## Limitations

The geometry is approximated from published overall dimensions and photographs, and the masses, inertia,
thrust and aerodynamic coefficients are estimates – the model flies well, but its flight behaviour does not
represent the real aircraft. There are no gear doors or wheel brakes, and wind has not been tested yet. See
[SPECIFICATIONS.md § 10](docs/SPECIFICATIONS.md#10-known-limitations) for the full list.

## Disclaimer

This is an independent, unofficial hobby project made for simulation and education. It is **not**
affiliated with, endorsed by or connected to Baykar in any way, and it is not an official Baykar product.
"Bayraktar" and "KIZILELMA" are names and trademarks of their respective owner and are used here only to
identify the aircraft that the model depicts.

## License

Released under the [MIT License](LICENSE): you may use, modify and share the model, including in your own
projects, as long as the copyright notice is kept. The license covers the files in this repository; it
does not grant any rights to the "Bayraktar" or "KIZILELMA" names (see the disclaimer above).

## Author

Made by **Onur Sen** ([onurrsen](https://github.com/onurrsen)).
Questions, ideas and bug reports are welcome – please open an issue.
