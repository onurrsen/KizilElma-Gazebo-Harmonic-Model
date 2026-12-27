# KIZILELMA 1:5 – Technical Specifications

Dimensions, geometric centres, mass, inertia, joints, aerodynamics and the ArduPilot channel mapping of the
model. Every value below is the one used in [`kizilelma/model.sdf`](../kizilelma/model.sdf).

**Contents**

1. [Axes and origin](#1-axes-and-origin)
2. [Overall dimensions](#2-overall-dimensions)
3. [Parts: size and geometric centre](#3-parts-size-and-geometric-centre)
4. [Control surfaces](#4-control-surfaces-one-side)
5. [Hinges and rotation axes](#5-hinges-and-rotation-axes)
6. [Mass, centre of mass and inertia](#6-mass-centre-of-mass-and-inertia)
7. [Aerodynamic forces (LiftDrag)](#7-aerodynamic-forces-liftdrag)
8. [ArduPilot channels and Gazebo topics](#8-ardupilot-channels-and-gazebo-topics)
9. [ArduPilot parameters at a glance](#9-ardupilot-parameters-at-a-glance)
10. [Known limitations](#10-known-limitations)

---

## 1. Axes and origin

| | |
|---|---|
| Axes | **X = forward** (nose direction), **Y = left**, **Z = up** |
| Units | metres, kilograms, radians |
| Origin (0 0 0) | directly below the centre of gravity, on the plane where the wheels touch the ground |

- **Why Y points left:** with X forward and Z up, the right-hand rule puts Y on the left. Gazebo and ROS
  use this convention; flipping Y to the right would turn the model into its mirror image.
- Placed at `0 0 0`, the aircraft stands exactly at the origin with its wheels on the ground.
- All DAE files are stored in this one common frame (position inside the part, rotation 0, scale 1).
  That is why each part drops into its correct place when imported into Blender on its own, and why
  every link, visual and collision pose in the SDF can be `0`.
- Each part's own origin (the orange dot in Blender) sits at its geometric centre.

## 2. Overall dimensions

| Property | Value |
|---|---|
| Scale | 1:5 (real aircraft ≈ 14.5 m → model 2.90 m) |
| Length (X) | 2.896 m (X = −1.326 … 1.570) |
| Wingspan (Y) | 2.000 m (Y = −1.000 … 1.000) |
| Height (Z) | 0.705 m (Z = 0 … 0.705, wheels on the ground) |
| Wing area | 1.548 m² (including the part that passes through the fuselage) |
| Mean aerodynamic chord (MAC) | 0.951 m |
| Aspect ratio | 2.58 |
| Leading-edge sweep | 46.7° |
| Wheelbase / main gear track | 1.030 m / 0.588 m |
| Wheel radius / width | nose 0.042 / 0.027 m, main 0.056 / 0.035 m |
| Triangle count | visual 49,104 · collision 1,146 |
| Total mass | 15.00 kg |

## 3. Parts: size and geometric centre

- Visual mesh: `kizilelma/meshes/visual/<name>.dae`
- Collision mesh: `kizilelma/meshes/collision/<name>_col.dae`
- Geometric centre = centre of the closed volume (uniform density assumed), in the model frame, metres.

| Part | Length X | Width Y | Height Z | Centre X | Centre Y | Centre Z | Volume (m³) | Triangles | Collision triangles |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| fuselage | 2.896 | 2.000 | 0.473 | −0.0167 | 0.0000 | 0.3640 | 0.229822 | 35,924 | 342 |
| canard_left | 0.262 | 0.247 | 0.046 | 0.5774 | 0.3697 | 0.4022 | 0.000217 | 642 | 16 |
| canard_right | 0.262 | 0.247 | 0.046 | 0.5774 | −0.3697 | 0.4022 | 0.000217 | 642 | 16 |
| flap_left | 0.190 | 0.284 | 0.039 | −0.7550 | 0.4642 | 0.3915 | 0.000407 | 472 | 16 |
| flap_right | 0.190 | 0.284 | 0.039 | −0.7550 | −0.4642 | 0.3915 | 0.000407 | 472 | 16 |
| aileron_left | 0.151 | 0.336 | 0.032 | −0.7168 | 0.7666 | 0.3915 | 0.000253 | 354 | 16 |
| aileron_right | 0.151 | 0.336 | 0.032 | −0.7168 | −0.7666 | 0.3915 | 0.000253 | 354 | 16 |
| rudder_left | 0.111 | 0.174 | 0.291 | −1.1708 | 0.3200 | 0.5548 | 0.000236 | 206 | 16 |
| rudder_right | 0.111 | 0.174 | 0.291 | −1.1708 | −0.3200 | 0.5548 | 0.000236 | 206 | 16 |
| nose_gear_strut | 0.104 | 0.054 | 0.177 | 0.9146 | 0.0000 | 0.2328 | 0.000116 | 732 | 20 |
| nose_gear_fork | 0.044 | 0.053 | 0.108 | 0.9098 | 0.0000 | 0.0910 | 0.000033 | 828 | 52 |
| nose_wheel | 0.084 | 0.027 | 0.084 | 0.9080 | 0.0000 | 0.0420 | 0.000109 | 2,000 | 188 |
| main_gear_left | 0.158 | 0.156 | 0.287 | −0.1047 | 0.2093 | 0.2007 | 0.000219 | 736 | 20 |
| main_gear_right | 0.158 | 0.156 | 0.287 | −0.1047 | −0.2093 | 0.2007 | 0.000219 | 736 | 20 |
| main_wheel_left | 0.112 | 0.035 | 0.112 | −0.1220 | 0.2940 | 0.0560 | 0.000251 | 2,400 | 188 |
| main_wheel_right | 0.112 | 0.035 | 0.112 | −0.1220 | −0.2940 | 0.0560 | 0.000251 | 2,400 | 188 |

### What each part is

| Part | Description |
|---|---|
| `fuselage` | Fuselage, including the wings and the fixed part of both vertical tails |
| `canard_left` / `canard_right` | Left / right canard (the small all-moving foreplane) |
| `flap_left` / `flap_right` | Left / right flap (inboard trailing-edge surface) |
| `aileron_left` / `aileron_right` | Left / right aileron (outboard trailing-edge surface) |
| `rudder_left` / `rudder_right` | Left / right rudder (on the vertical tail) |
| `nose_gear_strut` | Nose gear strut (retractable) |
| `nose_gear_fork` | Nose wheel fork (steerable) |
| `nose_wheel` | Nose wheel |
| `main_gear_left` / `main_gear_right` | Left / right main gear strut (retractable) |
| `main_wheel_left` / `main_wheel_right` | Left / right main wheel |

![The 16 parts](images/03_parts.png)

### Bounding boxes (min / max X Y Z)

| Part | min X | min Y | min Z | max X | max Y | max Z |
|---|---:|---:|---:|---:|---:|---:|
| fuselage | −1.326 | −1.000 | 0.232 | 1.570 | 1.000 | 0.705 |
| canard_left | 0.454 | 0.270 | 0.381 | 0.716 | 0.517 | 0.428 |
| canard_right | 0.454 | −0.517 | 0.381 | 0.716 | −0.270 | 0.428 |
| flap_left | −0.876 | 0.334 | 0.362 | −0.687 | 0.618 | 0.401 |
| flap_right | −0.876 | −0.618 | 0.362 | −0.687 | −0.334 | 0.401 |
| aileron_left | −0.812 | 0.622 | 0.367 | −0.661 | 0.958 | 0.399 |
| aileron_right | −0.812 | −0.958 | 0.367 | −0.661 | −0.622 | 0.399 |
| rudder_left | −1.236 | 0.235 | 0.413 | −1.125 | 0.409 | 0.704 |
| rudder_right | −1.236 | −0.409 | 0.413 | −1.125 | −0.235 | 0.704 |
| nose_gear_strut | 0.833 | −0.027 | 0.144 | 0.937 | 0.027 | 0.321 |
| nose_gear_fork | 0.880 | −0.026 | 0.036 | 0.925 | 0.026 | 0.143 |
| nose_wheel | 0.866 | −0.014 | 0.000 | 0.950 | 0.014 | 0.084 |
| main_gear_left | −0.155 | 0.142 | 0.041 | 0.003 | 0.298 | 0.328 |
| main_gear_right | −0.155 | −0.298 | 0.041 | 0.003 | −0.142 | 0.328 |
| main_wheel_left | −0.178 | 0.277 | 0.000 | −0.066 | 0.312 | 0.112 |
| main_wheel_right | −0.178 | −0.312 | 0.000 | −0.066 | −0.277 | 0.112 |

## 4. Control surfaces (one side)

Span is measured along the surface itself. The vertical tails are canted 30° outward and the canards have
9° of dihedral.

| Surface | Span (m) | Root chord (m) | Tip chord (m) | Area (m²) |
|---|---:|---:|---:|---:|
| flap_left / flap_right | 0.288 | 0.160 | 0.120 | 0.0403 |
| aileron_left / aileron_right | 0.340 | 0.120 | 0.072 | 0.0326 |
| canard_left / canard_right | 0.229 | 0.210 | 0.068 | 0.0318 |
| rudder_left / rudder_right | 0.332 | 0.096 | 0.096 | 0.0319 |
| vertical tail (fixed part + rudder) | 0.358 | 0.486 | 0.220 | 0.1264 |

![Control surfaces](images/04_control_surfaces.png)

## 5. Hinges and rotation axes

Point and axis are given in the model frame. Angles are in radians; the limit is the SDF joint limit.

| Joint | Parent | Point (X Y Z) | Axis (X Y Z) | Limit (rad) | Positive direction | Servo |
|---|---|---|---|---|---|---|
| flap_left_joint | fuselage | −0.7049 0.4760 0.3920 | −0.0816 −0.9967 0.0000 | −0.52 … 0.70 | trailing edge down (more lift) | P 60, damping 1.2, torque 9 |
| flap_right_joint | fuselage | −0.7049 −0.4760 0.3920 | 0.0816 −0.9967 0.0000 | −0.52 … 0.70 | trailing edge down (more lift) | P 60, damping 1.2, torque 9 |
| aileron_left_joint | fuselage | −0.6792 0.7900 0.3920 | −0.0816 −0.9967 0.0000 | −0.52 … 0.52 | trailing edge down (more lift) | P 60, damping 1.2, torque 9 |
| aileron_right_joint | fuselage | −0.6792 −0.7900 0.3920 | 0.0816 −0.9967 0.0000 | −0.52 … 0.52 | trailing edge down (more lift) | P 60, damping 1.2, torque 9 |
| canard_left_joint | fuselage | 0.5940 0.2904 0.3896 | 0.0000 −0.9877 −0.1564 | −0.52 … 0.52 | leading edge up (nose up) | P 60, damping 1.2, torque 9 |
| canard_right_joint | fuselage | 0.5940 −0.2904 0.3896 | 0.0000 −0.9877 0.1564 | −0.52 … 0.52 | leading edge up (nose up) | P 60, damping 1.2, torque 9 |
| rudder_left_joint | fuselage | −1.1307 0.2390 0.4145 | −0.0279 0.4998 0.8657 | −0.52 … 0.52 | trailing edge right (nose right) | P 60, damping 1.2, torque 9 |
| rudder_right_joint | fuselage | −1.1307 −0.2390 0.4145 | −0.0279 −0.4998 0.8657 | −0.52 … 0.52 | trailing edge right (nose right) | P 60, damping 1.2, torque 9 |
| nose_gear_strut_joint | fuselage | 0.9220 0.0000 0.3000 | 0.0000 −1.0000 0.0000 | −0.03 … 1.79 | 0 extended, 1.763 retracted (folds forward) | lock, 0.7 rad/s |
| nose_gear_fork_joint | nose_gear_strut | 0.9136 0.0000 0.1452 | −0.0542 0.0000 −0.9985 | −0.70 … 0.70 | steers right | P 60, damping 1.2, torque 6 |
| nose_wheel_joint | nose_gear_fork | 0.9080 0.0000 0.0420 | 0.0000 1.0000 0.0000 | unlimited | rolls forward | free |
| main_gear_left_joint | fuselage | −0.1020 0.1720 0.3000 | −0.2511 −0.9381 −0.2385 | −0.03 … 1.78 | 0 extended, 1.746 retracted (forward + inward) | lock, 0.7 rad/s |
| main_wheel_left_joint | main_gear_left | −0.1220 0.2940 0.0560 | 0.0000 1.0000 0.0000 | unlimited | rolls forward | free |
| main_gear_right_joint | fuselage | −0.1020 −0.1720 0.3000 | 0.2511 −0.9381 0.2385 | −0.03 … 1.78 | 0 extended, 1.746 retracted (forward + inward) | lock, 0.7 rad/s |
| main_wheel_right_joint | main_gear_right | −0.1220 −0.2940 0.0560 | 0.0000 1.0000 0.0000 | unlimited | rolls forward | free |

- Control surfaces are commanded to at most ±0.436 rad (25°) and the nose wheel to ±0.524 rad (30°).
  The joint limits are slightly wider so that no part ever rests against its stop.
- The servos are Gazebo `JointPositionController` systems of two kinds. If you change them, keep this in mind:
  - **Control surfaces** are driven by force (torque = P × angle error). Do **not** enable
    `use_velocity_commands` on them: above about 15 m/s the surface can overshoot its target and get stuck
    at the angle limit – in one test the aircraft crashed because of this.
  - **Landing gear struts**, on the contrary, are held by a velocity servo (`use_velocity_commands`) that
    acts like a mechanical lock. With a soft position servo the struts flexed and the aircraft crept
    backwards by itself after stopping.

## 6. Mass, centre of mass and inertia

The masses are the author's own proposal (15.0 kg in total); they are **not** data of the real aircraft.
Inertia is about each part's own centre of mass, with axes parallel to the model axes (kg·m²). If you change
a mass, scale its inertia by the same factor.

The centre of mass of each part is its geometric centre, with one exception: the fuselage centre of mass was
moved 4.7 cm forward of its geometric centre so that the total centre of gravity lands at X = 0 (real
aircraft carry nose ballast for the same reason).

| Link | Mass (kg) | COM X | COM Y | COM Z | ixx | iyy | izz | ixy | ixz | iyz |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| fuselage | 11.55 | 0.0304 | 0.0000 | 0.3640 | 4.641e-01 | 4.508e+00 | 4.868e+00 | 0 | −4.315e-02 | 0 |
| canard_left | 0.15 | 0.5774 | 0.3697 | 0.4022 | 5.295e-04 | 4.278e-04 | 9.297e-04 | 3.020e-04 | 4.784e-05 | −8.154e-05 |
| canard_right | 0.15 | 0.5774 | −0.3697 | 0.4022 | 5.295e-04 | 4.278e-04 | 9.297e-04 | −3.020e-04 | 4.784e-05 | 8.154e-05 |
| flap_left | 0.18 | −0.7550 | 0.4642 | 0.3915 | 1.190e-03 | 2.855e-04 | 1.469e-03 | −1.492e-04 | 2.421e-06 | −4.983e-07 |
| flap_right | 0.18 | −0.7550 | −0.4642 | 0.3915 | 1.190e-03 | 2.855e-04 | 1.469e-03 | 1.492e-04 | 2.421e-06 | 4.983e-07 |
| aileron_left | 0.14 | −0.7168 | 0.7666 | 0.3915 | 1.260e-03 | 1.266e-04 | 1.383e-03 | −1.582e-04 | 1.073e-06 | −1.601e-07 |
| aileron_right | 0.14 | −0.7168 | −0.7666 | 0.3915 | 1.260e-03 | 1.266e-04 | 1.383e-03 | 1.582e-04 | 1.073e-06 | 1.601e-07 |
| rudder_left | 0.12 | −1.1708 | 0.3200 | 0.5548 | 1.079e-03 | 8.960e-04 | 3.572e-04 | 1.838e-05 | 3.183e-05 | −4.666e-04 |
| rudder_right | 0.12 | −1.1708 | −0.3200 | 0.5548 | 1.079e-03 | 8.960e-04 | 3.572e-04 | −1.838e-05 | 3.183e-05 | 4.666e-04 |
| nose_gear_strut | 0.30 | 0.9146 | 0.0000 | 0.2328 | 8.008e-04 | 8.646e-04 | 1.075e-04 | 0 | 2.345e-05 | 0 |
| nose_gear_fork | 0.15 | 0.9098 | 0.0000 | 0.0910 | 1.570e-04 | 1.353e-04 | 3.221e-05 | 0 | −4.045e-06 | 0 |
| nose_wheel | 0.15 | 0.9080 | 0.0000 | 0.0420 | 8.049e-05 | 1.481e-04 | 8.049e-05 | 0 | 0 | 0 |
| main_gear_left | 0.45 | −0.1047 | 0.2093 | 0.2007 | 3.246e-03 | 3.053e-03 | 6.633e-04 | 1.388e-04 | −4.022e-04 | 1.048e-03 |
| main_gear_right | 0.45 | −0.1047 | −0.2093 | 0.2007 | 3.246e-03 | 3.053e-03 | 6.633e-04 | −1.388e-04 | −4.022e-04 | −1.048e-03 |
| main_wheel_left | 0.30 | −0.1220 | 0.2940 | 0.0560 | 2.853e-04 | 5.271e-04 | 2.853e-04 | 0 | 0 | 0 |
| main_wheel_right | 0.30 | −0.1220 | −0.2940 | 0.0560 | 2.853e-04 | 5.271e-04 | 2.853e-04 | 0 | 0 | 0 |
| engine | 0.12 | −1.2500 | 0.0000 | 0.3550 | 1.500e-04 | 1.200e-04 | 1.200e-04 | 0 | 0 | 0 |
| imu_link | 0.05 | 0.0000 | 0.0000 | 0.3380 | 2.000e-05 | 2.000e-05 | 2.000e-05 | 0 | 0 | 0 |

**Total:** 15.00 kg, centre of gravity at (0.000, 0.000, 0.338) m;
Ixx 0.992, Iyy 6.126, Izz 6.771, Ixz 0.094 kg·m².

These values apply with the landing gear extended. When the gear retracts, the centre of gravity moves
2.5 cm forward and 2.3 cm up; the aircraft is stable in both states.

## 7. Aerodynamic forces (LiftDrag)

The model uses 16 `gz::sim::systems::LiftDrag` blocks. `cp` is the point where the force is applied.
The coefficients are estimates computed from the planform. On the control surfaces `cla = 0`: they only add
the extra force caused by their deflection (`control_joint_rad_to_cl`).

| Block | Link | Area (m²) | cp X | cp Y | cp Z | cla | cda | a0 | alpha_stall | rad_to_cl |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| wing_inner_left | fuselage | 0.6309 | −0.040 | 0.321 | 0.392 | 3 | 0.2 | 0.03 | 0.36 | – |
| wing_inner_right | fuselage | 0.6309 | −0.040 | −0.321 | 0.392 | 3 | 0.2 | 0.03 | 0.36 | – |
| wing_outer_left | fuselage | 0.1429 | −0.458 | 0.775 | 0.392 | 3 | 0.2 | 0.03 | 0.36 | – |
| wing_outer_right | fuselage | 0.1429 | −0.458 | −0.775 | 0.392 | 3 | 0.2 | 0.03 | 0.36 | – |
| canard_left | canard_left | 0.0334 | 0.594 | 0.385 | 0.405 | 3.2 | 0.2 | 0 | 0.45 | – |
| canard_right | canard_right | 0.0334 | 0.594 | −0.385 | 0.405 | 3.2 | 0.2 | 0 | 0.45 | – |
| flap_left | flap_left | 0.0440 | −0.705 | 0.476 | 0.392 | 0 | 0.35 | 0 | 1.2 | 4.1 |
| flap_right | flap_right | 0.0440 | −0.705 | −0.476 | 0.392 | 0 | 0.35 | 0 | 1.2 | 4.1 |
| aileron_left | aileron_left | 0.0326 | −0.679 | 0.790 | 0.392 | 0 | 0.35 | 0 | 1.2 | 6.2 |
| aileron_right | aileron_right | 0.0326 | −0.679 | −0.790 | 0.392 | 0 | 0.35 | 0 | 1.2 | 6.2 |
| fin_left | fuselage | 0.1264 | −0.953 | 0.304 | 0.528 | 2.1 | 0.15 | 0 | 0.4 | – |
| rudder_left | rudder_left | 0.0332 | −1.135 | 0.322 | 0.558 | 0 | 0.35 | 0 | 1.2 | 3.4 |
| fin_right | fuselage | 0.1264 | −0.953 | −0.304 | 0.528 | 2.1 | 0.15 | 0 | 0.4 | – |
| rudder_right | rudder_right | 0.0332 | −1.135 | −0.322 | 0.558 | 0 | 0.35 | 0 | 1.2 | 3.4 |
| nose | fuselage | 0.2500 | 0.850 | 0.000 | 0.370 | 0.9 | 0 | 0 | 0.5 | – |
| drag | fuselage | 1.5500 | 0.000 | 0.000 | 0.360 | 0 | 0.03 | 1 | 2 | – |

- `wing_*`: wing strips (inner = fuselage centreline to flap tip, outer = flap tip to wing tip), cp at
  about a quarter of the mean chord.
- `canard_*`: cp on the hinge axis, so the servo load stays small.
- `fin_*`: the vertical tails, canted 30°.
- `nose`: the (destabilising) lift of the forward fuselage.
- `drag`: parasitic drag; since `a0 = 1`, cd ≈ cda and no lift is produced.

## 8. ArduPilot channels and Gazebo topics

The ArduPilot plugin converts PWM to joint angles with
`angle = multiplier × ((PWM − 1100) / 800 + offset)`.

| Channel | SERVOx_FUNCTION | Part | PWM 1100 | PWM 1900 | Gazebo topic |
|---|---|---|---|---|---|
| SERVO1 | 4 (aileron) | aileron_left | −0.436 rad | +0.436 rad | `/kizilelma/aileron_left` |
| SERVO1 | 4 (aileron) | aileron_right | +0.436 rad | −0.436 rad | `/kizilelma/aileron_right` |
| SERVO2 | 19 (elevator) | canard_left | −0.436 rad | +0.436 rad | `/kizilelma/canard_left` |
| SERVO2 | 19 (elevator) | canard_right | −0.436 rad | +0.436 rad | `/kizilelma/canard_right` |
| SERVO3 | 70 (throttle) | engine | 0 N | 90 N | `/model/kizilelma/joint/engine_joint/cmd_thrust` |
| SERVO4 | 21 (rudder) | rudder_left | −0.436 rad | +0.436 rad | `/kizilelma/rudder_left` |
| SERVO4 | 21 (rudder) | rudder_right | −0.436 rad | +0.436 rad | `/kizilelma/rudder_right` |
| SERVO5 | 77 (elevon left) | flap_left | +0.436 rad | −0.436 rad | `/kizilelma/flap_left` |
| SERVO6 | 78 (elevon right) | flap_right | +0.436 rad | −0.436 rad | `/kizilelma/flap_right` |
| SERVO7 | 26 (ground steering) | nose_gear_fork | −0.524 rad | +0.524 rad | `/kizilelma/nose_gear_fork` |
| SERVO8 | 29 (landing gear) | nose_gear_strut | +1.763 rad (retracted) | 0 rad (extended) | `/kizilelma/nose_gear_strut` |
| SERVO8 | 29 (landing gear) | main_gear_left | +1.746 rad (retracted) | 0 rad (extended) | `/kizilelma/main_gear_left` |
| SERVO8 | 29 (landing gear) | main_gear_right | +1.746 rad (retracted) | 0 rad (extended) | `/kizilelma/main_gear_right` |

The flaps behind the wing also work as **elevons**: together with the canards they control pitch, and
together with the ailerons they control roll (`MIXING_GAIN 1.0`).

Every topic above takes a `gz.msgs.Double` (radians for joints, newtons for thrust), so you can also drive
the model without ArduPilot – see [Test 3 in the installation guide](../INSTALLATION.md#6-test-3--move-the-joints-by-hand-no-ardupilot).

## 9. ArduPilot parameters at a glance

The full list is in [`kizilelma/ardupilot/kizilelma.parm`](../kizilelma/ardupilot/kizilelma.parm).

| Group | Values |
|---|---|
| Airspeed | min 18, cruise 25, max 42, stall 15 m/s (`AIRSPEED_*`); synthetic airspeed sensor (`ARSPD_TYPE 2`) |
| Attitude limits | roll ±55°, pitch +20° / −20° |
| Takeoff | wheeled takeoff to 60 m at full throttle, rotate at 17 m/s, wings held level with 12° pitch below 10 m |
| Landing | approach airspeed 20 m/s, flare at 3 m (or 1.8 s before touchdown) with 5° pitch and 0.4 m/s sink, disarm 15 s after landing |
| Landing gear | retracts climbing past 30 m, deploys descending below 15 m (`LGR_OPTIONS 3`); RC7 switch: high = retract, low = deploy |
| Navigation | `NAVL1_PERIOD 16`, waypoint radius 70 m, loiter radius 130 m, RTL altitude 80 m |
| Ground steering | below 3 m, 60 °/s, `STEER2SRV_P 3.6` |

## 10. Known limitations

- The shape was derived from published overall dimensions and photographs; it is **not** an official drawing.
- Mass, inertia, thrust and LiftDrag coefficients are estimates. The flight behaviour does **not** represent
  the real aircraft.
- On the real aircraft the middle and outer trailing-edge surfaces are separate; a single aileron per side
  was modelled to keep the part count low.
- There are no landing gear doors; the retracted gear folds into its well in the fuselage, which stays open.
- The wheels have no brakes. Joint damping takes their place – change it to adjust the stopping distance.
- The lowest safe airspeed is about 18 m/s. LiftDrag models the post-stall region only roughly.
- Wind has not been tested.
- Blender 5.0 and newer no longer support DAE (Collada). Use Blender 4.2 LTS or 4.5 LTS to open the meshes.
