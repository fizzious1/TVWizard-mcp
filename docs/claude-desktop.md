# Wire TVWizard into Claude Desktop

Prerequisite: you've paired your TV and claimed it at
[`tv.djwizard.ai/claim.html`](https://tv.djwizard.ai/claim.html), so
you have the bearer token + the config snippet. If not, start with
[quickstart.md](quickstart.md).

## Where the config file lives

Claude Desktop reads a single JSON file on startup.

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%AppData%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

The file may not exist yet — that's fine, just create it.

## The config

Paste this (with your real token from `/claim.html`):

```json
{
  "mcpServers": {
    "tvwizard": {
      "url": "https://tv.djwizard.ai/mcp/",
      "transport": "streamable-http",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN_HERE"
      }
    }
  }
}
```

If you already have other MCP servers configured, merge the `tvwizard`
entry into the existing `mcpServers` object — don't overwrite.

## Restart Claude Desktop

**Fully quit** (Cmd-Q on macOS, right-click the system tray icon on
Windows) and relaunch. A reload isn't enough — Claude Desktop reads the
config file once at process start.

## Verify

In Claude Desktop, start a new chat. Click the 🛠 icon in the bottom-
right (tool list). You should see six `tv.*` entries:

- `tv.list_devices`
- `tv.send_key`
- `tv.launch_app`
- `tv.list_apps`
- `tv.play_title`
- `tv.observe`

Ask: *"Use tv.observe to tell me what's on my TV."* If the bridge is
online, Claude responds with the current screen state.

## Claude Code / Cursor / Zed / Home Assistant

Any MCP-compatible client works. The auth shape is the same:

- URL: `https://tv.djwizard.ai/mcp/`
- Transport: streamable-http
- Header: `Authorization: Bearer <your token>`

Client-specific setup is the same pattern — consult the client's MCP
docs for where its config file lives.

## Rotating your token

If you suspect your token leaked:

1. On the TV, open the bridge app, tap **Revoke** (or
   `curl -X DELETE -H "Authorization: Bearer $TOKEN" https://tv.djwizard.ai/pair`).
2. Repair the TV from scratch — generate a new code, claim it,
   update the config.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Tools don't appear in Claude | Check the config path is right + restart (quit + relaunch, not just close-window). |
| `authentication required` on tool call | Token is wrong or revoked — re-claim. |
| `bridge offline` on every tool call | The TV's not reachable. Check it's powered on, on the internet, and that the bridge app is running. |
| `tv.play_title` returns "no matching streaming provider" | That title isn't available via JustWatch in your country. Try `provider: "stremio"` as a fallback. |

More in [troubleshooting.md](troubleshooting.md).
