# Install the TVWizard Bridge on your TV

The bridge is a small Android app that runs on your TV and receives
commands from the relay. It connects outbound over a WebSocket — no
open ports on your TV, no router config.

## Download

Latest APK:
[github.com/fizzious1/TVWizard-mcp/releases/latest](https://github.com/fizzious1/TVWizard-mcp/releases/latest)

Verify the SHA-256 printed in the release notes if you want to be
thorough.

## Option A — sideload from the TV itself

1. In your TV's settings, allow installing apps from your browser /
   file manager:
   - Android TV / Google TV: *Settings → Apps → Special app access →
     Install unknown apps*. The exact wording varies by manufacturer.
   - Allow your browser (or whatever you'll use to download the APK).
2. Open a browser on the TV, visit the release page above, download the
   `.apk`.
3. Open it from the **Downloads** app or your file manager. Tap
   **Install**.
4. Launch **TVWizard Bridge** from the home screen.

> **This is a debug-signed APK.** That's why your TV warns "unknown
> source." A Play Store / F-Droid release with a normal signing key is
> on the roadmap — until then, sideload is the path.

## Option B — adb install (faster, needs a computer on the same Wi-Fi)

1. Enable developer options on your TV. Usually: *Settings → Device →
   About → Build* → tap 7 times.
2. Enable *Network debugging* in the new Developer options menu.
3. On your laptop, install `adb` if you don't have it (`brew install
   android-platform-tools` on macOS).
4. Find the TV's IP address (Settings → Network) — say it's
   `192.168.1.144`.
5. From the laptop:
   ```bash
   adb connect 192.168.1.144:5555
   # First time: accept the pairing prompt on the TV
   adb -s 192.168.1.144:5555 install -r tvwizard-bridge-v0.3.0-debug.apk
   ```
6. Launch **TVWizard Bridge** from the TV's home screen.

## Permissions the bridge will ask for

| Permission | Why |
|---|---|
| **Accessibility** | Required for `tv.observe` to read the screen state. The app will post a one-time setup notification on the TV the first time Claude calls `tv.observe` — tap it and enable the service in Settings → Accessibility. |
| **Internet** | Outbound WebSocket to `wss://tv.djwizard.ai/bridge`. |
| **Query all packages** | Required for `tv.list_apps` to enumerate every installed app. |

## Updating

When a new bridge release comes out, `adb install -r <apk>` replaces
the old APK without wiping your pairing — your bearer token lives in
`EncryptedSharedPreferences` and survives reinstall.

`adb shell pm clear <package>` wipes the token and forces re-pair.
Don't run that unless you mean it.

## Uninstalling

`Settings → Apps → TVWizard Bridge → Uninstall`, or
`adb uninstall <package>` from a laptop.

Uninstalling does **not** revoke your token server-side. To fully
disconnect a TV from your account, call `DELETE /pair` with your
bearer token, or wait 30 days — unused pairings expire automatically.
