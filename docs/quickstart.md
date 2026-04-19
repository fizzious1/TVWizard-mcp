# Quickstart — 5 minutes to your first "play Scrubs"

This walks you end-to-end from a fresh Android TV to Claude playing what
you ask. Five minutes, two devices (TV + laptop), no terminal required.

## What you need

- An Android TV, Google TV, or Android TV box signed in to its home
  screen. Tested on Android 9+.
- A laptop or phone with Claude Desktop ([download here](https://claude.ai/download)).
- Ten minutes of patience the first time.

## 1. Install the bridge on your TV

1. On the TV, open the Play Store and enable **Install unknown apps** for
   your browser or file manager of choice. (Settings → Apps → Special
   app access → Install unknown apps — the exact path varies by maker.)
2. Open a browser on the TV, go to
   [`github.com/fizzious1/TVWizard-mcp/releases/latest`](https://github.com/fizzious1/TVWizard-mcp/releases/latest),
   download the `.apk`.
3. Open the downloaded file. Tap **Install** when prompted.
4. Launch the **TVWizard Bridge** app. It sits on the launcher next to
   your streaming apps.

Faster path if you know `adb`: `adb -s <tv-ip>:5555 install -r tvwizard-bridge-v0.3.0-debug.apk`.
Details in [install-bridge.md](install-bridge.md).

## 2. Pair

1. In the bridge app, tap **Pair**. You'll see a 6-digit code.
2. Leave the TV on that screen. The code expires in 5 minutes — plenty
   of time.

## 3. Claim on the web

1. On your laptop or phone, open [`tv.djwizard.ai/claim.html`](https://tv.djwizard.ai/claim.html).
2. Type the 6-digit code.
3. Pick a name for this TV. `living-room` is the default. Use lowercase,
   numbers, and dashes.
4. Hit **Claim TV**.

You'll get two things:

- A bearer token (long random string — keep it secret).
- A `claude_desktop_config.json` snippet.

## 4. Wire Claude Desktop

Follow [claude-desktop.md](claude-desktop.md) — it walks you through
finding the config file, pasting the snippet, and restarting the app.
Two minutes.

When it's done you'll see six `tv.*` tools in Claude's tool list.

## 5. Try it

Ask Claude:

- *"What's on my TV right now?"* — hits `tv.observe`.
- *"Turn the volume down three clicks."* — hits `tv.send_key`.
- *"Play Scrubs season 2 episode 5."* — hits `tv.play_title`.
- *"I left the bedroom TV on — turn it off."* — hits `tv.send_key POWER`.

If a title doesn't come up right, add a `year`:
*"Play Captain America: The First Avenger, year 2011"* disambiguates
between the 2011 movie and Civil War (2016).

## It's not working?

See [troubleshooting.md](troubleshooting.md). If that doesn't help,
[open an issue](https://github.com/fizzious1/TVWizard-mcp/issues/new/choose)
— include the relay `/health` response (visit `tv.djwizard.ai/health`)
and anything Claude says when the tool fails.
