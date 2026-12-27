# Installation & Testing Guide

This guide takes you from a fresh Ubuntu installation to a KIZILELMA that takes off, flies a circuit and
lands on its own in Gazebo Harmonic with ArduPilot SITL. Each test has an **expected result**, so you know
at every step that the installation is working.

**Contents**

1. [Requirements](#1-requirements)
2. [Install the prerequisites](#2-install-the-prerequisites)
3. [Install the KIZILELMA model](#3-install-the-kizilelma-model)
4. [Test 1 – Validate the model files](#4-test-1--validate-the-model-files)
5. [Test 2 – Load the model in Gazebo](#5-test-2--load-the-model-in-gazebo)
6. [Test 3 – Move the joints by hand (no ArduPilot)](#6-test-3--move-the-joints-by-hand-no-ardupilot)
7. [Test 4 – Autonomous circuit with ArduPilot SITL](#7-test-4--autonomous-circuit-with-ardupilot-sitl)
8. [Test 5 – Manual flight (FBWA) and landing gear switch](#8-test-5--manual-flight-fbwa-and-landing-gear-switch)
9. [Using the model in your own world](#9-using-the-model-in-your-own-world)
10. [Troubleshooting](#10-troubleshooting)
11. [Verified configurations](#11-verified-configurations)

---

## 1. Requirements

| Component | Version |
|---|---|
| Operating system | Ubuntu 22.04 LTS (Jammy) – tested. Ubuntu 24.04 with Gazebo Harmonic should also work but has not been tested. |
| Simulator | [Gazebo Harmonic](https://gazebosim.org/docs/harmonic/install) (gz-sim 8) |
| Autopilot | [ArduPilot](https://github.com/ArduPilot/ardupilot) ArduPlane SITL – tested with 4.7.0-dev (master branch) |
| Bridge | [ardupilot_gazebo](https://github.com/ArduPilot/ardupilot_gazebo) plugin, built for Harmonic |
| Graphics | OpenGL 3.3 capable GPU for the Gazebo window (the headless server `gz sim -s` needs no GPU) |

> [!NOTE]
> The parameter file uses the parameter names introduced in ArduPlane 4.5 (`AIRSPEED_CRUISE`,
> `ROLL_LIMIT_DEG`, `PTCH_LIM_MAX_DEG`, …). Older releases will not load it correctly, so use a recent
> ArduPilot – the master branch is what this model was tested with.

If you already have Gazebo Harmonic, ArduPilot SITL and `ardupilot_gazebo` working, skip to
[section 3](#3-install-the-kizilelma-model).

## 2. Install the prerequisites

### 2.1 Gazebo Harmonic

Binary installation from the official OSRF repository
([official guide](https://gazebosim.org/docs/harmonic/install_ubuntu)):

```bash
sudo apt-get update
sudo apt-get install curl lsb-release gnupg
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt-get update
sudo apt-get install gz-harmonic
```

Check it:

```bash
gz sim --versions
```

The output must start with `8.` (for example `8.15.0`).

### 2.2 ArduPilot SITL

([official guide](https://ardupilot.org/dev/docs/building-setup-linux.html))

```bash
cd ~
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd ardupilot
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile
./waf configure --board sitl
./waf plane
```

Log out and back in (or open a new terminal) after `install-prereqs-ubuntu.sh`, so that the new `PATH`
(MAVProxy, `sim_vehicle.py`) is active. `./waf plane` must finish with `'plane' finished successfully`.

### 2.3 ardupilot_gazebo plugin

([official guide](https://github.com/ArduPilot/ardupilot_gazebo#installation))

```bash
sudo apt update
sudo apt install libgz-sim8-dev rapidjson-dev
sudo apt install libopencv-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl
cd ~
git clone https://github.com/ArduPilot/ardupilot_gazebo
cd ardupilot_gazebo
export GZ_VERSION=harmonic
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
make -j4
```

Check it:

```bash
ls ~/ardupilot_gazebo/build/libArduPilotPlugin.so
```

## 3. Install the KIZILELMA model

### 3.1 Get the files and copy the model

```bash
cd ~
git clone https://github.com/onurrsen/KizilElma-Gazebo-Harmonic-Model.git
mkdir -p ~/gz_models
cp -r ~/KizilElma-Gazebo-Harmonic-Model/kizilelma ~/gz_models/
```

> [!TIP]
> If you want `git pull` to update the installed model automatically, create a symbolic link instead of
> copying: `ln -s ~/KizilElma-Gazebo-Harmonic-Model/kizilelma ~/gz_models/kizilelma`

After this step the model folder looks like this:

```text
~/gz_models/kizilelma/
├── model.config
├── model.sdf                      links, joints, LiftDrag, servos, thruster, ArduPilot plugin
├── meshes/
│   ├── visual/                    16 detailed parts (.dae) + kizilelma_atlas.png texture
│   └── collision/                 16 simplified collision parts (*_col.dae)
├── worlds/
│   └── kizilelma_runway.sdf       test world with a runway
└── ardupilot/
    ├── kizilelma.parm             ArduPlane parameters
    └── kizilelma_circuit.waypoints   takeoff, 6 waypoints, runway landing
```

> [!IMPORTANT]
> Keep `kizilelma_atlas.png` next to the visual `.dae` files – without it the parts are shown without
> colours.

### 3.2 Tell Gazebo where the model and the plugin are

Add these two lines to the end of `~/.bashrc` (only once – skip any line that is already there):

```bash
echo 'export GZ_SIM_RESOURCE_PATH=$HOME/gz_models:$GZ_SIM_RESOURCE_PATH' >> ~/.bashrc
echo 'export GZ_SIM_SYSTEM_PLUGIN_PATH=$HOME/ardupilot_gazebo/build:$GZ_SIM_SYSTEM_PLUGIN_PATH' >> ~/.bashrc
```

Open a **new terminal** (or run `source ~/.bashrc`) and check:

```bash
echo $GZ_SIM_RESOURCE_PATH
echo $GZ_SIM_SYSTEM_PLUGIN_PATH
```

The first line must contain `/home/<your user>/gz_models`, the second `/home/<your user>/ardupilot_gazebo/build`.

> [!WARNING]
> If a later line in `~/.bashrc` sets `GZ_SIM_RESOURCE_PATH=...` **without** `:$GZ_SIM_RESOURCE_PATH` at
> the end, it overwrites the path above and Gazebo will not find the model. Put the KIZILELMA lines last,
> or add `$HOME/gz_models` to that line.

## 4. Test 1 – Validate the model files

```bash
gz sdf -k ~/gz_models/kizilelma/model.sdf
gz sdf -k ~/gz_models/kizilelma/worlds/kizilelma_runway.sdf
```

**Expected result:** both commands print `Valid.`

## 5. Test 2 – Load the model in Gazebo

```bash
gz sim -v4 -r ~/gz_models/kizilelma/worlds/kizilelma_runway.sdf
```

**Expected result:**

- Gazebo opens with a green field and an asphalt runway running east (+X), 1.3 km long and 30 m wide.
- KIZILELMA stands still on its three wheels near the western threshold of the runway, exactly at
  `0 0 0`, in its grey livery.
- The terminal shows `Loaded system [ArduPilotPlugin]`, sixteen `Loaded system [gz::sim::systems::LiftDrag]`
  lines, twelve `JointPositionController` lines, one `Thruster` and one `Imu`.
- There is **no** `Unable to find uri[model://kizilelma]` and **no** `Failed to load system plugin` message.

![KIZILELMA on the runway](docs/images/06_gazebo_on_runway.png)

Leave Gazebo running for Test 3.

## 6. Test 3 – Move the joints by hand (no ArduPilot)

Every moving part listens to its own Gazebo topic (angles in **radians**, thrust in **newtons**). With
Gazebo running from Test 2, open a second terminal:

```bash
# control surfaces: + = trailing edge down (flaps, ailerons), leading edge up (canards), nose right (rudders)
gz topic -t /kizilelma/canard_left    -m gz.msgs.Double -p 'data: 0.4'
gz topic -t /kizilelma/flap_left      -m gz.msgs.Double -p 'data: 0.4'
gz topic -t /kizilelma/aileron_right  -m gz.msgs.Double -p 'data: 0.4'
gz topic -t /kizilelma/rudder_left    -m gz.msgs.Double -p 'data: 0.3'
gz topic -t /kizilelma/nose_gear_fork -m gz.msgs.Double -p 'data: 0.3'
```

**Expected result:** each surface turns to the commanded angle within a fraction of a second and holds it.
Put everything back to neutral:

```bash
for s in canard_left canard_right flap_left flap_right aileron_left aileron_right rudder_left rudder_right nose_gear_fork; do
  gz topic -t /kizilelma/$s -m gz.msgs.Double -p 'data: 0'
done
```

Engine thrust (the aircraft starts rolling down the runway, `0` stops the engine):

```bash
gz topic -t /model/kizilelma/joint/engine_joint/cmd_thrust -m gz.msgs.Double -p 'data: 30'
gz topic -t /model/kizilelma/joint/engine_joint/cmd_thrust -m gz.msgs.Double -p 'data: 0'
```

Landing gear (on the ground the aircraft settles onto its belly – that is expected):

```bash
gz topic -t /kizilelma/nose_gear_strut -m gz.msgs.Double -p 'data: 1.763'
gz topic -t /kizilelma/main_gear_left  -m gz.msgs.Double -p 'data: 1.746'
gz topic -t /kizilelma/main_gear_right -m gz.msgs.Double -p 'data: 1.746'
```

**Expected result:** the nose strut folds forward and the main struts fold forward and inward into their
wells in about 2.5 s; sending `data: 0` to the same three topics extends them again.

| Topic | Range | Meaning |
|---|---|---|
| `/kizilelma/canard_left`, `/kizilelma/canard_right` | ±0.52 rad | + = leading edge up (nose up) |
| `/kizilelma/flap_left`, `/kizilelma/flap_right` | −0.52 … +0.70 rad | + = trailing edge down |
| `/kizilelma/aileron_left`, `/kizilelma/aileron_right` | ±0.52 rad | + = trailing edge down |
| `/kizilelma/rudder_left`, `/kizilelma/rudder_right` | ±0.52 rad | + = trailing edge right (nose right) |
| `/kizilelma/nose_gear_fork` | ±0.70 rad | + = steer right |
| `/kizilelma/nose_gear_strut` | 0 … 1.763 rad | 0 = extended, 1.763 = retracted |
| `/kizilelma/main_gear_left`, `/kizilelma/main_gear_right` | 0 … 1.746 rad | 0 = extended, 1.746 = retracted |
| `/model/kizilelma/joint/engine_joint/cmd_thrust` | 0 … 90 N | engine thrust |

When you are done, stop Gazebo with `Ctrl+C` so that the next test starts with the aircraft back at the
runway threshold.

## 7. Test 4 – Autonomous circuit with ArduPilot SITL

This is the main test: ArduPilot takes off, flies a circuit around the airfield and lands on the runway.

**Terminal 1 – Gazebo:**

```bash
gz sim -v4 -r ~/gz_models/kizilelma/worlds/kizilelma_runway.sdf
```

**Terminal 2 – ArduPilot.** Start it from the model's own `ardupilot` folder, so that parameters saved by
other aircraft (`eeprom.bin`) cannot mix in:

```bash
cd ~/gz_models/kizilelma/ardupilot
~/ardupilot/Tools/autotest/sim_vehicle.py -v ArduPlane -f plane --model JSON --add-param-file=kizilelma.parm --console --map
```

The MAVProxy console and map windows open. Wait until the console shows **`EKF3 IMU0 is using GPS`**
(about 20–30 seconds). Then type these commands in terminal 2, one by one:

```text
wp load kizilelma_circuit.waypoints
mode auto
arm throttle
```

If arming is refused with a `PreArm` / `Arm:` message right after start-up (for example
`Gyros inconsistent`), wait a few seconds and type `arm throttle` again.

**Expected result** – the aircraft flies the whole mission by itself in about 3 minutes:

1. It accelerates along the runway and lifts off after roughly 80 m at about 23 m/s.
2. While climbing through 30 m the landing gear retracts (`LandingGear: RETRACT`).
3. It flies a left-hand circuit of about 1.6 km × 0.35 km at 55–65 m and 25 m/s.
4. When the landing approach starts, the gear comes down again (`LandingGear: DEPLOY`).
5. It flares at 3 m, touches down at the start of the runway, rolls out about 150 m and stops on the centreline.
6. 15 seconds later it disarms by itself (`Auto disarmed`).

The mission in `kizilelma_circuit.waypoints` (positions relative to the start point, altitudes above it):

| # | Command | Position | Altitude |
|---|---|---|---|
| 0 | Home | 0 m, 0 m (runway threshold) | 0 m (584 m AMSL) |
| 1 | NAV_TAKEOFF (12° pitch) | 350 m east | 40 m |
| 2 | NAV_WAYPOINT | 650 m east | 55 m |
| 3 | NAV_WAYPOINT | 780 m east, 300 m north | 65 m |
| 4 | NAV_WAYPOINT | 360 m north | 65 m |
| 5 | NAV_WAYPOINT | 750 m west, 300 m north | 55 m |
| 6 | NAV_WAYPOINT | 860 m west | 45 m |
| 7 | NAV_WAYPOINT | 560 m west (final approach) | 33 m |
| 8 | NAV_LAND | 20 m east, on the runway | 0 m |

![KIZILELMA in flight with the gear retracted](docs/images/09_gazebo_gear_retracted.png)

## 8. Test 5 – Manual flight (FBWA) and landing gear switch

Restart both terminals as in Test 4, wait for `EKF3 IMU0 is using GPS`, then type:

```text
mode takeoff
arm throttle
```

The aircraft takes off and climbs to 60 m (the gear retracts on the way). Then fly it yourself in
FBWA (fly-by-wire) mode:

```text
rc 3 1400
mode fbwa
rc 1 1700
rc 1 1500
rc 2 1700
rc 2 1500
```

| Command | Effect |
|---|---|
| `rc 3 1400` | Throttle. Set it **before** `mode fbwa`, because in FBWA the throttle comes from the RC input. |
| `rc 1 1700` / `rc 1 1300` / `rc 1 1500` | Bank right / bank left / wings level |
| `rc 2 1700` / `rc 2 1300` / `rc 2 1500` | Nose up / nose down / level |
| `rc 7 1900` / `rc 7 1100` | Landing gear switch: retract / extend |
| `mode rtl` | Return to the airfield and circle at 80 m |

The landing gear also works automatically in every mode: it retracts when climbing through 30 m and
deploys when descending through 15 m (`LGR_RETRACT_ALT` / `LGR_DEPLOY_ALT`). To use the switch, first send
`rc 7 1900` and then `rc 7 1100` – ArduPilot only reacts when it sees the switch **change**.

**Expected result:**

- `rc 1 1700` banks the aircraft to about 22° right, `rc 1 1300` to about 22° left, and `rc 1 1500`
  levels the wings again (more stick gives more bank, up to the 55° limit).
- `rc 2 1700` raises the nose by about 8°, `rc 2 1300` lowers it by about 8°.
- `rc 7 1100` extends the gear (`LandingGear: DEPLOY`), `rc 7 1900` retracts it (`LandingGear: RETRACT`).

## 9. Using the model in your own world

The easiest way is to copy `worlds/kizilelma_runway.sdf` and edit it – the required systems and the
location are already set there. If you write your own world, make sure it has:

```xml
<physics name="1ms" type="ignore">
  <max_step_size>0.001</max_step_size>
  <real_time_factor>1</real_time_factor>
</physics>
<plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
<plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
<plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
<plugin filename="gz-sim-imu-system" name="gz::sim::systems::Imu"/>

<include>
  <uri>model://kizilelma</uri>
  <pose>0 0 0 0 0 0</pose>
</include>
```

- Keep the 1 ms physics step: the IMU and the ArduPilot lock-step run at 1000 Hz.
- The `<spherical_coordinates>` of the test world (−35.363261, 149.165230, 584 m) is ArduPilot's default
  SITL location (CMAC). The waypoint file uses the same coordinates. If you move the world somewhere
  else, start `sim_vehicle.py` with a matching `--custom-location=LAT,LON,ALT,HEADING` and create a new
  mission.
- The model's origin is on the ground plane, so `<pose>0 0 0 0 0 0</pose>` puts it on its wheels.

## 10. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Unable to find uri[model://kizilelma]`, or the world loads without the aircraft | `GZ_SIM_RESOURCE_PATH` does not contain the folder that **holds** `kizilelma/` (e.g. `~/gz_models`). Check with `echo $GZ_SIM_RESOURCE_PATH`, open a new terminal after editing `~/.bashrc`, and see the warning in [section 3.2](#32-tell-gazebo-where-the-model-and-the-plugin-are). |
| `Failed to load system plugin [ArduPilotPlugin]` | `GZ_SIM_SYSTEM_PLUGIN_PATH` must contain `~/ardupilot_gazebo/build`, and `libArduPilotPlugin.so` must exist there (repeat [section 2.3](#23-ardupilot_gazebo-plugin)). |
| The parts are plain grey or white, no livery | `kizilelma_atlas.png` is missing from `meshes/visual/`. Copy the whole `kizilelma` folder again. |
| SITL keeps printing `No JSON sensor message received, resending servos` | Gazebo is not running, is paused (start it with `-r` or press ▶), or the ArduPilot plugin did not load. |
| `ArduPilot controller has reset` warning in the Gazebo terminal | Normal – printed when SITL connects or restarts. |
| Behaviour changed after experimenting, or edits in `kizilelma.parm` have no effect | Saved parameters in `eeprom.bin` override the defaults. Add `-w` once to the `sim_vehicle.py` command to wipe them, and always start it from `~/gz_models/kizilelma/ardupilot`. |
| `arm throttle` is refused | Wait for `EKF3 IMU0 is using GPS`, read the `PreArm:` message, wait a few seconds and try again. |
| The landing gear ignores `rc 7` | ArduPilot reacts to a switch change: send `rc 7 1900` first, then `rc 7 1100`. |
| The Gazebo window is slow or black (virtual machine, WSL) | Run only the server: `gz sim -s -v4 -r ~/gz_models/kizilelma/worlds/kizilelma_runway.sdf` and follow the flight on the MAVProxy map. |
| Blender 5.x cannot open the `.dae` files | Blender 5.0 removed Collada support. Use Blender 4.2 LTS or 4.5 LTS: *File › Import › Collada (.dae)*, then switch the viewport to *Material Preview* to see the colours. |

## 11. Verified configurations

| Platform | Gazebo | ArduPilot | What was tested | Result |
|---|---|---|---|---|
| Ubuntu 22.04.5 LTS (native) | Harmonic, gz-sim 8.15.0 | ArduPlane 4.7.0-dev (master `9269cce2f8`), ardupilot_gazebo `986e216` | Tests 1–5 of this guide with the headless Gazebo server (`gz sim -s`, so the Gazebo window itself was not opened); the MAVProxy commands were sent as the equivalent MAVLink messages by a script | ✅ Pass |
| Ubuntu 22.04 on WSL2 (Windows) | Harmonic, gz-sim 8.10 | ArduPlane 4.7.0-dev | Author's original flight tests (below) | ✅ Pass |

Results on Ubuntu 22.04.5 (native):

| Check | Result |
|---|---|
| `gz sdf -k` on model and world | `Valid.` for both |
| Standing on the runway | no movement at all over 6 s (0.0 mm drift) |
| 9 control joints (canards, flaps, ailerons, rudders, nose steering) | each reached the commanded angle within 0.005 rad and returned to neutral |
| Landing gear struts | retracted to 1.763 / 1.746 / 1.746 rad and extended back to 0 |
| Engine | 30 N of thrust rolled the aircraft forward along +X |
| Autonomous circuit | lift-off after 80 m at 22.8 m/s · gear up at 32 m · circuit at 25.3 m/s average, 55–67 m · gear down at approach start · touchdown 0.5 m from the centreline · stopped on the runway after a 148 m rollout · auto-disarmed · 178 s flight |
| Manual flight (FBWA) | TAKEOFF mode climbed to 60 m, gear up at 30.5 m · `rc 1 1700` → 21.8° right bank, `rc 1 1300` → 21.8° left bank · `rc 2 1700` → +7.7° pitch, `rc 2 1300` → −7.7° pitch · RC7 switch extended and retracted the gear |

The author's original tests (WSL2):

| Check | Result |
|---|---|
| Import into Blender one by one | all 16 parts landed in place with rotation 0 and scale 1 |
| Standing on the ground | placed at `0 0 0`, did not move for 6 s |
| Joint directions | all 12 moving joints turned in the correct direction to the commanded angle |
| Hard landing | dropped onto the ground at 3.4 m/s, the struts did not flex |
| Ready-made circuit | lift-off after 85 m, flew at 25 m/s, landed on the runway, stopped after 130 m, shut the engine down |
| FBWA | reached 33° of bank in about 1 s with almost no overshoot |
| Hard manoeuvres | 55° bank, full pull-up, full rudder, throttle closed down to 14 m/s – recovered every time |
| Speed | about 1.15 × real time without the Gazebo window |

Not tested yet: wind, and Ubuntu 24.04.
