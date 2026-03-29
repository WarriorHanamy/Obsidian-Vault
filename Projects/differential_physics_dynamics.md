---
created: 2026-03-30
tags: [project, drone_racer, physics, dynamics]
status: active
priority: low
due: 2026-04-03
---

# Differential Physics Reference Dynamics

## Overview
在 `~/server/drone_racer/` 实现基于微分物理的参考动力学加速度训练方法。

## Project Path
`~/server/drone_racer/src/core/dynamics/`

## Tasks
- [ ] #task 分析现有 dynamics 模块结构 📅 2026-04-03 🔺 [[Projects/differential_physics_dynamics]]
- [ ] #task 设计参考动力学模型 (reference dynamics) 📅 2026-04-03 🔺
- [ ] #task 实现加速度训练方法 📅 2026-04-03 ⏬
- [ ] #task 添加单元测试到 `test/dynamics/` 📅 2026-04-03 ⏬
- [ ] #task 集成到 vtol_hover env config 📅 2026-04-03 ⏬
- [ ] #task 验证训练效果对比 📅 2026-04-03 ⏬

## Task Query
```tasks
not done
description includes [[Projects/differential_physics_dynamics]]
sort by priority
```

## Technical Details

### Existing Dynamics Files
| File | Purpose |
|------|---------|
| `aerodynamics.py` | Air resistance models (phi, lyu, ma, gazebo) |
| `thrust.py` | First-order thrust dynamics (τs + 1) |
| `angular_velocity.py` | Angular velocity dynamics |
| `motor.py` | Motor dynamics |
| `allocation.py` | Control allocation |

### Design Considerations
- Reference dynamics should provide target acceleration
- Use for reward shaping or curriculum learning
- Compare with current physics simulation

### Test Location
```bash
# Run dynamics tests
python -m pytest test/dynamics/

# Create new test file
# test/dynamics/test_reference_dynamics.py
```

### Integration Points
- `src/task_cfgs/vtol_hover/env_cfg.py` - Add to env config
- `src/core/mdp/rewards.py` - Reference-based rewards

## Notes


## Related
- [[Projects/hover_policy_training]] - Main training task
- [[Projects/throttle_estimator]] - PX4 dynamics estimation
