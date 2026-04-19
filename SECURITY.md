# Security Policy

## Reporting a vulnerability

**Please email `security@djwizard.ai`.** Do not open a public issue for
security reports — we want to give affected users time to update before
details are disclosed.

Include:

- A description of the issue and the component affected (relay, bridge
  APK, or the claim UX).
- Steps to reproduce, with any proof-of-concept you can share.
- Your GPG key fingerprint if you'd like to encrypt follow-up.

We respond within **3 business days**. If you haven't heard from us,
please re-send — the inbox is not ignored, but spam filters are imperfect.

## Scope

In scope:

- `tv.djwizard.ai` — the hosted relay service.
- The bridge APK published as release artifacts here.
- The pairing / claim flow (`/pair/init`, `/pair/claim`, `/claim.html`).
- MCP authentication and tool authorization.

Out of scope (report to the upstream project instead):

- TMDB and JustWatch — we call these services, we don't own them.
- Claude Desktop, Claude Code, and claude.ai — report to Anthropic.
- Android / Android TV itself — report to Google.

## Disclosure timeline

- **Day 0:** report received.
- **Day 1–3:** triage + acknowledgement.
- **Day 4–30:** investigation + patch development.
- **Day 30–90:** patch deployed, release cut, affected users notified.
- **Day 90:** public disclosure, unless we've agreed a different timeline
  with the reporter.

## Bug bounty

We don't run a paid bounty program yet. Credit + a public thank-you in
the affected release's notes is what we can offer today.

## Known design trade-offs

These aren't bugs — they're documented decisions:

- **One bearer token per paired TV.** Loss of the token = loss of control
  over that TV until you revoke it (`DELETE /pair`) and re-pair.
- **Relay terminates TLS and sees request metadata.** Command *content*
  is not logged; HTTP-access-log metadata (path, status, response time,
  IP) is retained up to 14 days.
- **Bridge holds the token in `EncryptedSharedPreferences`.** This
  survives `adb install -r` but *not* `adb pm clear`.
