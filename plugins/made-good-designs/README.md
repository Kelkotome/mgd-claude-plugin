# Made Good Designs for Claude Code

Adds the free Made Good Designs design MCP server to Claude Code, plus a `design-references` skill that tells Claude to use it before building or restyling a user interface, or choosing colours, fonts or a type scale.

## What it does

- **UI references with code:** search real UI screens and multi-step flows, then pull ready-to-adapt HTML.
- **Colour:** website palettes with roles, colour combinations and WCAG contrast checks.
- **Type:** font pairings, type scales and the typefaces brands use.
- **Themes and specs:** shadcn/ui themes and DESIGN.md files.
- **More tools:** icons, colour scales, design tokens and print sizes through `browse_design_tools` / `run_design_tool`.

## Network and data

The plugin runs no local code. It contains one remote MCP server and one skill (a Markdown file).

- **Only network endpoint:** `https://madegooddesigns.com/inspiration/mcp/core?ref=claude-code-plugin` (streamable HTTP, no sign-in, read-only tools). The `ref` value only tells Made Good Designs that the connection came from this plugin.
- **What is sent:** the arguments Claude passes to a tool (for example a search phrase or two colours to compare), plus standard request data (IP address, user agent).
- **What is kept:** tool calls are logged to improve search results and deleted after 12 months. No account, no API key, no access to your files or conversation.
- **Privacy policy:** https://madegooddesigns.com/design-mcp-server/privacy/
- **Support:** hello@madegooddesigns.com

## License

MIT
