# unitree_go2_edu

Unitree Go2 EDU open-source code, curated by [MiRobot](https://www.mirobot.ai) for **ROKO**, MiRobot's robotics programming IDE.

This repository brings Unitree Robotics' publicly released code for the **Unitree Go2** quadruped together in one place, keeps it in sync with the original repositories, and is the base that ROKO integrates with.

> All code under `upstream/` is © Unitree Robotics (HangZhou YuShu Technology Co., Ltd) and is redistributed unmodified under its original licence. See [NOTICE.md](NOTICE.md).

## Which Go2 models this is for

Unitree only opens its SDK ("secondary development") on the **Go2 EDU** editions, so this code runs on:

- **Go2 EDU** and **Go2 EDU Plus** (all configurations)
- **Go2 ENT** builds only if they include secondary development. Some ENT builds are based on the Go2 Pro and do not allow SDK access; check with your supplier.

It does **not** run on the Go2 Air or Go2 Pro. The wheeled **Go2-W** uses the same SDK with its own examples (`go2w`).

## Getting the code

```bash
git clone --recurse-submodules https://github.com/mirobotdev/unitree_go2_edu.git
```

Already cloned without submodules?

```bash
git submodule update --init --recursive
```

`upstream/unitree_model` stores its model files in Git LFS. Install [Git LFS](https://git-lfs.com) (`git lfs install`) before cloning if you need them. `upstream/unitree_ros` is large (about 1.4 GB) because it holds descriptions for every Unitree robot; if you don't need it, clone without `--recurse-submodules` and fetch only the ones you want, e.g. `git submodule update --init upstream/unitree_mujoco upstream/unitree_model`.

## What's inside

| Folder | Original repository | What it is | Licence | How it's included |
|---|---|---|---|---|
| `upstream/unitree_sdk2` | [unitreerobotics/unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | Official C++ SDK: high-level (sport) and low-level motor control, state, video, audio | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_sdk2_python` | [unitreerobotics/unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) | Python interface for unitree_sdk2 | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_ros2` | [unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) | ROS 2 messages and examples for controlling the Go2 over DDS | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_dds_wrapper` | [unitreerobotics/unitree_dds_wrapper](https://github.com/unitreerobotics/unitree_dds_wrapper) | Simplified DDS communication helpers, with Go2 support | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_rl_lab` | [unitreerobotics/unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab) | Reinforcement learning on Isaac Lab, with Go2 training and deployment | Apache-2.0 | Copied (subtree) |
| `upstream/unitree_rl_gym` | [unitreerobotics/unitree_rl_gym](https://github.com/unitreerobotics/unitree_rl_gym) | Reinforcement learning on Isaac Gym, with Go2 tasks | BSD-3-Clause | Linked (submodule; ~145 MB) |
| `upstream/unitree_rl_mjlab` | [unitreerobotics/unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) | Reinforcement learning on MuJoCo, with Go2 tasks | Apache-2.0 | Linked (submodule; ~270 MB) |
| `upstream/unitree_mujoco` | [unitreerobotics/unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) | MuJoCo simulator that runs the same SDK code as the real robot | BSD-3-Clause | Linked (submodule; ~330 MB) |
| `upstream/unitree_model` | [unitreerobotics/unitree_model](https://github.com/unitreerobotics/unitree_model) | Unitree robot models, including Go2 | BSD-3-Clause | Linked (submodule; uses Git LFS) |
| `upstream/unitree_ros` | [unitreerobotics/unitree_ros](https://github.com/unitreerobotics/unitree_ros) | ROS 1 robot descriptions, including `robots/go2_description` (URDF, meshes) | BSD-3-Clause | Linked (submodule; ~1.4 GB) |
| `upstream/point_lio_unilidar` | [unitreerobotics/point_lio_unilidar](https://github.com/unitreerobotics/point_lio_unilidar) | Point-LIO LiDAR-inertial SLAM with configs for the Unitree L1/L2. Expects `/unilidar/cloud` and `/unilidar/imu`; remap to the Go2's `utlidar` topics | GPL-2.0 | Linked (submodule) |
| `upstream/unitree_slam` | [unitreerobotics/unitree_slam](https://github.com/unitreerobotics/unitree_slam) | Client API and examples for Unitree's on-robot SLAM and navigation service (mapping, relocalisation, navigation), incl. Mid-360 and Hesai XT16 demos for Go2 EDU Plus | Not yet declared upstream | Linked only (submodule) |
| `roko/` | — | MiRobot's ROKO integration for the Go2 EDU | Apache-2.0 | MiRobot code |

`platform.yaml` is the machine-readable version of this table that ROKO reads.

## LiDAR, SLAM and navigation

- **Built-in L1 LiDAR:** the Go2 publishes its point cloud over DDS. With `unitree_ros2`, subscribe to `utlidar/cloud` (frame `utlidar_lidar`); no separate LiDAR driver is needed. Unitree's `unilidar_sdk` drivers are only for a standalone L1/L2 plugged into a PC, so they are not included.
- **Your own SLAM:** `point_lio_unilidar` provides Point-LIO mapping; remap its input topics to the Go2's `utlidar` topics.
- **Unitree's on-robot SLAM/navigation:** `unitree_slam` controls the mapping and navigation service on EDU Plus builds with a Mid-360 or Hesai XT16 LiDAR.

## Requirements (from Unitree's documentation)

- Ubuntu 20.04 or 22.04, x86_64 or aarch64 (the Go2 EDU's onboard Jetson is aarch64)
- ROS 2 Humble (recommended) or Foxy, with Cyclone DDS
- A wired Ethernet connection to the robot for SDK and ROS 2 control

## Keeping in sync with Unitree

A GitHub Action (`.github/workflows/sync-upstream.yml`) runs weekly. It pulls Unitree's latest changes into `upstream/` and opens a pull request for review, so nothing changes on `main` without a check. You can also run it by hand from the **Actions** tab, or locally:

```bash
./scripts/sync_upstream.sh
```

Files under `upstream/` are not edited in place. MiRobot fixes to Unitree code are offered back to Unitree as pull requests, and MiRobot's own work goes in `roko/`.

## Licence

MiRobot's own code in this repository is licensed under the [Apache License 2.0](LICENSE). Code under `upstream/` keeps the licence of its original repository. See [NOTICE.md](NOTICE.md).

"MiRobot" and "ROKO" are trademarks of MiRobot Global Pty Ltd. "Unitree" and "Go2" belong to HangZhou YuShu Technology Co., Ltd. The Apache licence grants no trademark rights.
