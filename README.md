# Stasho for Claude Code

[Stasho](https://stasho.page) is one memory for all your AI apps. Claude Code, Claude, ChatGPT, Cursor and other apps save their reports, plans and research in Stasho as real web pages. Later you find any of them by words or by meaning, in Stasho or from any connected app.

This repository holds the Stasho plugin for Claude Code. It adds Stasho's MCP server (`https://stasho.page/mcp`) and a skill that tells Claude Code when and how to save and find memories.

## Install

In Claude Code:

```text
/plugin marketplace add ybonda/stasho-plugin
/plugin install stasho@stasho
```

Then run `/mcp`, pick **stasho** and sign in. A Stasho page opens in your browser: sign in with Google, choose what Claude Code may do, and select **Allow**.

You need a Stasho account. The Free plan is enough to start.

## Use

Ask in plain words:

- "Save this plan to Stasho."
- "Search Stasho for how we set up the deploy."
- "Before you start, check Stasho for notes about this project."

## More

- Docs: <https://stasho.page/docs>
- Support: <https://stasho.page/support>
- Privacy: <https://stasho.page/privacy>
- Terms: <https://stasho.page/terms>

The plugin files are MIT licensed. The Stasho service has its own terms.
