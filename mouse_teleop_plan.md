# Mouse Teleop Plan

## Goal

A GUI script that lets you control an SO100 robot with mouse/sliders on screen, record episodes, and save them as a `LeRobotDataset` compatible with `lerobot-replay`.

## Robot Info

SO100 follower has 6 joints (defined in `src/lerobot/robots/so_follower/so_follower.py:52-59`):

| Joint | Motor ID | Model | Norm Mode | Range |
|-------|----------|-------|-----------|-------|
| shoulder_pan | 1 | sts3215 | DEGREES (-180..180) | full arm range |
| shoulder_lift | 2 | sts3215 | DEGREES (-180..180) | full arm range |
| elbow_flex | 3 | sts3215 | DEGREES (-180..180) | full arm range |
| wrist_flex | 4 | sts3215 | DEGREES (-180..180) | full arm range |
| wrist_roll | 5 | sts3215 | DEGREES (-180..180) | full arm range |
| gripper | 6 | sts3215 | RANGE_0_100 | 0..100 |

Feature keys use `{joint_name}.pos` format (e.g. `shoulder_pan.pos`).

## Key APIs

- **Robot**: `SOFollower(SOFollowerRobotConfig(port=..., type="so100_follower"))`
  - `robot.connect()` / `robot.disconnect()`
  - `robot.get_observation()` -> dict of `{joint}.pos` values
  - `robot.send_action(action)` -> send target positions
  - `robot.action_features` / `robot.observation_features` -> feature specs

- **Action processor**: `make_default_robot_action_processor()` from `lerobot.processor`
  - Called as `processor((action_dict, robot_obs))` -> processed action for `send_action`

- **Observation processor**: `make_default_robot_observation_processor()` from `lerobot.processor`
  - Called as `processor(robot_obs)` -> processed observation for dataset

- **Dataset creation** (`src/lerobot/datasets/lerobot_dataset.py:594`):
  ```python
  dataset = LeRobotDataset.create(
      repo_id="user/dataset-name",
      fps=30,
      robot_type=robot.name,
      features=dataset_features,
      use_videos=False,
  )
  ```

- **Feature building** (from `src/lerobot/scripts/lerobot_record.py:501-514`):
  ```python
  from lerobot.datasets.pipeline_features import aggregate_pipeline_dataset_features, create_initial_features
  from lerobot.datasets.utils import combine_feature_dicts

  dataset_features = combine_feature_dicts(
      aggregate_pipeline_dataset_features(
          pipeline=action_processor,
          initial_features=create_initial_features(action=robot.action_features),
          use_videos=False,
      ),
      aggregate_pipeline_dataset_features(
          pipeline=obs_processor,
          initial_features=create_initial_features(observation=robot.observation_features),
          use_videos=False,
      ),
  )
  ```

- **Frame recording** (from `src/lerobot/scripts/lerobot_record.py:462`):
  ```python
  from lerobot.scripts.lerobot_record import build_dataset_frame
  from lerobot.utils.constants import ACTION, OBSERVATION

  obs_frame = build_dataset_frame(dataset.features, processed_obs, prefix=OBSERVATION)
  action_frame = build_dataset_frame(dataset.features, action_values, prefix=ACTION)
  frame = {**obs_frame, **action_frame, "task": "my task description"}
  dataset.add_frame(frame)
  ```

- **Saving**: `dataset.save_episode()` after each episode, `dataset.finalize()` at end.

## Camera Info

The SO100 robot config accepts cameras via the `cameras` dict field on `SOFollowerRobotConfig`.
Camera config: `OpenCVCameraConfig` from `lerobot.cameras.opencv` (`src/lerobot/cameras/opencv/configuration_opencv.py`).

```python
from lerobot.cameras.opencv import OpenCVCameraConfig

config = SOFollowerRobotConfig(
    port="/dev/ttyUSB0",
    type="so100_follower",
    cameras={
        "gripper": OpenCVCameraConfig(index_or_path=0, fps=30, width=640, height=480),
    },
)
```

When cameras are configured:
- `robot.observation_features` automatically includes the camera key with shape `(height, width, 3)`
- `robot.get_observation()` returns camera frames alongside joint positions
- The dataset features pipeline handles camera data automatically
- With `use_videos=True`, camera frames are stored as MP4 video in the dataset

CLI args for camera: `--camera-index` (int, default 0), `--camera-width` (default 640), `--camera-height` (default 480).

## Mouse Control → Cartesian → IK Pipeline

The repo already has full FK/IK support for the SO100:

- **`RobotKinematics`** (`src/lerobot/model/kinematics.py`): wraps the `placo` library. Needs a URDF file.
  - `forward_kinematics(joint_pos_deg)` → 4x4 transform
  - `inverse_kinematics(current_joint_pos, desired_ee_pose)` → joint angles in degrees
  - URDF: not bundled — must be downloaded from https://github.com/TheRobotStudio/SO-ARM100 (referenced in `scripts/lerobot_find_joint_limits.py:77`)

