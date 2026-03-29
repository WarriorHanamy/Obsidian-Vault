---
created: 2026-03-30
tags: [project, px4, estimation]
status: active
priority: medium
due: 2026-04-03
---

# Throttle Estimator (PX4-Neupilot)

## Overview
在 `~/PX4-Neupilot/` 添加 throttle estimator 模块。

## Project Path
`~/PX4-Neupilot/`

## Tasks
- [ ] #task 分析现有 ZeroOrderHoverThrustEkf 实现 📅 2026-04-03 🔺 [[Projects/throttle_estimator]]
- [ ] #task 设计新 throttle estimator 功能需求 📅 2026-04-03 🔺
- [ ] #task 实现 C++ 模块 `src/modules/throttle_estimator/` 📅 2026-04-03 🔺
- [ ] #task 添加参数到 `hover_thrust_estimator_params.c` 📅 2026-04-03 ⏬
- [ ] #task 编写单元测试 📅 2026-04-03 ⏬
- [ ] #task SITL 仿真验证 📅 2026-04-03 ⏬

## Task Query
```tasks
not done
description includes [[Projects/throttle_estimator]]
sort by priority
```

## Technical Details

### Reference Implementation
- `src/modules/mc_hover_thrust_estimator/` - Existing hover thrust estimator
- `ZeroOrderHoverThrustEkf` - EKF implementation

### Key Files to Study
| File | Purpose |
|------|---------|
| `MulticopterHoverThrustEstimator.hpp` | Main interface class |
| `MulticopterHoverThrustEstimator.cpp` | Implementation |
| `zero_order_hover_thrust_ekf.hpp` | EKF algorithm |
| `hover_thrust_estimator_params.c` | Parameters |

### uORB Topics Used
- `hover_thrust_estimate` - Output publication
- `vehicle_local_position` - Position/velocity input
- `vehicle_thrust_setpoint` - Thrust command input
- `control_allocator_status` - Allocator feedback

### Build Commands
```bash
# Build PX4
make px4_sitl

# Run SITL simulation
make px4_sitl gz_x500

# Run tests
make tests
```

## Notes


## Related
- [[Projects/vtol_hover_deployment]] - Integration target
- [[Projects/hover_policy_training]] - Related hover work
