# Wonmate for Codex

Connect Codex to [Wonmate](https://www.wonmate.com) over the existing MCP endpoint.

## Install

```bash
codex plugin marketplace add https://github.com/lsmayday/wonmate-codex.git --ref main
codex plugin add wonmate@wonmate
```

Fallback (Remote MCP only):

```bash
codex mcp add --url https://www.wonmate.com/mcp wonmate
```

Local path (dev):

```bash
codex plugin marketplace add /absolute/path/to/aigc/connector/codex-marketplace --ref main
codex plugin add wonmate@wonmate
```

## Auth

Complete the browser consent page when prompted (`codex mcp login` if needed). Then ask Codex to call `whoami`.

## Skills

Bundled under `skills/`. Host-specific reconnect / preview wording is generated for Codex (browser `previewUrl`; no `get_preview_link`).
