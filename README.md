# Zotero MCP

This repository is a publishable fork of `cookjohn/zotero-mcp`.

It keeps the original integrated Zotero plugin + MCP architecture, and adds several write-side improvements for AI-assisted literature collection workflows.

## What This Fork Adds

- `write_item` supports `collectionKeys` when creating items
- `write_item` supports `action = "create_from_url"`
- URL imports try Zotero translators first
- If translator import fails, the item falls back to `webpage`

These changes make it easier to let an AI assistant:

- search the web for relevant papers
- create proper Zotero items from article and abstract pages
- save them directly into a target Zotero collection

## Upstream Architecture

This project uses the same unified architecture as the upstream project:

```text
AI Client <-> Streamable HTTP <-> Zotero Plugin (with integrated MCP server)
```

The integrated plugin exposes search, content extraction, collection browsing, semantic search, and write operations to MCP clients.

## Related Project

This fork is designed to work well with:

- [zotero-word-mcp](https://github.com/Zhangchaokai1/zotero-word-mcp)

That companion MCP focuses on inserting Zotero native citations into Microsoft Word.

## Installation

1. Download the latest `.xpi` from this fork's [Releases](https://github.com/Zhangchaokai1/zotero-mcp/releases).
2. Install it in Zotero via `Tools -> Add-ons`.
3. Restart Zotero.
4. Open `Preferences -> Zotero MCP Plugin` and enable the integrated server.

## Development

```bash
git clone https://github.com/Zhangchaokai1/zotero-mcp.git
cd zotero-mcp/zotero-mcp-plugin
npm install
npm run build
```

## Release Notes

Release preparation is documented in:

- [PUBLISHING.md](PUBLISHING.md)

Fork-specific changes are documented in:

- [FORK_CHANGES.md](FORK_CHANGES.md)

## Upstream Credit

Original upstream project:

- [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp)

## License

MIT
