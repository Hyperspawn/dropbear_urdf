# Dropbear URDF Repo

[Dropbear](https://github.com/Hyperspawn/Dropbear) › [Simulation](https://github.com/Hyperspawn/dropbear_sim) › **dropbear_urdf**

[![code: PolyForm Noncommercial](https://img.shields.io/badge/code-PolyForm%20Noncommercial%201.0-1f6feb)](LICENSE) [![assets: CC BY-NC-SA 4.0](https://img.shields.io/badge/assets-CC%20BY--NC--SA%204.0-8250df)](LICENSE-ASSETS)

## Dropbear by version (serial models)

```bash
# ROS 2: point robot_state_publisher at serial/dropbear_v2.urdf (meshes are relative: serial/meshes/)
python -c "import mujoco; m = mujoco.MjModel.from_xml_path('serial/dropbear_v2.urdf'); print(m.njnt, 'joints')"   # any URDF loader works
```

| File | Version | Motors (legs · arms) | Use |
|---|---|---|---|
| `dropbear_v2.urdf` | **v2** (Nov 2026) | X8-120 hips, X10-200 knees, X6-60 ankles · X10-200 / X8-120 shoulders, X8-120 elbows | the robot being built next |
| `dropbear_v1_1.urdf` | v1.1 | CEM-60 hip roll, hip pitch, knee (Build A) · X10 1:7 / X8 Pro | the robot today |
| `dropbear_v1.urdf` | v1 | X10-S2 1:35 (the 2025 CAD) · X10 1:7 / X8 Pro | the original design |

These are **serial** models: the robot's 27 closed loops (knee and elbow four-bars, the parallel ankle, the head's
Stewart platform) are collapsed into 22 actuated joints, so any simulator that takes a tree can load them. Each version
sets the joint armature, effort limits and position servos from its motors' datasheets; kinematics are the CAD's in all
three. Masses are the CAD's (56.2 kg) with each version's motor swap on the stator bodies: v2 59.5 kg, v1.1 51.6 kg,
v1 56.2 kg. The full closed-loop plant, with the motor-twin dynamics the policies are trained on,
is the USD in [dropbear-wbc](https://github.com/Hyperspawn/dropbear-wbc). These files are generated there
(`tools/export_serial_hw.py`) and copied here; `dropbear_<version>.json` lists each joint's surrogate parameters.

The rest of this page describes the 2025 URDF packages (`dropbear_granular_urdf`, `dropbear_modular_urdf`).

#### This repos contains 2 URDFs of Dropbear humanoid robot - high-fidelity and modular.

---

## Repository Structure

```
dropbear_urdf/
├── dropbear_modular_urdf/
│   ├── meshes/
│   ├── urdf/
│   ├── launch/
│   └── rviz/
├── dropbear_granular_urdf/
│   ├── meshes/
│   ├── urdf/
│   ├── launch/
│   ├── config/
│   └── rviz/
└── README.md
```

---

## Package Descriptions

### `dropbear_modular_urdf`
A clean, organized representation of Dropbear using a modular approach.
- ✅ Easier to edit or replace limbs or sections.
- ✅ Suitable for structured control and component testing.
- Includes:
  - `urdf/` with modular `.xacro` files for arms, legs, torso, etc.
  - `meshes/` with STL files
  - `launch/` for basic visualization using RViz or integration into larger systems

### `dropbear_granular_urdf`
A more granular and realistic URDF of the robot:
- ✅ Includes additional parts like internal mechanical structure and adapters
- ✅ Closer to the actual CAD model structure
- ✅ Useful for high-fidelity simulation, sim2real workflows
- Includes:
  - Fine-tuned joint definitions and inertias
  - Detailed naming convention matching internal components
  - Realistic joint placements and motor constraints

---

## 🚀 Usage

### Clone:
```bash
git clone https://github.com/Hyperspawn/dropbear_urdf
cd dropbear_urdf
```

### Build:
```bash
colcon build
source install/setup.sh
```

### Visualization in RViz:
```bash
ros2 launch dropbear_modular_urdf display.launch.py
# or
ros2 launch dropbear_granular_urdf display.launch.py
```

---

## 🧠 Applications

These URDFs for Dropbear are pretty important to get into development on the Dropbear platfrom. You can use them for:

- ✅ Reinforcement learning (Isaac Gym, Mujoco via MJCF conversion)
- ✅ Sim-to-real calibration with actual hardware
- ✅ ROS 2 controller interfacing and testing
- ✅ Motion planning (MoveIt 2 integration)
- ✅ Integration with Isaac Sim (Omniverse)
- ✅ Unity or Unreal Engine import via conversion pipelines
- ✅ Mesh editing, collision checking, kinematic tuning
  (Let me know what else you use it for)

---

## 🧰 Notes

- Both packages use consistent link naming, allowing drop-in replacement depending on use-case.
- STL meshes are scaled to meters and aligned to robot link frames.
- Inertial parameters in some links of the granular URDF may not be realistic.
- Modular version is ideal for beginner setups and fast iterations.

---

## How it fits

Part of **Simulation** (Robot models for Isaac Lab, MuJoCo, Gazebo, RViz and ROS 2). Hub: [dropbear_sim](https://github.com/Hyperspawn/dropbear_sim). Neighbours: [dropbear_sim](https://github.com/Hyperspawn/dropbear_sim), [dropbear_mjcf](https://github.com/Hyperspawn/dropbear_mjcf), [dropbear_rviz](https://github.com/Hyperspawn/dropbear_rviz), [dropbear_gazebo](https://github.com/Hyperspawn/dropbear_gazebo), [dropbear_ros](https://github.com/Hyperspawn/dropbear_ros), [hyperspawn_isaacstack](https://github.com/Hyperspawn/hyperspawn_isaacstack), [dropbear_isaac](https://github.com/Hyperspawn/dropbear_isaac), [dropbear_rl](https://github.com/Hyperspawn/dropbear_rl).
The whole ecosystem: [Dropbear](https://github.com/Hyperspawn/Dropbear) (start there) · docs: [dropbear_docs](https://github.com/Hyperspawn/dropbear_docs).

## Licence

Code: [PolyForm Noncommercial 1.0.0](LICENSE). Everything else (CAD, models, docs, images, video, data, weights): [CC BY-NC-SA 4.0](LICENSE-ASSETS). Noncommercial use, sharing and remixing are welcome; commercial use needs a license from [Hyperspawn](https://hyperspawn.co) (priyanshu@hyperspawn.co). Files published here before 2026-11-30 keep the MIT licence they were published under (LICENSE-2025). "Dropbear" and "Hyperspawn" are trademarks: see [TRADEMARKS.md](TRADEMARKS.md).
