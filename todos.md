# 📋 Task Dashboard

> **单一入口** - 所有任务的统一视图

---

## 🔥 活跃任务

### 高优先级 ⏫
```tasks
not done
priority is high
sort by due
```

### 中优先级 🔺
```tasks
not done
priority is medium
sort by due
```

### 低优先级 ⏬
```tasks
not done
priority is low
sort by due
```

---

## 📅 本周到期
```tasks
not done
due before 2026-04-04
sort by due
```

---

## 📁 当前项目

| 项目 | 状态 | 截止 | 链接 |
|------|------|------|------|
| Hover Policy Training | 🟢 Active | 2026-04-03 | [[Projects/hover_policy_training]] |
| VTOL Hover Deployment | 🟢 Active | 2026-04-03 | [[Projects/vtol_hover_deployment]] |
| Throttle Estimator | 🟢 Active | 2026-04-03 | [[Projects/throttle_estimator]] |
| Differential Physics | 🟢 Active | 2026-04-03 | [[Projects/differential_physics_dynamics]] |

---

## 📥 快速捕获

*使用 QuickAdd 或手动添加到这里，稍后整理*

```tasks
not done
path includes Inbox
```

---
---

# 参考指南

## GTD 工作流

```
Inbox → 收集 → Clarify → Organize → Review → Do
```

## 文件夹结构

| 文件夹 | 用途 |
|--------|------|
| `Inbox/` | 快速捕获 |
| `Projects/` | 活跃项目 |
| `NextActions/` | 可执行任务 |
| `WaitingFor/` | 等待中 |
| `SomedayMaybe/` | 未来可能 |
| `References/` | 参考资料 |
| `Archives/` | 归档 |
| `Templates/` | 模板 |

## Tasks 插件语法

| Emoji | 含义 | 示例 |
|-------|------|------|
| 📅 | 截止日期 | `📅 2024-01-15` |
| ⏳ | 开始日期 | `⏳ 2024-01-10` |
| ✅ | 完成日期 | `✅ 2024-01-14` |
| 🔁 | 循环 | `🔁 every day` |
| ⏫ | 高优先级 | `⏫` |
| 🔺 | 中优先级 | `🔺` |
| ⏬ | 低优先级 | `⏬` |

## 任务格式

```markdown
- [ ] #task 任务描述 📅 YYYY-MM-DD ⏫ [[Projects/项目名]]
```

## 已完成任务

```tasks
done
sort by done desc
limit 10
```
