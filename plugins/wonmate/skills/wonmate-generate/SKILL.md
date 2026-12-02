---
name: wonmate-generate
description: 对已有生成卡提交图/视/音/文任务：估价、确认积分、提交、轮询、取消或重试。
version: 1.0.0
author: Wonmate
---

# Wonmate 生成

## 前置

1. 同意页已允许，且授权含 `wonmate:task:write`。
2. `whoami` 成功；目标生成卡已在画布上（由 `wonmate-canvas` 或托管助手落下）。

## 步骤

1. `list_models` / `list_canvas_tools` 选可用模型；**禁止**用 `submit_generate` 探测模型。
2. `estimate_generate` 取折扣后积分；向用户确认后再提交。
3. `get_canvas` 核对 `node_key` 与 `revision`。
4. `submit_generate`（`project_id`、`node_key`、`revision`、模型与偏好、`idempotency_key`）。参考与 `@` 由服务端按该节点重解析，不要自报金额或折扣。
5. 轮询 `get_task`（或 `list_tasks`）。取消用 `cancel_task`；失败重试用 `retry_task`。

批量出图 / 视频若来自托管助手的待确认卡，走 `resolve_agent_action`，不要口头「确认」代替。

## 高风险

- 提交会冻结**积分**；取消后已冻结的策略以任务结果文案为准，可能不退。
- 视频与高价模型必须先向用户说明预估积分并得到明确同意。
- 不要擅自提高分辨率、时长或出图张数；用户未指定时用目录默认 / 最短档。

## 错误恢复

| 情况 | 做法 |
| --- | --- |
| `2101` 积分不足 | 原样转述，不要改价重试 |
| `2104` / `2105` 额度 | 原样转述 |
| `42900` 并发已满 | 原样转述上限与已用，稍后重试 |
| `40100` | 请用户执行 `codex mcp login` 后，同一幂等键重试 |
| `40900` | 重读画布 revision 再提交 |
| 幂等撞到别人的键 | `40000`；换新的调用方幂等键，不要复用 |

## 范围外

AI 歌词、提取音轨、音色工坊、旁路改价。
