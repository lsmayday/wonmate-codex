---
name: wonmate-duanju
description: 短剧策划落卡：剧本设定、分集大纲等。经托管助手 run_agent，业务码 duanju / creative-script / selling-outline。
version: 1.0.0
author: Wonmate
---

# Wonmate 短剧策划

## 前置

1. 授权含 `wonmate:agent:run`；`whoami` 成功。
2. 已有目标项目。用户说「按短剧流程」「写剧本设定」「拆分集」时用本 Skill；**不要**改用脚本编排或 KV。

## 步骤

1. `run_agent`：
   - `skill_code`：`duanju`（默认短剧流程）、`creative-script` 或 `selling-outline`（按用户原话选用，不要擅自改码）
   - `auto_generate=false`
   - 新的 `idempotency_key`
2. 轮询 `get_agent_status`。有方案卡时用 `answer_agent_questions`；待生成确认用 `resolve_agent_action`。
3. 成功标准：状态进入 `succeeded` 或合理的 `awaiting_user`，且画布上有**服务端 ops** 落下的设定 / 大纲 / 分集类卡。完成后 `get_canvas` 核对。
4. 只有对话、没有 ops → 视为失败，向用户说明并重试（新幂等键，可带 `session_id`）。

## 高风险

- **禁止**在对话侧写完剧本正文却不调 `run_agent`。
- **禁止**让用户回到 C 端点按钮才落卡。
- 对话积分仍会扣减；出片前必须确认。
- 不要写死竖屏 / 横屏 / 集数；形态约束来自用户本轮说明或已确认参数。

## 错误恢复

同 `wonmate-agent`：`40100` 请用户 `codex mcp login` 重连；`40900` 重读画布；超时用同一幂等键查状态；`failed` 用新键续跑。

## 不要做

脚本卡分镜（改用 `wonmate-script-board`）、电商主图 KV（改用 `wonmate-kv`）。
