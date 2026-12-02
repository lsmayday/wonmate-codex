---
name: wonmate-kv
description: 电商主图、海报、KV 文案或主视觉。业务码 kv-copy；出图前必须确认积分。
version: 1.0.0
author: Wonmate
---

# Wonmate KV / 主视觉

## 前置

1. 授权含 `wonmate:agent:run`；`whoami` 成功。
2. 已有目标项目。用户要主图文案、海报文案或主视觉时用本 Skill，**不要**落短剧设定 / 大纲。

## 步骤

1. `run_agent`：`skill_code=kv-copy`，`auto_generate=false`，新的 `idempotency_key`。
2. 轮询 `get_agent_status`。文案卡应由服务端 ops 落下；要出图时会出现待确认的生成批次。
3. 出图前：向用户展示条目与预估**积分**，明确同意后再 `resolve_agent_action(decision=accept)`。拒绝用 `reject`。
4. `get_canvas` 核对：应有 KV / 主图相关卡；**不应**出现「剧本设定」「全集大纲」类卡。

## 高风险

- 出图前必须确认；口头「好的」不能代替 `resolve_agent_action`。
- 对话积分仍会扣减，即使本轮只落文案卡。
- 不要写死画幅；用户未指定时沿用模型默认或画布已有参数。

## 错误恢复

同 `wonmate-agent`。若助手误交了短剧类卡，向用户说明并以画布实际内容为准，必要时新开 Run 纠正。
