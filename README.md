<p align="center">
  <img src="assets/fruity-prime-intro.png" width="100%" alt="Fruity Prime">
</p>

<p align="center">
  <a href="https://github.com/liveteklol/Fruity-Prime/releases/latest"><img src="https://img.shields.io/github/v/release/liveteklol/Fruity-Prime?label=download&style=for-the-badge&labelColor=111111&color=E8357D" alt="Download"></a>
  <a href="https://github.com/liveteklol/Fruity-Prime/releases/latest"><img src="https://img.shields.io/badge/Windows%20·%20Linux%20·%20macOS%20·%20Android-111111?style=for-the-badge" alt="Platforms"></a>
  <a href="https://ko-fi.com/livetek"><img src="https://img.shields.io/badge/Ko--fi-Livetek-111111?style=for-the-badge&logo=ko-fi&logoColor=white&color=FF5E5B" alt="Ko-fi Livetek"></a>
  <a href="https://ko-fi.com/zection"><img src="https://img.shields.io/badge/Ko--fi-Zection6V-111111?style=for-the-badge&logo=ko-fi&logoColor=white&color=FF5E5B" alt="Ko-fi Zection6V"></a>
</p>

<h3 align="center">Metroid Prime Hunters, on PC and Android. 8 players online, 240+ FPS, ultrawide.</h3>

<p align="center">
  <img src="assets/readme/reel.webp" width="720" alt="Fruity Prime gameplay">
</p>

> Bring your own *Metroid Prime Hunters* dump (any region, any revision). No Nintendo data ships here or is downloaded.

## ⚡ In 30 seconds

1. **[Download](https://github.com/liveteklol/Fruity-Prime/releases/latest)** and unzip.
2. Run `FruityPrime.exe` (Linux: `bin/FruityPrime`, macOS: **Fruity Prime.app**, Android: the `.apk`).
3. **Game files** → pick your `.nds`. Done.

## 🎯 Features

<table>
<tr>
<td width="50%"><img src="assets/readme/four-players.jpg" width="100%"><br><b>Online, lag-free, up to 8 players</b><br>Dedicated servers in Europe, US and Japan. Pick one and play, nothing to open on your router.</td>
<td width="50%"><img src="assets/readme/snipe-70m.jpg" width="100%"><br><b>Mouse aim, 240+ FPS, ultrawide</b><br>Keyboard & mouse or gamepad, any resolution, no DS cap.</td>
</tr>
<tr>
<td><img src="assets/readme/q3dm6.jpg" width="100%"><br><b>Custom maps</b><br>Drop a <code>.fpmap</code> (or a Quake 3 <code>.pk3</code>) in <code>maps/</code>. Lobbies download missing maps for you.</td>
<td><img src="assets/readme/triple-kill.jpg" width="100%"><br><b>All 12 modes + bots</b><br>Battle, Survival, Capture, Bounty, Defender, Nodes, Prime Hunter, teams. 0–7 bots offline.</td>
</tr>
<tr>
<td><img src="assets/readme/studio-result.jpg" width="100%"><br><b>Demos, clips & Fruity Studio</b><br>Every match recorded. <kbd>F10</kbd> clips the last seconds; replay from any player or a free camera, export to MP4.</td>
<td><img src="assets/readme/ctf-snipe.jpg" width="100%"><br><b>Ranked & more</b><br>Stars and leaderboard, story mode, cel shading, modern HUD, suit colours, hunter swap between lives, auto-update.</td>
</tr>
</table>

## 🌐 Play with people

| | |
|---|---|
| **Join** | **Join → Find a server** |
| **Host** | **Host → Online**: a public machine runs it, you just join |
| **Solo** | **Host → Local**, up to 7 bots |

Everyone needs the same version; the launcher tells you when there is a new one.

<details>
<summary><b>Linux libraries</b></summary>

```
sudo apt install libglfw3 libopenal1 libcurl4 libarchive13 libfreetype6 libicu-dev libx11-6 libgl1 libegl1 libxkbcommon0 libfontconfig1
```
`ldd bin/FruityPrime | grep "not found"` shows anything still missing. A crash after the menu: open an issue with the terminal output and `glxinfo -B`.
</details>

<details>
<summary><b>macOS</b></summary>

`osx-arm64` (Apple Silicon) or `osx-x64` (Intel). Settings and game files live in `~/Library/Application Support/Fruity Prime/`.
</details>

## ❤️ Credits

A fork of [MphRead](https://github.com/NoneGiven/MphRead) by **NoneGiven**: the renderer, format parsers and the recreation of the game are theirs, built on work by dsgraph, [chmcl95](https://gitlab.com/ch-mcl/metroid-prime-hunters-file-document), [McKay42](https://github.com/McKay42), [Barubary](https://github.com/Barubary/dsdecmp), [loveemu](https://github.com/loveemu/loveemu-lab), Gericom, [CharlesVanEeckhout](https://github.com/CharlesVanEeckhout/actimagine), [CyberBotX](https://github.com/CyberBotX/NCSF) and [hackyourlife](https://github.com/hackyourlife/mph-viewer). `FruityPrime -credits` lists everyone.

**[Zection6V](https://ko-fi.com/zection)** contributes to this fork.

Enjoying it? Support **[Livetek](https://ko-fi.com/livetek)** and **[Zection6V](https://ko-fi.com/zection)** on Ko-fi ☕

<sub>Metroid Prime Hunters is Nintendo's. Fan project, not affiliated with or endorsed by Nintendo. No game data included.</sub>
