---
name: wonmate-script-board
description: 某一张脚本卡上的分镜或按分镜落视频确认卡。对用户称「脚本编排」；业务码 script-board。
version: 1.0.0
author: Wonmate
---

# Wonmate 脚本编排

## 前置

1. 授权含 `wonmate:agent:run`；`whoami` 成功。
2. 画布上已有目标 `storyboard`（脚本卡）。用户说「按这张脚本卡写分镜 / 出镜头」时用本 Skill，**不要**走短剧 Skill。

## 步骤

1. 若用户没给出脚本卡节点 key：先 `get_canvas` 列出脚本卡；仍不明确则向用户追问 key，**不要**落卡、不要调模型硬猜。
2. `run_agent`：
   - `skill_code=script-board`
   - `node_key` = 该脚本卡 id
   - `auto_generate=false`（除非用户本轮明确要求直接生成并知晓耗积分）
   - 新的 `idempotency_key`
3. 轮询状态。待生成确认卡出现后，把模型 / 比例 / 分辨率 / 时长与预估**积分**告诉用户，再 `resolve_agent_action`。
4. 成功后 `get_canvas` 核对：应是该脚本卡被更新或按分镜落下的生成卡，**不是**短剧标题合同那套设定 / 全集大纲卡。

## 高风险

- 禁止改写成短剧标题合同，禁止默认出图出视频。
- 缺 `node_key` 时服务端会 `awaiting_user` 追问且不调模型；宿主应如实转述，不要自行开跑。
- 对话积分仍可能扣减。

## 错误恢复

同 `wonmate-agent`。脚本卡不属于当前项目或不存在时按 `40400` / 文案处理，不要编造 key。
