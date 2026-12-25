# Connecting Higgsfield

The server address is the same everywhere:

```
https://mcp.higgsfield.ai/mcp
```

Sign-in happens in the browser with the user's own Higgsfield account. No API key is needed. Never ask the user to paste a password or token into the chat. Menu names can change; if a step does not match, check the current help pages of the app.

## Claude (web or desktop app)

1. Open claude.ai/customize/connectors.
2. Add a custom connector, name it Higgsfield, paste the address.
3. Add, then Connect, and sign in.

## Claude Code

```
claude mcp add --transport http --scope user higgsfield https://mcp.higgsfield.ai/mcp
```

Then run `/mcp` inside Claude Code and sign in.

## OpenAI Codex

```
codex mcp add higgsfield --url https://mcp.higgsfield.ai/mcp
codex mcp login higgsfield
```

In the desktop app: Settings, MCP servers, Add server, Streamable HTTP, paste the address, save, restart, then Authenticate.

## Google Antigravity

App: Plugins, Installed, MCP Servers, Add, Custom, paste the address, Continue, Add, then Authenticate.

Command line:

```
agy mcp add --type http higgsfield https://mcp.higgsfield.ai/mcp
```

Then run `/mcp`, select higgsfield and choose Authenticate.

## Gemini CLI

```
gemini mcp add --transport http higgsfield https://mcp.higgsfield.ai/mcp
```

Then run `/mcp auth higgsfield`.

## After connecting

Start a new chat or session if the tools do not appear. Check with a call that costs nothing, such as listing the video models.

Higgsfield's own page names Claude (and ChatGPT) and "any MCP-compatible client". The Codex and Google steps follow those companies' general instructions. If sign-in fails there, say so plainly and do not work around it.
