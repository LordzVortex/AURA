<p align="center">
  <img src="media/banner.png" alt="AURA: your music, the way it should look" width="100%">
</p>

<p align="center">
  <b>A console-style home for your Spotify library, on Mac and iPhone.</b><br>
  Browse your albums like a game library, watch the disc slide out, and make the whole screen yours.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple" alt="macOS 14+">
  <img src="https://img.shields.io/badge/iPhone-coming%20soon-black?logo=apple" alt="iPhone: coming soon">
  <img src="https://img.shields.io/github/v/release/LordzVortex/AURA?label=download&color=3b82f6" alt="Latest release">
  <img src="https://img.shields.io/badge/price-free-22c55e" alt="Free">
</p>

<p align="center">
  <a href="https://github.com/LordzVortex/AURA/releases/latest"><b>⬇ Download for Mac</b></a> ·
  <a href="#connect-spotify">Connect Spotify</a> ·
  <a href="#features">Features</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center"><img src="media/demo-metro.gif" alt="AURA's Metro look: the disc slides out and plays" width="80%"></p>

---

## Why AURA

Music apps look like spreadsheets. AURA makes your library feel like something you can *hold*:
big covers that glide past, songs that open like a game menu, a CD that spins out when you press
play, and a background that moves with whatever you're listening to. It sits on top of the
Spotify app you already use, so your library, playlists and Premium all stay where they are.

## Features

### Two looks, one library

<table>
<tr>
<td width="50%"><img src="media/classic.png" alt="Classic look"><br><b>Classic</b>: covers glide in a carousel (or stack), with a soft light field and a CRT finish.</td>
<td width="50%"><img src="media/metro-disc.png" alt="Metro look with the disc out"><br><b>Metro</b>: a halftone night city, a stack of records, and a disc that slides out to play.</td>
</tr>
<tr>
<td><img src="media/classic-songs.png" alt="Song list"><br><b>Songs like a game menu</b>: open an album, pick a song, play. The bar follows along.</td>
<td><img src="media/playlists.png" alt="Playlists"><br><b>Albums and playlists</b>, Liked Songs included, sorted by what you played last.</td>
</tr>
</table>

### Make it yours

<table>
<tr>
<td width="50%"><img src="media/backgrounds.png" alt="Backgrounds settings"><br><b>Your own backgrounds</b>: images, GIFs and looping videos, with dim and blur.</td>
<td width="50%"><img src="media/edit-layout.png" alt="Edit layout"><br><b>Move and resize the controls</b>, with smart guides. Saved separately for each look.</td>
</tr>
<tr>
<td><img src="media/appearance.png" alt="Appearance settings"><br><b>Tune the feel</b>: motion style, idle Now Playing screen, play bar transparency and more.</td>
<td><img src="media/search.png" alt="Search"><br><b>Search everything</b>: your library and Spotify, as you type.</td>
</tr>
</table>

### Your listening, counted

<table>
<tr>
<td width="33%"><img src="media/stats.png" alt="Listening time"></td>
<td width="33%"><img src="media/top-artist.png" alt="Top artist"></td>
<td width="33%"><img src="media/top-songs.png" alt="Top songs"></td>
</tr>
</table>

Listening time, your top artists and songs, and when you listen most. The counting happens on your Mac.

### And more

- **Instant controls.** Play, pause and skip respond straight away, even before Spotify confirms.
- **Keyboard, mouse, trackpad or a PS5 / MFi controller**, with on-screen prompts that match.
- **Now Playing screen** after a minute of quiet (or ⌘N).
- **Equalizer** for the Spotify app on your Mac (bass, mids, treble).
- **Interface sounds**, or bring your own sound pack.
- **iPhone app**: a touch-first landscape version with the same backgrounds *(TestFlight coming)*.

## Download and install

1. Download **AURA.dmg** from the [latest release](https://github.com/LordzVortex/AURA/releases/latest).
2. Open it and drag **AURA** into **Applications**.
3. Open AURA from Applications. The first time, macOS says it can't check AURA for malicious
   software. That's expected: AURA is a free app from an independent developer and isn't
   notarised by Apple yet. Click **Done** (not *Move to Bin*).
4. Open **System Settings → Privacy & Security**, scroll down to **Security**, and click
   **Open Anyway** next to the message about AURA. Confirm with your password or Touch ID.
   The button appears for about an hour after you try to open the app; if it's gone, open
   AURA once more.
5. Click **Open**. You only do this once: from then on AURA opens normally.

<details>
<summary>Check the download is genuine (optional)</summary>

Each release lists the SHA-256 of `AURA.dmg`. In Terminal:

```bash
shasum -a 256 ~/Downloads/AURA.dmg
```

The result should match the one on the release page. Only allow AURA from **this page's
releases**: never open a copy someone sent you or posted elsewhere.
</details>

**Requirements:** macOS 14 Sonoma or later, the Spotify app, and
**Spotify Premium** (Spotify only lets Premium accounts be controlled by other apps).

## Connect Spotify

Spotify only lets apps sign in once they're registered, so AURA uses **your own free Spotify
developer app**. It takes about 3 minutes, once:

1. Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and log in.
2. **Create app** → name it *AURA* → add the Redirect URI `com.aura.mac://callback` → tick **Web API** → **Save**.
3. Copy the app's **Client ID** (not the secret: AURA never needs it).
4. In AURA, open **Settings → Spotify**, paste the Client ID and click **Connect**.

## Privacy

- AURA has **no servers, no accounts and no analytics**.
- Your Spotify sign-in stays in your Mac's **Keychain**.
- Listening stats are counted and stored **on your Mac**.
- Album art and names come from Spotify and are shown, never sold or shared.

## FAQ

**Is AURA open source?**
No. AURA is free to use but closed source: the app is yours to enjoy, the code stays private.

**Is AURA made by Spotify?**
No. AURA is an independent app that works with your Spotify account. It isn't affiliated with or
endorsed by Spotify.

**Does AURA play the music itself?**
No. Spotify plays it. AURA shows your library and controls the Spotify app on your Mac, or any
Spotify Connect device.

**Why does macOS warn me the first time I open it?**
AURA isn't notarised by Apple yet (that needs a paid developer membership), so macOS can't
vouch for it automatically. The one-time **Open Anyway** step under
[Download and install](#download-and-install) tells your Mac you trust this app.

**Windows or Android?**
Not at the moment.

**Found a bug or have an idea?**
[Open an issue](https://github.com/LordzVortex/AURA/issues). Screenshots help.

## License

© 2026 LordzVortex. All rights reserved. AURA is proprietary software, free for personal use under its
[licence](LICENSE.md). Redistribution, modification or resale isn't permitted.

Spotify is a trademark of Spotify AB. Album artwork shown belongs to its respective owners.

<p align="center"><sub>Made with Swift and Metal.</sub></p>
