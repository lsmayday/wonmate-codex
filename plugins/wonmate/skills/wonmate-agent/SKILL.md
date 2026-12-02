---
name: wonmate-agent
description: 未点名短剧、脚本卡或 KV 时，用托管助手规划并落卡；默认不出片，改口/停止/回答走专用工具。
version: 1.0.0
author: Wonmate
---

# Wonmate 托管助手

## 前置

1. 同意页已允许，且授权含 `wonmate:agent:run`。
2. `whoami` 成功；已有 `project_id`（没有则先用画布 Skill 创建）。

## 何时选用

用户要「规划并落到画布」，但**没有**点名短剧流程、某一张脚本卡、或电商主图 / KV。点名了就改用对应 Skill，不要本 Skill 硬扛。

## 步骤

1. `run_agent`：`message`、`project_id`、新的 `idempotency_key`；`auto_generate` 默认 `false`。不要传业务 `skill_code`（除非用户明确要目录里其它已启用码）。
2. 立即得到 `run_id` 后轮询 `get_agent_status`。一次调用只跑**一轮**助手对话。
3. 按状态继续：
   - `awaiting_user` 且有 `proposals` → 收集用户选择后 `answer_agent_questions`（`proposal_id` **或** `text`，二选一）+ 自己的幂等键。
   - `awaiting_user` 且有 `pendingAction` → 向用户说明条目（模型、比例、分辨率、时长）与预估**积分**；同意则 `resolve_agent_action(decision=accept)`，不同意 `reject`。口头「确认」**不能**代替本工具。
   - 用户改口 → `steer_agent_run`（同 `run_id` + 新幂等键）。运行中不要并行再开一个 `run_agent`（会 `42900`）。
   - 用户要停 → `stop_agent_run`。已提交的生成任务不受影响；对话冻结按结果文案处理。
4. `succeeded` 后可用 `get_canvas` 核对；`updatedNodes` 表示改了已有卡。`failed` / `stopped` 后若要继续，用**新**幂等键 `run_agent`，可带上次的 `session_id`。

## 高风险

- **即使不出片也会扣对话积分**；状态里的结算要转告用户。
- 同一 `idempotency_key` 不新开 Run、不二次扣对话积分。
- 只有用户在本轮话里已经明确要求直接生成并知晓耗积分时，才把 `auto_generate` 设为 `true`。
- 单 Run 总轮数有上限（默认 12）；触顶后状态为 `stopped`，需新开 Run。

## 错误恢复

| 情况 | 做法 |
| --- | --- |
| `40100` | 请用户执行 `codex mcp login` 后同一幂等键重试 |
| `42900` | 该项目已有进行中的 Run；等其结束或先 `stop` |
| `40000` | 参数不合法（如运行中 steer、口头确认生成）；按文案纠正 |
| 交付不完整 / `failed` | 向用户说明原因；用新幂等键重试，可带 `session_id` |
