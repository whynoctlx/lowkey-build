# Lowkey

> A quiet, native desktop player for Spotify Premium.

**[Website and live demo](https://lowkey.ctlx.app)** · **[Download the latest release](https://github.com/whynoctlx/lowkey-build/releases/latest)** · **[Changelogs](changelogs)**

Lowkey is a new face for Spotify, not a new Spotify. Your account, your library and Spotify's own playback stay exactly as they are. Lowkey only changes the window you look at.

I've been a Premium user for about three years. I built Lowkey because I wanted everyday listening to feel calmer, faster and more native.

---

## What's in it

- **Native, not a website in a window.** System font, native title bar, macOS vibrancy, platform scrollbars. Everything is clickable.
- **Light.** Rust and Tauri instead of Electron. It opens instantly from local cache and uses nothing while paused or hidden.
- **Just your music.** Library, search, playlists, albums, artists and a Home without promos, where you pick the shelves.
- **Its own queue.** See what plays next, drag songs to reorder them or drop them in, **Play next** and **Add to queue** from any song. The queue comes back after you quit.
- **True Shuffle and Autoplay.** Every song once before any repeats, one artist's songs kept apart. When the queue runs out, songs Spotify picks keep playing.
- **History.** Every song you listened to, newest first. It stays on your computer.
- **Spotify Connect.** Lowkey shows up as a device, and its queue stays in sync when your phone changes the song.
- **Shared links.** Copy link gives a short link that opens the song in Spotify for anyone. Put `lowkey.ctlx.app/?` before a Spotify link and it opens in Lowkey (off by default, Settings › Extras › Open in Lowkey).
- **No waiting.** Lowkey loads a playlist, album or artist the moment you point at it, so it's already there when you click.
- **Every card visible.** Home, search and artist pages show every album, playlist and artist, rearranged to fit the window, and glide into place when you resize.
- **Your sidebar, your order.** Drag rows to reorder or pin them, Spotify folders included. Drag songs onto a playlist to add them.
- **Ignore an artist.** Their songs dim in every list and are skipped when they come up, optionally the songs they feature on too.
- **Visualizer.** The playing cover as a disc riding the music, and a playing marker that moves with it.
- **Keyboard shortcuts.** Play, seek, skip, volume and more, each one yours to change.
- **Yours to tune.** Light and dark themes (Catppuccin among them), accent colour, transparency, colour tint, density, UI scale, motion, a floating or docked player.

---

## Free, non-commercial, forever

Lowkey is free for everyone and always will be. No subscription, no paid features, no ads.

It **requires your own Spotify Premium** and never works around Spotify's subscription. Playback runs through Soloist, Spotify's official player, so every stream counts as usual.

---

## Streams only, never downloads

Lowkey is a remote control for Spotify's own playback. Music is streamed and played only by Soloist, Spotify's official player, with your Premium account, so every play is a normal Spotify stream that counts for the artist.

Lowkey never touches the audio. It has no download, recording, export or offline feature, does not access or decrypt audio, and does not work without Premium. It never will, and contributions or requests that would add any of this are not accepted.

---

## Private by design

- **No analytics, no tracking.** No telemetry, no crash reporter, no ads. Lowkey records nothing about how you use it. Spotify sees what you play, as with any Spotify player.
- **No Lowkey account, no Lowkey server.** The app talks to Spotify directly.
- **Your sign-in stays on your computer.** Your Spotify session and Soloist key are stored encrypted (ChaCha20-Poly1305) with a key tied to your computer. Settings, queue and history stay on your computer too.
- **One other request: updates.** Lowkey checks GitHub for a newer release and its release notes, and sends nothing about you or your music.
- **Shared links are counted, not tracked.** The website adds one to a single total each time a Lowkey link is opened, and keeps nothing about what was shared.

Full details: [Privacy policy](https://lowkey.ctlx.app/privacy.md) · [Terms of use](https://lowkey.ctlx.app/terms.md)

---

## Requirements

- Spotify **Premium**
- Your own **Soloist API key** (the first run walks you through it)
- **macOS 14.2+** on Apple Silicon. Windows builds are paused for now and will be back in a later release.

Lowkey downloads Soloist from Spotify's servers on first run. It is never bundled.

## Install

1. Download the `.dmg` from the [latest release](https://github.com/whynoctlx/lowkey-build/releases/latest), open it and drag Lowkey to Applications.
2. Lowkey isn't notarized by Apple, so the first launch is blocked. Open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Lowkey. You do this once.
3. Sign in with a short code at spotify.com/pair and add your Soloist key. From then on Lowkey updates itself.

Because builds are ad-hoc signed, macOS may ask you to grant audio capture (for the live visualizer) or local network access again after an update.

---

## Limitations

These come from Soloist or Spotify, not from Lowkey.

- **Offline downloads:** not supported, by design (see above).
- **Intel Macs:** Soloist runs only on Apple Silicon.
- **Mac App Store:** window vibrancy uses a private macOS API.

---

## Disclaimer

Lowkey is an unofficial, independent project, not affiliated with, endorsed by or sponsored by Spotify AB. Spotify is a trademark of Spotify AB.

It signs in with Spotify's desktop client ID and reads some undocumented Spotify endpoints. These may change, stop working or be restricted at any time and may not comply with Spotify's terms. Use at your own risk.
