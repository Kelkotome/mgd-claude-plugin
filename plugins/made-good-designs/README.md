# Made Good Designs for Claude Code

Adds the free Made Good Designs design MCP server to Claude Code, plus a design-references skill that tells Claude to use it before building or restyling a user interface, or choosing colours, fonts or a type scale.

## What it does

- **UI references with code:** search real UI screens and multi-step flows, then pull ready-to-adapt HTML.
- **Colour:** website palettes with roles, colour combinations and WCAG contrast checks.
- **Type:** font pairings, type scales and the typefaces brands use.
- **Themes and specs:** shadcn/ui themes and DESIGN.md files.
- **More tools:** icons, colour scales, design tokens and print sizes through `browse_design_tools` and `run_design_tool`.

## Network and data

The plugin runs no local code. It contains one remote MCP server and one skill, which is plain text.

- **Only network connection:** the Made Good Designs MCP server, run by Made Good Designs. No sign-in, and every tool is read-only. The server address carries a tag that only tells Made Good Designs the connection came from this plugin.
- **What is sent:** the arguments Claude passes to a tool (for example a search phrase, or two colours to compare), plus standard request data (IP address and user agent).
- **What is kept:** tool calls are logged to improve search results and deleted after 12 months. No account, and no access to your files or conversation.
- **Privacy policy and support contact:** listed in the repository's main README.

## License

MIT
