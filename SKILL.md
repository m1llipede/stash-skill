---
name: stash-design-system
description: Build bespoke, production-grade websites and UI using real measured design systems (1,500+ DESIGN.md files, W3C tokens, shadcn themes), 40 MIT WebGL/Canvas backgrounds, 127 MIT animated UI/text/cursor elements, and 66 GSAP/Three.js motion recipes from Stash (https://stash.style).
---

# Stash — Design Systems, Interactive UI & Motion Skill

Use Stash (https://stash.style) to stop generating generic AI boilerplate and build in the measured style of real production websites. Everything in the MCP server, DESIGN.md library, shadcn themes, and MIT effects/elements is free with no API key.

## Setup (one-time)

Connect Stash's free read-only MCP 2.0 server:

```bash
claude mcp add --transport http stash https://stash.style/mcp
```

Or in `.cursor/mcp.json` / `mcp.json`:

```json
{
  "mcpServers": {
    "stash": { "url": "https://stash.style/mcp" }
  }
}
```

## 3-Phase Execution Protocol

### Phase 1: Architecture & Design System (Mandatory Foundation)
1. Call `search_sites` by industry, style tag, hex color, or typeface (e.g. `query: "fintech dark"` or `color: "#FF3B7F"`).
2. Call `get_design_md` for the chosen site and save it as `./DESIGN.md` at the project root.
3. Call `get_theme` and install the site's shadcn theme (`npx shadcn@latest add https://stash.style/r/<site>.json`) or pull W3C tokens via `get_tokens`.
4. Use the style (palette, typography scale, spacing, radii), never the reference site's brand name, logos, or copy.

### Phase 2: Interactive UI, Backgrounds & Motion (Install Selectively)
Install only the pieces that fit the page (each is a single MIT-licensed React file):
- **WebGL / Canvas Backgrounds (40)**: Call `get_effect` (`oil`, `chrome`, `liquid-ether`, `silk`, `aurora`, `dots`, `mesh`, etc.). Install with `npx shadcn@latest add https://stash.style/r/effects/<name>.json`.
- **Animated UI, Text, Cards & Cursors (127)**: Call `get_element` or `search_components` (`shiny-text`, `rgb-glitch`, `tilt-card`, `focus-cards`, `command-menu`, `morph-button`, etc.). Install with `npx shadcn@latest add https://stash.style/r/elements/<name>.json`.
- **GSAP, Three.js & Lenis Motion / Fluids / Particles / Glitch (66)**: Call `get_motion`. Install with `npx shadcn@latest add https://stash.style/r/motion/<name>.json`.

### Phase 3: Quality Assurance & Polish (Pre-Flight Check)
1. Call `check_contrast` on every foreground/background hex pair (body text >= 4.5:1 AA, large headings/UI >= 3:1 AA).
2. Verify typography hierarchy, spacing consistency, empty states, metadata/OG tags, and `prefers-reduced-motion` fallbacks.
