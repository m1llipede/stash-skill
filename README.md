# Stash Agent Skill (`stash.style`)

[![Stash MCP connector](https://glama.ai/mcp/connectors/style.stash/stash/badges/score.svg)](https://glama.ai/mcp/connectors/style.stash/stash)

Give Claude Code, Cursor, Codex, and Antigravity direct access to **1,500+ real websites' measured `DESIGN.md` files**, W3C design tokens, shadcn themes, **40 MIT WebGL/Canvas backgrounds**, **127 MIT animated UI/text/cursor elements**, and **66 GSAP/Three.js motion recipes** — free, no API key.

## Install the Skill

```bash
npx skills add m1llipede/stash-skill
```

## Connect the Free MCP 2.0 Server

```bash
claude mcp add --transport http stash https://stash.style/mcp
```

Or add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "stash": { "url": "https://stash.style/mcp" }
  }
}
```

## What's Inside
- **Phase 1 — Design Systems**: `search_sites` (by words, hex color, or font), `get_design_md` (Google Stitch format), `get_tokens` (W3C 2025.10), `get_theme` (`npx shadcn@latest add https://stash.style/r/<site>.json`).
- **Phase 2 — Interactive UI & Motion**: `get_effect` (40 WebGL/Canvas backgrounds), `get_element` (127 UI, text, card, and cursor components), `get_motion` (66 GSAP/Three.js/Lenis recipes), `search_components` (580+ open-source components).
- **Phase 3 — QA**: `check_contrast` (exact WCAG 2.1 contrast ratios and AA/AAA verdicts).

Visit at [stash.style](https://stash.style) · [Agents & MCP Setup](https://stash.style/agents) · [Official MCP Registry (`style.stash/stash`)](https://registry.modelcontextprotocol.io)
