# Muse Boot: A 10-Second Mascot That Says Hello Before Muse Opens

A native macOS boot animation for Muse. When you log in — or every time you open Muse — a little cream-colored mascot pops up in its own window, says "Hello, I'm Muse.", and fades away as Muse itself takes focus.

No browser. No QuickTime. No external player. Just a small standalone app that plays a video and hands off to Muse.

> 中文版：[muse-boot-zh](https://github.com/MuchanAI/muse-boot-zh)

## What it looks like

- A borderless window, 16:9, up to 1280×720, centered on the screen you are on, black background.
- The mascot animation (`media/muse-boot.mp4`, 10 seconds) with a warm voice greeting baked in.
- Press `Esc`, `Command+.`, or the "Skip · Esc" button to skip immediately. `Command+Q` quits the launcher.
- While the animation plays, Muse launches in the background. If Muse is slow, the video pauses near the end and waits, then fades out (0.95s) and hands keyboard focus to Muse.

## Requirements

- Apple Silicon Mac, macOS 13 or later.
- Xcode Command Line Tools (`swiftc` must exist — run `xcode-select --install` if it does not).
- The Muse desktop client installed (`/Applications/Muse.app`, bundle identifier `com.meta.endo`).

## Build

```sh
./scripts/build-macos.sh
```

Output: `build/macos/Muse Boot.app`. Double-click it to run it standalone.

No terminal? Double-click `scripts/build-macos.command` instead — it runs the same build in Terminal for you.

Copy the built app to your Applications folder:

```sh
cp -R "build/macos/Muse Boot.app" ~/Applications/
```

## Wire it up (run on login and on every Muse launch)

**On login** — create `~/Library/LaunchAgents/com.museboot.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.museboot</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/bin/open</string>
    <string>-a</string>
    <string>/Users/YOURNAME/Applications/Muse Boot.app</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
  <key>LimitLoadToSessionType</key>
  <array>
    <string>Aqua</string>
  </array>
</dict>
</plist>
```

Then load it once (it also plays the animation immediately as proof):

```sh
launchctl load ~/Library/LaunchAgents/com.museboot.plist
```

**On every Muse launch** — watch for Muse starting and open the launcher. A minimal watcher (`watch-muse.sh`):

```sh
#!/bin/sh
APP="$HOME/Applications/Muse Boot.app"
muse_running() { pgrep -xq "Muse" || pgrep -fq "Muse\.app"; }
if muse_running; then prev="on"; else prev="off"; fi
while true; do
  if muse_running; then cur="on"; else cur="off"; fi
  if [ "$cur" = "on" ] && [ "$prev" != "on" ]; then
    /usr/bin/open -a "$APP" >/dev/null 2>&1 &
  fi
  prev="$cur"
  sleep 2
done
```

Run it from a `LaunchAgent` with `KeepAlive` so it survives reboots.

## Customize

- **Swap the video**: replace `media/muse-boot.mp4` with any ~10 second mp4 (with an audio track) and rebuild. The video is bundled inside the app.
- **Change the voice**: the greeting is baked into the video's audio track. Re-render your video with whatever voice you like and replace the file.
- **Target another app**: in `src/macos/main.swift`, change `targetID` to that app's bundle identifier, and adjust the hold point (8.5s) if your video is longer or shorter than 10 seconds.
- **Skip the wait**: if your target app launches fast, lower the hold time or remove it.

## How it works

`src/macos/main.swift` is a small Swift AppKit + AVFoundation app (no dependencies):

- `MovieWindow` — a borderless floating window with Esc-to-skip.
- `Launcher` — plays the bundled video via `AVPlayer`, launches the target app with `NSWorkspace` in the background, holds the video near the end if the target is not ready yet, then fades out and activates the target.
- `PlaybackProgressWatchdog` — skips the animation if the media pipeline stalls.
- `icon.swift` — draws the 🪭 fan icon at build time.
- The app is ad-hoc signed (`codesign --sign -`). On first launch, macOS may ask — right-click the app and choose Open.

## Credits

Based on [dragon-codex-boot](https://github.com/yushua0808-cpu/dragon-codex-boot) (MIT) — the same standalone-launcher idea, rebuilt for Muse with a new mascot, a new voice, and a 10-second video. See `LICENSE` (MIT).

## License

MIT. See [LICENSE](LICENSE).
