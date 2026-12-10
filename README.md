# Made Good Designs: Claude Code plugin

Adds the free [Made Good Designs](https://madegooddesigns.com/design-mcp-server/) design MCP server to Claude Code, plus a skill that tells Claude to use it before building or restyling UI.

Claude Code keeps MCP tools out of view until it decides to look for them, so on its own it rarely reaches for a design server. The skill fixes that: when a task involves UI, colour or type, Claude loads the design tools and works from real references.

## Install

```
/plugin marketplace add Kelkotome/mgd-claude-plugin
/plugin install made-good-designs@made-good-designs
```

## What you get

- **UI references with code:** search real UI screens and multi-step flows, then pull ready-to-adapt code.
- **Colour:** website palettes with roles, colour combinations and WCAG contrast checks.
- **Type:** font pairings, type scales and the typefaces brands use.
- **Themes and specs:** shadcn/ui themes and DESIGN.md files.
- **More design tools:** icons, colour scales, design tokens, converters and print sizes through `browse_design_tools` / `run_design_tool`.

No account, no API key. The server is public and read-only.

## What's in this plugin

| File | Purpose |
|---|---|
| `plugins/made-good-designs/.mcp.json` | Connects Claude Code to `https://madegooddesigns.com/inspiration/mcp/core` (24 core tools; the rest are reachable through `browse_design_tools`). |
| `plugins/made-good-designs/skills/design-references/SKILL.md` | Tells Claude when and how to use the design tools. |

Already added Made Good Designs from Claude's connector directory? The skill works with that connection too; you can keep either.

## Privacy

See https://madegooddesigns.com/design-mcp-server/privacy/

## License

MIT
