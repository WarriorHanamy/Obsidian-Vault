---
created: 2026-03-30
tags: [project, vtol-interface, deployment]
status: active
priority: high
due: 2026-04-03
---

# VTOL Hover Policy Deployment

## Overview
在 `~/server/vtol-interface/` 使 vtol_hover policy 可部署到实际系统。

## Project Path
`~/server/vtol-interface/`

## Tasks
- [ ] #task 确认 ONNX 模型从 drone_racer 导出 📅 2026-04-03 ⏫ [[Projects/vtol_hover_deployment]]
- [ ] #task 配置 neural_infer.service 📅 2026-04-03 ⏫
- [ ] #task 配置 neural_executor.service 📅 2026-04-03 ⏫
- [ ] #task 测试部署: `make sim` 📅 2026-04-03 🔺
- [ ] #task 验证 policy 推理正常 📅 2026-04-03 🔺
- [ ] #task 编写部署文档 📅 2026-04-03 ⏬

## Task Query
```tasks
not done
description includes [[Projects/vtol_hover_deployment]]
sort by priority
```

## Technical Details

### Deployment Commands
```bash
# Build ROS2 workspace
make build

# Start simulation environment
make sim

# Attach to running session
make sim-attach

# Check status
make sim-status

# Kill simulation
make sim-kill
```

### Key Files
| File | Purpose |
|------|---------|
| `docker-compose.yml` | Docker services definition |
| `services/neural_infer.service` | Inference systemd service |
| `services/neural_executor.service` | Executor systemd service |
| `Makefile` | Build and sim commands |

### Docker Services
- `ros2` - Main ROS2 container
- `px4` - PX4 SITL
- `qgc` - QGroundControl (optional)

## Notes


## Related
- [[Projects/hover_policy_training]] - Policy source
- [[Projects/throttle_estimator]] - PX4 integration
