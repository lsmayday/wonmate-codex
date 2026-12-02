---
name: wonmate-assets
description: 在当前空间搜索已有素材，并挂到画布节点；本期不做本地上传。
version: 1.0.0
author: Wonmate
---

# Wonmate 素材

## 前置

1. 同意页已允许，且授权含 `wonmate:asset:read`；挂到画布还需 `wonmate:project:write`。
2. `whoami` 成功。

## 步骤

1. `search_assets` 按关键词 / 类型检索当前空间素材。
2. 需要详情时 `get_asset`；只使用归属校验通过的 `asset_id`。
3. `apply_asset_to_canvas` 挂到目标节点（带 `project_id`、`asset_id`、`base_revision`）。
4. 需要预览时用项目返回的 `previewUrl` 在浏览器中打开（不要调用 `get_preview_link`）。

## 高风险

- 本期**不提供**连接器侧二进制上传。用户本地文件请先在 Wonmate 入库，再搜索挂接。
- 禁止把其它空间或无权访问的 `asset_id` 写进画布。

## 错误恢复

| 情况 | 做法 |
| --- | --- |
| `40300` | 素材不属于当前空间或授权不足；换空间或请用户重新授权 |
| `40100` | 请用户执行 `codex mcp login` 后同一幂等键重试 |
| `40900` | 重读画布 revision 再挂接 |
| `40400` | 素材或项目不存在；不要编造 |

## 范围外

提取音轨 / 画面、裁剪、转码、厂商安全校验的补救调用。
