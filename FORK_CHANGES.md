# Fork Changes

This fork keeps the upstream Zotero MCP architecture, but adds several write-side improvements used in AI-assisted literature collection workflows.

## Added capabilities

- `write_item` supports `collectionKeys` on create
- `write_item` supports `action = "create_from_url"`
- URL import tries Zotero translators first
- If translator import fails, the item falls back to `webpage`

## Why these changes were added

The main goal of this fork is to let an AI assistant:

- search the web for relevant papers or policy pages
- send them directly into a target Zotero collection
- preserve better item typing when the source page is a journal, conference, preprint, or publisher page

## Companion project

This fork is designed to work well with:

- `zotero-word-mcp`

That companion MCP focuses on inserting Zotero native citations into Microsoft Word.
