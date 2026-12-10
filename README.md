# Made Good Designs: Claude Code plugin

Adds the free [Made Good Designs](https://madegooddesigns.com/design-mcp-server/) design MCP server to Claude Code, plus a skill that tells Claude to use it before building or restyling UI.

Claude Code keeps MCP tools out of view until it decides to look for them, so on its own it rarely reaches for a design server. The skill fixes that: when a task involves UI, colour or type, Claude loads the design tools and works from real references.

**Install:** [get it from the Claude plugin directory](https://claude.ai/customize/plugins/id/6e0e7605-7335-48c0-adf9-f6ad2ca103d6%40anthropic-plugin-directory?via=directory). It works in Claude Code, Cowork and the Claude apps.

Setup guide: https://madegooddesigns.com/design-mcp-server/

## What you get

- **UI references with code:** search real UI screens and multi-step flows, then pull ready-to-adapt code.
- **Colour:** website palettes with roles, colour combinations and WCAG contrast checks.
- **Type:** font pairings, type scales and the typefaces brands use.
- **Themes and specs:** shadcn/ui themes and DESIGN.md files.
- **More design tools:** icons, colour scales, design tokens and print sizes through `browse_design_tools` and `run_design_tool`.

No account and no API key. The server is public and its tools are read-only.

## What's in the plugin

- **One remote MCP server:** the lean Made Good Designs endpoint, https://madegooddesigns.com/inspiration/mcp/core (24 core tools; the rest are reachable through `browse_design_tools`).
- **One skill, design-references:** tells Claude when and how to use the design tools.

Already added Made Good Designs from Claude's connector directory? The skill works with that connection too; you can keep either.

## Privacy and support

- Privacy policy: https://madegooddesigns.com/design-mcp-server/privacy/
- Support: hello@madegooddesigns.com

## License

MIT
