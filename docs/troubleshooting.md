# Troubleshooting

Nothing works the first time. Here's what usually went wrong.

## Pairing

### The TV shows a code but `/claim.html` says "Code not recognised or expired"

- Codes live for 5 minutes. If you dawdled, generate a new one in the
  bridge app and try again.
- Double-check the digits — no letters, no spaces, 6 digits only.
- If you keep getting "not recognised" with a freshly-minted code: the
  TV's bridge may not have reached the relay yet. Check the bridge
  app's status — it should say "connected" or similar.

### `/claim.html` succeeds but I lost the token

The token is only shown once for a reason. Two options:

1. **Quickest:** pair again. On the TV, tap **Pair** to generate a new
   code, claim it with the same `device_id` (e.g. `living-room`) — you
   get a fresh token and the old one keeps working too (both resolve
   to the same device).
2. **Cleaner:** `curl -X DELETE -H "Authorization: Bearer $OLD_TOKEN"
   https://tv.djwizard.ai/pair` if you happen to still have the old
   token somewhere. Then re-pair.

## Bridge app

### "Waiting for connection" forever

- The bridge connects outbound to `wss://tv.djwizard.ai/bridge`. Make
  sure your TV's internet is working — open a browser and hit any
  website first.
- Check the bridge app's status screen — it'll tell you the last error
  if there was one.
- Some corporate / hotel / school networks block WebSockets. You'll
  know because other things in your house work but the bridge doesn't.
  Use a personal hotspot to rule it out.

### `tv.observe` returns "accessibility_not_granted"

The bridge needs Android's AccessibilityService permission to read the
screen. First time you call `tv.observe`, the bridge posts a
notification on the TV screen. Tap it, follow the prompt to
**Settings → Accessibility → TVWizard Bridge → On**, then ask Claude
to retry.

### Tools work but launch_app doesn't open the app

If `tv.launch_app` returns `ok: true` but the TV stays on the home
screen, the app isn't installed. Ask Claude to call `tv.list_apps` —
it'll tell you what's actually on the TV.

## Title resolution

### `tv.play_title` returns "no matching streaming provider"

The title isn't available on any supported service in your country
according to JustWatch. Options:

- Try `provider: "stremio"` — Stremio is a virtual provider keyed on
  IMDB, covers long-tail titles JustWatch doesn't track.
- Check [justwatch.com](https://www.justwatch.com) directly for your
  country. If it's listed as "Free with ads" or "Rent/Buy", it's
  deliberately not mapped — we only pick playable subscriptions.

### `tv.play_title` resolves the wrong thing

Classic cases: "Stranger Things" picks up a 2026 making-of movie
instead of the series; "Captain America: The First Avenger" picks up
Civil War.

Pass a `year`:

```
tv.play_title title: "Stranger Things" year: 2016 season: 1
tv.play_title title: "Captain America: The First Avenger" year: 2011
```

The `year` parameter switches the resolver to TMDB's strict typed
search endpoint and filters by release/first-air date.

### The wrong app opens — e.g. Disney+ on a Middle East TV

Some streaming services ship region-specific Android packages (Disney+
uses `com.disneyplus.mea` in MEA countries, not `com.disney.disneyplus`).
`tv.play_title` picks the right one automatically based on the
`country` parameter. If you passed `country: "US"` on a Middle East TV,
the resolver tried to open the US package — pass the actual country
the TV is in.

## Claude Desktop

### Tools don't show up

- You merged the JSON correctly? `mcpServers` is an object with one
  entry per server.
- You fully **quit** Claude Desktop (Cmd-Q on macOS, tray icon →
  Quit on Windows) — not just closed the window?
- The config file path is right for your OS — see
  [claude-desktop.md](claude-desktop.md).

### "HTTP 401" or "authentication required"

Token's wrong. Open the config, verify `Bearer ` (with a space) is
present, verify the token has no line break or trailing whitespace.
If in doubt, copy from `/claim.html` again.

## Still stuck?

- [Open an issue.](https://github.com/fizzious1/TVWizard-mcp/issues/new/choose) Include:
  - Relay version: `curl -s https://tv.djwizard.ai/health`
  - Bridge version: app's About screen
  - What you asked Claude, what it answered
  - Your country (some bugs are region-specific)
- General support: `hi@tv.djwizard.ai`
- Security issues: see [SECURITY.md](../SECURITY.md) — don't post to
  public issues.
