---
name: stasho
description: Use when the user asks to save something to Stasho or to "remember" a report, plan, decision or research; when they ask to find, recall or search what they saved before ("what do I know about", "check Stasho", "have we done this before"); or when a task would clearly benefit from notes they saved in an earlier session. Stasho is the user's hosted memory, reached through the stasho MCP tools.
---

# Stasho

Stasho is the user's own memory for AI apps, hosted at <https://stasho.page>. Each memory is one complete web page (HTML) with a title, a category and tags. The `stasho_*` MCP tools reach one library: the one the user allowed when they signed in.

## When to save

- Save only when the user asks, or when they agreed earlier in this session that a kind of result should go to Stasho.
- Before saving a long result, call `stasho_similar` with its main text. If a very close memory exists, ask whether to update it (`stasho_update`) instead of saving a copy.
- Pick a category from the list the tools show (`stasho_status` lists them). Add two to five short tags.
- Fill `context` with facts the server cannot know, such as the project name or the repository, when they help find the memory later.

## How to save

- A short note: `stasho_remember` with the text.
- A report, plan or explainer: write one self-contained HTML page (inline CSS, no outside scripts) and save it with `stasho_remember_html`. Give it a clear `<title>` and a `<meta name="description">`.
- A page over 100 KB: call `stasho_begin_upload`, send the file to the returned link with an HTTP PUT (its `how` field has the command), then pass the `upload_id` to `stasho_remember_html` or `stasho_update`.
- After saving, tell the user the title and the short id.

## How to find

- `stasho_recall` gives the best memories for a question as ready text. Use it when the user asks what they know about something, or at the start of a task that may build on earlier work.
- `stasho_search` returns ranked matches with their ids. Use words from the user's question; it matches words and meaning.
- `stasho_list` shows the most recent memories.
- Only bring up results that clearly fit the task. If nothing fits, say so briefly or say nothing.

## Rules

- Never save secrets: keys, passwords, tokens or private data the user did not ask to keep.
- Never send chat history wholesale. Save the result the user wants kept, not the conversation.
- `stasho_forget` moves a memory to the Trash. Use it only when the user asks.
