# OpenArm 2.0 inventory for the combined-model owner

> **Status:** Owner-adopted development-only fake-hardware baseline.
> This draft is not an accepted contract or production implementation.
> Recipient: openamr-upperbody-sw owner, who owns the combined base + lift column + arms model.
> This is an inventory only. It invents no transforms and makes no payload, contact or safety claims; geometry follows P-03 rev19.0.

All values below come from the pinned upstream sources. They were read from the URDF expanded with the default preset and `use_fake_hardware:=true`. They have not been validated on hardware.

## 1. Model revision

| Item | Value |
|---|---|
| Description | [enactic/openarm_description @ `14ff67b`](https://github.com/enactic/openarm_description/tree/14ff67b638ff1c738a1b9a6be8aaa5ce5ed2c831/assets/robot/openarm_v2.0) (Apache-2.0) |
| Entry xacro | [`assets/robot/openarm_v2.0/urdf/openarm_v20.urdf.xacro`](https://github.com/enactic/openarm_description/blob/14ff67b638ff1c738a1b9a6be8aaa5ce5ed2c831/assets/robot/openarm_v2.0/urdf/openarm_v20.urdf.xacro), robot name `openarm_v20` |
| xacro args | `robot_preset` (default `default_bimanual`), `collapse_internal_empty_links` (`true`), `emit_grasp_frame` (`false`), `use_fake_hardware` (`true`) |
| Presets | [`config/robot_presets/`](https://github.com/enactic/openarm_description/tree/14ff67b638ff1c738a1b9a6be8aaa5ce5ed2c831/assets/robot/openarm_v2.0/config/robot_presets): `default_bimanual`, `left_arm`, `right_arm`, `left_arm_with_pinch_gripper`, `right_arm_with_pinch_gripper` |
| End effector | `pinch_gripper` ([assets](https://github.com/enactic/openarm_description/tree/14ff67b638ff1c738a1b9a6be8aaa5ce5ed2c831/assets/end_effector/pinch_gripper)) |
| Controllers / MoveIt | [enactic/openarm_ros2 @ `f0f6b63`](https://github.com/enactic/openarm_ros2/tree/f0f6b639a65b4d05c1b3055825f4da0205e9330d): `openarm_bringup/config/controllers/*.yaml`, `openarm_bimanual_moveit_config/config/openarm_v2.0/` |

## 2. Frames and mounting (upstream default bimanual preset)

```
world
└─ openarm_body_link0                (fixed, origin 0 0 0)          ← upstream OpenArm body, not the OpenAMRobot mast
   ├─ openarm_left_base_link          (fixed, xyz 0  0.031 0.698, rpy 0 0 0)   from body left_arm_mount_point
   │  └─ link1 … link6 → openarm_left_ee_base_link → ee_link1 / ee_link2
   └─ openarm_right_base_link         (fixed, xyz 0 -0.031 0.698, rpy 0 0 0)   from body right_arm_mount_point
      └─ link1 … link6 → openarm_right_ee_base_link → ee_link1 / ee_link2
```

Mount points: [`config/body/struct/reference_points.yaml`](https://github.com/enactic/openarm_description/blob/14ff67b638ff1c738a1b9a6be8aaa5ce5ed2c831/assets/robot/openarm_v2.0/config/body/struct/reference_points.yaml). The left arm is a Y-reflected copy (`reflect.y: -1` in `default_bimanual.yaml`), which is why the left and right joint1/joint2 limits are mirrored.

## 3. Joints (unique; 18 movable, 4 fixed)

| Joint | Parent → child | Origin xyz (m) | Limits (rad) |
|---|---|---|---|
| `openarm_left_joint1` | left_base_link → left_link1 | 0 0.0625 0 | −3.4907 … 1.3963 |
| `openarm_left_joint2` | left_link1 → left_link2 | 0 0.06 0 | −3.3161 … 0.17453 |
| `openarm_left_joint3` | left_link2 → left_link3 | 0 0 −0.06625 | −1.5708 … 1.5708 |
| `openarm_left_joint4` | left_link3 → left_link4 | 0 0 −0.15375 | 0 … 2.4435 |
| `openarm_left_joint5` | left_link4 → left_link5 | 0 0 −0.0955 | −1.5708 … 1.5708 |
| `openarm_left_joint6` | left_link5 → left_link6 | 0 0 −0.1205 | −0.7854 … 0.7854 |
| `openarm_left_joint7` | left_link6 → left_ee_base_link | 0 0 0 | −1.5708 … 1.5708 |
| `openarm_left_finger_joint1` | left_ee_base_link → left_ee_link1 | −0.00143 −0.018 −0.068 | 0 … 0.7854 |
| `openarm_left_finger_joint2` | mimic of finger_joint1 (×1) | −0.00143 0.018 −0.068 | 0 … 0.7854 |
| `openarm_right_joint1` | right_base_link → right_link1 | 0 −0.0625 0 | −1.3963 … 3.4907 |
| `openarm_right_joint2` | right_link1 → right_link2 | 0 −0.06 0 | −0.17453 … 3.3161 |
| `openarm_right_joint3`–`joint7` | as left | as left | as left |
| `openarm_right_finger_joint1` | right_ee_base_link → right_ee_link1 | −0.00143 0.018 −0.068 | −0.7854 … 0 |
| `openarm_right_finger_joint2` | mimic of finger_joint1 (×1) | −0.00143 −0.018 −0.068 | −0.7854 … 0 |

Fixed joints: `openarm_body_link0_mount_joint`, `openarm_{left,right}_base_link_mount_joint` (plus `openarm_{left,right}_grasp_frame_joint` when `emit_grasp_frame:=true`). The `ros2_control` systems are `openarm_left_hardware_interface` and `openarm_right_hardware_interface`. Each exposes joint1–7 and finger_joint1 with position/velocity/effort interfaces.

## 4. TCP / end-effector frames

- The SRDF end effectors are `left_ee` and `right_ee`, with parent links `openarm_{left,right}_ee_base_link` (groups `left_gripper`, `right_gripper`).
- There is no TCP frame by default. Upstream can emit `openarm_{side}_grasp_frame` with `emit_grasp_frame:=true`: parent `openarm_{side}_ee_base_link`, xyz `-0.00143 0 -0.138`, rpy `0 1.5708 0` (from [`pinch_gripper/config/struct/reference_points.yaml`](https://github.com/enactic/openarm_description/blob/14ff67b638ff1c738a1b9a6be8aaa5ce5ed2c831/assets/end_effector/pinch_gripper/config/struct/reference_points.yaml) after upstream base-frame shift). It is not validated as an OpenAMRobot TCP.

## 5. Collision / visual / inertial assets

All 21 non-world links have a visual, a collision mesh and an upstream "nominal" inertial.

- Arm: `assets/robot/openarm_v2.0/meshes/arm/{visual/*.dae, collision/*.stl}` (base_link, link1–link6)
- Body: `assets/robot/openarm_v2.0/meshes/body/{visual/body_link0.dae, collision/body_link0_symp.stl}`
- Gripper: `assets/end_effector/pinch_gripper/meshes/{visual/*.dae, collision/*.stl}` (ee_base_link, finger_inner, finger_outer)

Upstream nominal inertials are not measured values for the OpenAMRobot build.

## 6. Lift configuration context (not a selection)

Source: P-03 Decision Addendum revision 19.0, items 15 to 19 (12 October 2026), and the hardware BOM Issue 7.7. The values below are restated from those sources, not derived here. This inventory selects no lift stop, base-plate position or camera pitch and invents no transforms. The lift is approved in principle (decisions register entry LIFT). The `openAMRobot/.github` decisions register records the same geometry under LIFT, ARM-MOUNT, CONFIG-IDS, CAMERAS and HEAD-CAMERA-IDENTITY, with the 12 October 2026 platform decision marked "P-03 rev19.0 to record".

| Item | Value (P-03 rev19.0) |
|---|---|
| Upper body | lift column with option B (P-03 rev19.0 item 18), without the OpenArm supplied body (`openarm_body_link0` removed) |
| Lift column | DOLD Hexalift V4 350 mm, order code BS-HM240G350530-MFF24; column 530 mm retracted / 880 mm extended; 11.7 kg (catalogue value) |
| Shoulder height | 1000 mm at L1000, 1350 mm at L1350, at `openarm_{side}_base_link` (J1_A); shoulder datum decided in P-03 rev19.0 item 17 |
| Lift stops | L1000 / L1175 / L1350 (calibration IDs); the lift height is joint state |
| Maximum assembled height | 1700 mm (assembled-height envelope, not a shoulder height) |
| Arm mount | `openarm_{side}_base_link` (J1_A) 0.180 m ahead of the column axis, y +/-0.031 m, rpy 0, 0.166 m above the column top plate; shoulder spacing 307 mm; one 1 mm spacer under each J1_A plate |
| Column position | column axis x +0.060 from `base_link` at bp000 and +0.110 at bp050 (330 mm behind the chassis front edge) |
| Arm profile | profile 844 to 1184 mm at L1000 |
| Head camera | Stereolabs ZED Mini, SKU ZED-121210, on the profile top pitch bracket; lens 42 mm ahead of and 223 mm above the shoulder (moved 20 mm forward on 28 Oct 2026; was 22 mm); pitch hp15 to hp35, baseline hp30, 30 degrees down (was hp25), P-03 rev20.0 items 15, 17 and 18 |
| Base camera tilt | configuration IDs bt05 / bt10 / bt15, baseline bt10 |
| Configuration IDs | `column` (`dold_v4_350`, `tl3_400`), `base_plate` (`bp000`, `bp050`), `head_pitch`, `base_tilt`; `mast_id` is gone (no longer used) |
| Base controller | STM32H723ZG on NUCLEO-H723ZG; the lift is driven on CAN3 through a CAN-to-lift interface module |
| Release gates (open, as listed in P-03 rev18.9) | DOLD holding on E-stop and power loss; supplier CAD; F2S rerun |

### Combined-model frame tree (owned by openamr-upperbody-sw)

The upstream OpenArm model in sections 2 to 5 stays separate from this combined robot model. This inventory gives no transform beyond the values above.

```
base_footprint
└─ base_link
   └─ lift column base                (z 0.304 from base_footprint)
      └─ lift_joint                   (prismatic, 0 to 0.350)
         └─ lift_carriage_link
            ├─ openarm_left_base_link
            └─ openarm_right_base_link
```

### Superseded fixed-mast values (kept as history)

| Configuration ID | Status |
|---|---|
| `mast_1350` | Installed shoulder-axis height, 1350 mm (P-03 Decision Addendum revision 18.2, 28 September 2026); superseded by P-03 rev18.8/18.9 |
| `mast_1300`, `mast_1400`, `mast_1450` | Indexed positions available for assessment; not installed without a recorded decision; superseded by P-03 rev18.8/18.9 |

Superseded by P-03 rev18.8/18.9: "The mast top is 1500 mm above the floor and the maximum assembled height is 1700 mm; positions above 1450 mm are not provided by the 2.0 mast. The fixed mast is the 2.0 configuration; the lift is deferred to OpenAMRobot 3.0."

None of these values has been checked against hardware, CAD or the combined model by this work.

## 7. Missing inputs (no values guessed)

1. **Shoulder-axis datum (decided, P-03 rev19.0 item 17):** the shoulder is the height of `openarm_{side}_base_link` (J1_A); see section 6. Earlier open question, superseded: which OpenArm frame the "shoulder-axis height" refers to (`openarm_*_base_link` origin, the joint1 axis at +0.0625 m in Y, or the joint2 axis).
2. **Base → lift column → arm-mount transforms** for each `column`, `base_plate` and lift-stop configuration, built from the values in section 6 into the combined model by openamr-upperbody-sw and checked there. The upstream value (±0.031 m, z 0.698 m on `openarm_body_link0`) describes Enactic's body, not the OpenAMRobot lift column. Superseded wording (P-03 rev18.8/18.9): "Base → mast → arm-mount transforms for each `mast_*` ID".
3. **Body usage:** the combined OpenAMRobot 2.0 model uses the lift column with option B (P-03 rev19.0 item 18) without the OpenArm supplied body (openarm_body_link0 removed). The upstream OpenArm body is retained only as upstream-model context. Superseded by P-03 rev18.8/18.9: "the custom fixed mast without the OpenArm supplier body; the OpenArm J1_A plates are attached directly to the mast".
4. **Lift column and base collision geometry**, and the allowed-collision matrix between lift column, base and arms. Superseded wording (P-03 rev18.8/18.9): "mast and base collision geometry".
5. **TCP definition** for OpenAMRobot tools, and whether the upstream grasp frame is adopted.
6. **Measured mass/inertia** of the as-built arms, grippers and any tool; payload is not claimed.
7. **Mounted-pose calibration** procedure and data.
8. **MoveIt acceleration limits:** fixed upstream in `openarm_ros2` commit [`f0f6b63`](https://github.com/enactic/openarm_ros2/commit/f0f6b639a65b4d05c1b3055825f4da0205e9330d) (PR #96); the v2.0 joint limits now declare acceleration limits for 16 joints. The configured values have not been physically qualified; see `integration/README.md` and issue [#10](https://github.com/openAMRobot/openamrobot-manipulation/issues/10), which remains open pending owner acceptance.
9. **Gripper interface choice:** the upstream MoveIt config expects `GripperCommand`, but bring-up provides `JointTrajectoryController`.

## 8. Documentation discrepancies (reported, not edited here)

- [`openamr-upperbody-sw` README @ `d090ec5`](https://github.com/openAMRobot/openamr-upperbody-sw/blob/d090ec545f4450e4c94335dded6e2f001cf494d6/README.md) describes an actuated lift ("Lift control", "base + lift + arm", "arm + lift" planning groups). With the lift column (P-03 rev19.0) this matches the 2.0 direction; its details are not checked here. Superseded by P-03 rev18.8/18.9: "This is stale for 2.0: the mast is fixed and the lift is deferred."
- This repository's `README.md` (main @ `6198d48`) still names **ReBot** as the secondary portability target. The current secondary fixture is **SO-101**.
