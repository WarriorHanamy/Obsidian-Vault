---
created: 2026-03-30
tags: [project, drone_racer, rl-training]
status: active
priority: high
due: 2026-04-03
---

# Hover Policy Training

## Overview
在 `~/server/drone_racer/` 使用 Docker 训练 VTOL hover policy。

## Project Path
`~/server/drone_racer/`

## Tasks
- [ ] #task 启动 PTY session 进行训练 📅 2026-04-03 ⏫ [[Projects/hover_policy_training]]
- [ ] #task 执行 hover training: `dockrun python scripts/sweep_cfgs/hover_normal.py --max_iterations 2000` 📅 2026-04-03 ⏫
- [ ] #task 监控训练进度 (SwanLab logger) 📅 2026-04-03 ⏫
- [ ] #task 导出 ONNX 模型到 `$HOME/server/` 📅 2026-04-03 ⏫
- [ ] #task 验证导出模型可用性 📅 2026-04-03 🔺

## Task Query
```tasks
not done
description includes [[Projects/hover_policy_training]]
sort by priority
```

## Technical Details

### Training Command
```bash
# Start PTY session
agent_bins/shell

# Run training (inside container)
dockrun python scripts/sweep_cfgs/hover_normal.py --max_iterations 2000

# Quick validation
dockrun python scripts/sweep_cfgs/hover_normal.py --max_iterations 100 --num_envs 512
```

### Key Files
| File | Purpose |
|------|---------|
| `scripts/sweep_cfgs/hover_normal.py` | Hover training sweep script |
| `src/task_cfgs/vtol_hover/env_cfg.py` | Hover environment config |
| `src/task_cfgs/vtol_hover/rl_cfg.py` | PPO hyperparameters |
| `src/core/mdp/rewards.py` | Reward functions |
| `src/core/dynamics/thrust.py` | Thrust dynamics model |

### Output
- Model checkpoint: `logs/vtol_hover/normal/`
- ONNX export: `$HOME/server/vtol_hover_policy.onnx`

## Notes


## Related
- [[Projects/vtol_hover_deployment]] - Deployment target
- [[Projects/differential_physics_dynamics]] - Related dynamics work
