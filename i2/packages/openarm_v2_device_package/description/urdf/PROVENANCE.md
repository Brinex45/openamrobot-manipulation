# OpenArm v2 description provenance

- Repository: https://github.com/enactic/openarm_description
- Revision: 81fe64755f78777c9d55d7e5cc5a238a143f7950
- Source file: assets/robot/openarm_v2.0/urdf/example/v2.urdf

This URDF snapshot is included for manifest joint-name validation.
It references package://openarm_description mesh assets that are not
vendored here. Its presence does not establish that the robot
description can be launched or simulated from this package.

Combined-model integration reference:
https://github.com/enactic/openarm_ros2
Revision: 4e837e1d0dae692ff67b560b69d8d281d7a8d4ed

The integration repository does not pin the description repository
revision. The revision above records the description snapshot used here.

## Recorded exception: ARM-MOUNT (upstream body and arm mounts)

The decisions register entry ARM-MOUNT
(https://github.com/openAMRobot/.github/blob/main/decisions.yaml) says that the
upstream OpenArm body (`openarm_body_link0`, arm mounts at z 0.698 m) is not
part of OpenAMRobot and that the arm base links attach to the lift carriage.

`openarm_v2.urdf` is an unmodified upstream snapshot and keeps the upstream
body link and the two mount joints (`openarm_left_base_link_mount_joint` and
`openarm_right_base_link_mount_joint`, both with parent `openarm_body_link0`).
This is a recorded exception, not an adoption of the upstream mounting:

- The file is used only for manifest joint-name validation. It is not the
  OpenAMRobot robot description and carries no OpenAMRobot mount geometry.
- It was not edited, so that it stays identical to the upstream revision above.
- The OpenAMRobot combined model uses the lift column without the OpenArm
  body; see `integration/openarm_v2_combined_model_inventory.md` (items 2 and 3
  of the open points). Those transforms are built and checked in
  openamr-upperbody-sw, not here.
- Nothing here sets a shoulder height, arm mount position or lift stop.

Decision: owner confirmation of this exception is requested on openamrobot-manipulation PR 20.
