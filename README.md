# Documentation.AI plugin for Grok Build

The Documentation.AI plugin connects Grok Build (formerly Cursor) to your [Documentation.AI](https://documentation.ai) projects. Ask the agent to write, edit, reorganize and publish your product docs, knowledge base, help center or API reference, and to look up how Documentation.AI works.

## What it adds

| Part | What it does | Sign-in |
| --- | --- | --- |
| `documentation-ai`: the [Authoring MCP Server](https://documentation.ai/docs/ai/authoring-mcp-server) | Reads, edits and publishes your projects: pages, `documentation.json`, images and files, and working versions | Your Documentation.AI account |
| `documentation-ai-docs`: the [Reader MCP Server](https://documentation.ai/docs/ai/reader-mcp-server) of the Documentation.AI docs | Searches and reads the Documentation.AI documentation | None |
| **Update documentation** skill | Finds the project, puts larger changes on a separate working version, shows you the diff, and publishes only after you agree | None |

## Install

Install **Documentation.AI** from the Grok Build Marketplace. In Grok Build, open **Customize** in the sidebar, find Documentation.AI, select **Install**, and choose a project or user scope.

If you added the Authoring MCP Server by hand earlier, remove its entry from `~/.cursor/mcp.json` or `.cursor/mcp.json` after installing, so you don't have two entries for the same server.

## Sign in

The first time the agent uses a Documentation.AI tool, Grok Build opens your browser. Sign in with your Documentation.AI account, or create one, and approve access. Grok Build registers itself with Documentation.AI's sign-in automatically, so there are no API keys to copy.

The plugin reaches only the projects your account can access, with your organization role:

- **Viewer**: search and read.
- **Editor** and **Admin**: also write, edit, manage working versions, and publish.
- **Admin**: also delete files from the media library.

## Try it

- Find every page in our docs that mentions the old pricing tiers and update them on a new working version.
- Write a help center article on resetting two-factor authentication from my notes and add it under Account.
- Move all billing pages into a Billing group and add redirects for the old URLs.

Page and `documentation.json` edits appear as unpublished changes in the same Web Editor your team uses. They reach your live site only when the live version is published, or a working version is applied to it. Banners, media library changes and site access apply at once.

## Network endpoints and credentials

The plugin holds no code, scripts or hooks. It connects to two servers:

- `https://api.documentation.ai/mcp`: the Authoring MCP Server. Sign-in is OAuth 2.1 with PKCE through `https://clerk.documentation.ai`. Grok Build keeps the tokens; the plugin stores none.
- `https://documentation.ai/docs/_mcp`: the Reader MCP Server of the Documentation.AI docs. It is public and needs no credentials.

## Support

- Docs: [Authoring MCP Server](https://documentation.ai/docs/ai/authoring-mcp-server)
- Contact: [documentation.ai/contact](https://documentation.ai/contact) or support@documentation.ai
- [Privacy policy](https://documentation.ai/legal/privacy) and [terms](https://documentation.ai/legal/terms)

## License

[MIT](LICENSE)
