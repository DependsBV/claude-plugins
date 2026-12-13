# Depends OS for Claude Code

The `depends-os` plugin connects Claude Code to Depends OS, the workspace for SEO and GEO content per brand.

It adds two things:

- **The Depends OS MCP server** (`https://www.depends.app/api/v1/mcp`). You sign in with your Depends account.
- **A short reminder on every turn**: Depends OS holds the approved data of each brand (voice, facts with their source, keywords, pages, Search Console), so Claude reads the brand there first: `get_briefing` before it writes about a topic or page, `search_memory` for a fact.

## Install

In Claude Code:

```
/plugin marketplace add DependsBV/claude-plugins
/plugin install depends-os@depends
```

Then type `/mcp`, choose `depends-os` and sign in in the browser.

On Claude Code 2.1.275 or later, one step also works:

```
/plugin install depends-os --marketplace DependsBV/claude-plugins
```

## Update

```
/plugin marketplace update depends
```

## What runs on your machine

Only one command, on every prompt you send: `echo` with the reminder text in `plugins/depends-os/hooks/hooks.json`. It reads nothing and sends nothing. The MCP server runs at Depends; what it may do depends on the rights of your Depends account.

## Questions

Write to the Depends team at https://www.depends.app.
