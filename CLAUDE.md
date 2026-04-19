# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LeRobot is HuggingFace's open-source robotics library providing models, datasets, and tools for real-world robotics in PyTorch. It covers data collection, training, evaluation, and deployment across physical robots and simulation environments.

## Build & Install

```bash
# Install with uv (recommended)
uv sync                        # base install
uv sync --extra "test"         # with test dependencies
uv sync --extra "dev"          # with dev tools (pre-commit, mypy, debugpy)
uv sync --extra "all"          # everything

# Policy-specific extras (needed for VLA/transformer-based policies):
uv sync --extra "pi"           # pi0, pi0_fast, pi05
uv sync --extra "smolvla"
uv sync --extra "groot"
uv sync --extra "xvla"

# Simulation extras:
uv sync --extra "aloha"
uv sync --extra "pusht"
uv sync --extra "libero"       # Linux only
uv sync --extra "metaworld"
```

## Testing

```bash
# Run all tests
pytest tests -vv

# Run a single test file
pytest tests/test_specific_feature.py -sv

# Run a specific test
pytest tests/test_specific_feature.py::test_name -sv

# End-to-end training/eval tests (slow, require simulation extras)
make test-end-to-end DEVICE=cpu
```

Tests require git-lfs artifacts: `git lfs install && git lfs pull`

## Linting & Formatting

Uses pre-commit with ruff (format + lint), typos, pyupgrade, bandit, mypy, and prettier (markdown).

```bash
pre-commit install             # set up hooks
pre-commit run --all-files     # run all checks manually
```

Key ruff settings: line-length=110, target py312, isort with `lerobot` as first-party.

## Architecture

Source code is under `src/lerobot/`. The package is structured around these core modules:

### Configuration System

All configs are `@dataclass` classes using **draccus** (a dataclass-based CLI parser). `PreTrainedConfig` (in `configs/policies.py`) uses `draccus.ChoiceRegistry` for polymorphic policy selection via `--policy.type=act`. The `TrainPipelineConfig` (in `configs/train.py`) composes dataset, env, policy, optimizer, scheduler, eval, and wandb configs. CLI args use dot-notation: `--policy.dim_model=64 --dataset.repo_id=...`.

### Policies (`policies/`)

Each policy lives in its own subdirectory with a standard structure:
- `configuration_<name>.py` — config dataclass extending `PreTrainedConfig`
- `modeling_<name>.py` — the `PreTrainedPolicy` subclass (the actual model)
- Some policies also have `processor_<name>.py` for data pre/post-processing

`PreTrainedPolicy` (in `policies/pretrained.py`) is the base class for all policies. It extends `torch.nn.Module` with `HubMixin` for push/pull from HF Hub. Policies are instantiated via the factory in `policies/factory.py` using `make_policy()`.

Available policies: ACT, Diffusion, TDMPC, VQ-BeT, PI0, PI0Fast, PI05, SmolVLA, GR00T, MultiTaskDiT, WallX, XVLA, SAC (RL), SARM.

### Datasets (`datasets/`)

`LeRobotDataset` (in `datasets/lerobot_dataset.py`) is the core dataset class. Format: Parquet files for state/action + MP4 videos for vision. Integrates with HF Hub for storage/streaming. `LeRobotDatasetMetadata` handles schema info. The `datasets/factory.py` has `make_dataset()` for creating datasets from config.

### Robots (`robots/`)

`Robot` (in `robots/robot.py`) is the abstract base class. Each robot subdir contains its implementation. Robots expose `connect()`, `get_observation()`, `send_action()`, and calibration logic. Supported: SO-follower variants, Koch, HopeJR, LeKiwi, Reachy2, EarthRover, OpenARM, Unitree G1.

### Environments (`envs/`)

Simulation environments wrap gymnasium. `envs/factory.py` has `make_env()`. Supported: Aloha, PushT, LIBERO, MetaWorld. Env configs live in `envs/configs.py`. Each env can be installed as an optional extra.

### Processor Pipeline (`processor/`)

Pre/post-processing pipeline that converts between robot/dataset observations and policy-ready tensors. Handles normalization, image transforms, and action representations.

### Entry Points (CLI Scripts)

All CLI commands are defined in `pyproject.toml [project.scripts]`:
- `lerobot-train` — training loop (`scripts/lerobot_train.py`)
- `lerobot-eval` — evaluation (`scripts/lerobot_eval.py`)
- `lerobot-record` — data collection with a robot
- `lerobot-replay` — replay recorded episodes on robot
- `lerobot-calibrate` — robot motor calibration
- `lerobot-teleoperate` — teleoperation
- `lerobot-dataset-viz` — dataset visualization

### Other Key Modules

- `optim/` — optimizer and LR scheduler configs/factories
- `cameras/` — camera abstractions (OpenCV, Intel RealSense)
- `motors/` — motor bus abstractions (Dynamixel, Feetech, Damiao)
- `teleoperators/` — teleoperation device interfaces
- `async_inference/` — async policy inference for real-time control
- `transport/` — gRPC transport layer for distributed inference
- `rl/` — reinforcement learning utilities (SAC, HIL-SERL)

## Key Patterns

- **Factory pattern**: `make_policy()`, `make_dataset()`, `make_env()`, `make_optimizer_and_scheduler()` are the standard entry points for creating objects from configs.
- **HubMixin**: Policies and configs can be pushed/pulled from HF Hub via `save_pretrained()`/`from_pretrained()`.
- **Optional dependencies**: Many features (specific policies, robots, sim envs) require optional extras. Import guards are used throughout.
- **Python 3.12+**: The codebase uses modern Python features (type unions with `|`, etc.).
