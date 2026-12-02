---
name: wonmate-canvas
description: 查看与修改 Wonmate 画布结构：建卡、改提示词或参数、挂接参考、删卡、换空间；打开预览面板。
version: 1.0.0
author: Wonmate
---

# Wonmate 画布

## 前置

1. 用户已在同意页允许本连接器，且授权含 `wonmate:project:read` / `wonmate:project:write`。
2. 先调 `whoami`，确认当前用户与空间。需要换空间时：`list_spaces` → `switch_space`，**不要**再引导用户打开同意页。

## 步骤

1. `list_projects` 选已有项目，或 `create_project` 新建。
2. 用返回的 `previewUrl` 在浏览器中打开预览。Codex 无内嵌预览登录，**不要**调用 `get_preview_link`。
3. `get_canvas` 取摘要（id、类型、标题、revision、连线端点）。需要某张卡正文时再带 `node_key`。
4. 写操作走 `apply_canvas_ops`，带当前 `base_revision`。只使用画布 ops 词表：`node.upsert` / `node.patch` / `node.remove` / `edge.upsert` / `edge.remove`。
5. 同一角色要绑多张参考图时：可 `node.upsert` `type=subject`（`data.description` 写简述）；把已有图/音卡 `edge.upsert` 到主体（图≤4、音≤1，服务端写槽）；再把主体 `edge.upsert` 到生成卡。不要手写整表 `images`。
6. 建卡或改卡后：若预览已打开，告诉用户卡已出现，**不要**叫用户手动刷新。

## 高风险

- 禁止编造 `node_key`；一律来自 `get_canvas` 或本轮 `apply_canvas_ops` 的返回。
- 禁止整份覆盖画布、禁止 `force`。
- 不要默认竖屏 / 横屏 / 某一片种；画幅与交付形态以用户本轮说明或画布已有参数为准。

## 错误恢复

| 情况 | 做法 |
| --- | --- |
| `40100` | 请用户执行 `codex mcp login`（或宿主等价登录），重连后用**同一幂等键**重试 |
| `40900` | 重新 `get_canvas` 取新 revision，再写 |
| `40400` | 项目对当前空间不可见或不存在；向用户说明，不要编造内容 |
| 超时 | 用同一幂等键查状态；不要换键重放写操作 |

## 范围外

试稿、导演台、时间线导出、音色工坊、AI 歌词、资产加工（提取音轨/画面、裁剪、转码）、充值与改价。