- **Existing processor steps** (`src/lerobot/robots/so_follower/robot_kinematic_processor.py`):
  - `EEReferenceAndDelta`: takes delta commands (target_x/y/z) and applies them relative to current EE pose via FK
  - `EEBoundsAndSafety`: clips EE position to safe bounds, limits step size
  - `InverseKinematicsEEToJoints`: converts EE pose → joint angles via IK
  - `GripperVelocityToJoint`: converts gripper velocity → gripper position

**Mouse → robot mapping:**

1. Mouse move left-right → delta in EE X (camera image horizontal axis)
2. Mouse move up-down → delta in EE Y (camera image vertical axis)  
3. Mouse wheel scroll → delta in EE Z (depth, perpendicular to image plane)
4. Mouse click (left/right) → gripper open/close

The script will:
- Track mouse motion as deltas (not absolute position)
- Scale deltas by a configurable sensitivity factor
- Use `RobotKinematics.forward_kinematics()` to get current EE pose
- Apply mouse deltas to the EE pose
- Use `RobotKinematics.inverse_kinematics()` to get target joint angles
- Send joint angles to robot

**Note**: The camera-to-robot frame mapping depends on how the camera is mounted. We'll need a CLI arg or config to set the axis mapping (e.g. camera X = robot -Y). Start with an identity mapping and let the user flip axes if needed.

**Dependencies**: `placo` library (for IK solver).

**URDF auto-download**: On first run, download `so101_new_calib.urdf` from `TheRobotStudio/SO-ARM100` GitHub repo (`Simulation/SO101/so101_new_calib.urdf`) and cache it at `~/.cache/lerobot/urdf/so101_new_calib.urdf`. Skip download if already cached.

## Script Design

**File**: `examples/gui_dataset_recorder.py`

**Dependencies**: `tkinter` (stdlib), `opencv-python` (for camera preview display), lerobot

**CLI args**:
- `--port` (required): serial port
- `--repo-id` (required): dataset name e.g. `art/pick-cup-demo`
- `--robot-type`: default `so100_follower`
- `--fps`: default 30
- `--task`: task description string
- `--camera-index`: camera device index (default 0)
- `--camera-width`: default 640
- `--camera-height`: default 480
- `--sensitivity`: mouse sensitivity scaling factor (default 0.001, meters per pixel of mouse movement)

**GUI layout** (tkinter):
- **Main area**: live camera feed from gripper camera (updated each frame). Mouse events are captured here.
- **Bottom bar**: status label (ready / recording / saving), "Start Recording" / "Stop & Save" button, "Quit" button
- Crosshair or cursor overlay on camera feed to show where mouse is controlling

**Mouse controls** (captured on the camera view):
- **Mouse drag (left button held)**: mouse dx → EE delta X, mouse dy → EE delta Y (in image plane)
- **Mouse wheel scroll**: scroll up/down → EE delta Z (toward/away from camera)
- **Right click**: toggle gripper open/close
- **Middle click or key**: start/stop recording

**Behavior**:
1. On start: connect robot (incl. camera), init `RobotKinematics` with URDF, read current EE pose via FK
2. **Control loop** (background thread at target FPS):
   - Read camera frame from robot observation → display in GUI
   - Read accumulated mouse deltas since last frame
   - Compute current EE pose via FK from current joint positions
   - Apply mouse deltas to EE pose (scaled by sensitivity)
   - Run IK to get target joint angles
   - Send joint angles to robot
3. **Record mode**: same as above but also captures each frame (joints + camera) into the dataset
4. On stop: `dataset.save_episode()`
5. On quit: `dataset.finalize()`, `robot.disconnect()`, print replay command

**Dataset creation**: `use_videos=True` so camera frames are encoded as MP4 video, matching the standard lerobot dataset format.

**Threading**:
- Main thread: tkinter event loop, captures mouse events, accumulates deltas in a thread-safe way
- Background thread: control/record loop at target FPS, reads and resets mouse deltas each tick
- Camera frame display: background thread schedules tkinter image updates via `root.after_idle()`

## Replay Command (printed on exit)

```bash
lerobot-replay \
    --robot.type=so100_follower \
    --robot.port=/dev/tty.usbmodem58760431541 \
    --dataset.repo_id=art/pick-cup-demo \
    --dataset.episode=0
```

## Open Questions

- **Camera-to-robot axis mapping**: Mouse left-right and up-down map to EE deltas in the image plane, but we need to know which robot axes correspond to the camera's horizontal/vertical. This depends on camera mounting. Start with a default and add a `--flip-x` / `--flip-y` flag?
- **Orientation control**: The current plan only controls EE position (translation) via mouse, keeping orientation fixed. Should we add keyboard keys (e.g. A/D, W/S) for wrist roll/pitch, or is position-only enough for now?
- **EE safety bounds**: The existing `EEBoundsAndSafety` processor clips to a workspace box and limits step size. Should we reuse it, or is IK failure + joint limits sufficient as a safety net?
- **URDF versioning**: We auto-download from TheRobotStudio/SO-ARM100 main branch. If they change the file, cached version goes stale. Add a `--clear-urdf-cache` flag?
