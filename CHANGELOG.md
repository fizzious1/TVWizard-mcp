# Changelog

All notable user-visible changes to TVWizard. Versions follow the relay
service's release tags — the bridge APK ships alongside each relay release.

## v0.3.0 — 2026-04-19

First fully public release. Six MCP tools live end-to-end; pair + claim
flow usable without a CLI.

### New

- **`tv.play_title`** — resolves a natural-language title like "Scrubs
  season 2 episode 5" to a country-appropriate provider deep link via
  TMDB + JustWatch, with a 60-day cache. Optional `year` argument for
  disambiguating reboots / making-ofs ("Captain America: The First
  Avenger, year 2011" vs Civil War; "Stranger Things, year 2016" vs the
  2026 making-of).
- **`tv.observe`** — reads back the TV screen: foreground package,
  focused element, and up to 50 visible clickable nodes. Posts an
  `accessibility_not_granted` setup notification on the TV the first
  time the permission is missing.
- **Public claim UX** at [tv.djwizard.ai/claim.html](https://tv.djwizard.ai/claim.html) —
  type the 6-digit code from your TV, get the bearer token + a ready-to-
  paste `claude_desktop_config.json` snippet.
- **11 streaming providers** — Netflix, Disney+ (with MEA regional
  override for IL/SA/AE/…), Prime Video, Max, Hulu, Apple TV+,
  Paramount+, Peacock, fuboTV, YouTube, Stremio (virtual, IMDB-keyed).
- **Status page** at [stats.uptimerobot.com](https://stats.uptimerobot.com/mAVl6cvq4w).
  Brand-preserving redirect at `tv.djwizard.ai/status`.
- **Privacy policy** + **Terms of service** at `/privacy.html` + `/terms.html`.

### Changed

- JustWatch client migrated from REST to GraphQL (more stable, better
  regional coverage).
- Disney+ automatically picks the MEA package (`com.disneyplus.mea`) in
  MEA countries — fixes a class of `launch_app` failures where the
  global package wasn't installed.

### Hardened

- Rate limiting per IP on `/pair/init` and `/waitlist`.
- `DELETE /pair` — revoke your own pairing server-side.
- Prometheus-compatible `/metrics` for uptime + per-tool counters.

---

## v0.2.0 — 2026-04-18

Private alpha. Proven live on a Xiaomi Mi Box 4 in Israel.

- Relay went live at `tv.djwizard.ai`.
- Four MCP tools: `tv.list_devices`, `tv.send_key`, `tv.launch_app`,
  `tv.list_apps`.
- Bridge APK v0.2 (not publicly distributed).
