---
id: X-04
title: MCP with Claude
summary: Connect Claude (or another MCP assistant) to EA Explorer, and see every call it makes.
---

## What you will do

Connect an AI assistant through MCP, ask it to work on the model, and see every call it makes on your behalf. Foundation's F-07 asked questions; here you set it up as a developer would.

## Before you start

- EA Explorer running, the model **Protea Insurance (tutorials)**, and Claude Code or Claude Desktop.
- No starting file.

## Steps

1. Open **AI (MCP) > Connect your AI assistant**: copy the address.
2. Make a token with the **MCP** area, read only: **Me > My tokens and keys**.
3. In PowerShell (not cmd), add EA Explorer to Claude Code as the screen shows: `claude mcp add --transport http eaexplorer <address> --header "Authorization: Bearer $env:EAX_TOKEN"`, with the token in `EAX_TOKEN`.
4. Ask: *List the models I can see.* Then: *In Protea Insurance (tutorials), what depends on the Mainframe Partition?*
5. Open **AI (MCP) > My AI activity**: each call, with what it read.

## Check your work

Your assistant answers from the model, and every call is in **My AI activity**.

## If something goes wrong

- **The assistant cannot connect.** Check the address and that the token has the MCP area.

## What next

X-05 builds a report. To read more: [[connect-your-ai-assistant]], [[see-your-ai-activity]].
