# Ignis

Ignis is a Windows desktop studio for turning music and artwork into
audio-reactive videos, organizing tracks and albums, and preparing releases.

## Download

Get the Windows x64 installer and its SHA-256 checksum from
[official releases](https://github.com/hangry-labs/Ignis/releases).

Setup installs Ignis for your Windows account and adds a Start menu entry.
Keep the optional FFmpeg task selected to enable audio import and MP4 export
with a verified download during setup. You can also use a compatible FFmpeg
installation on `PATH`. GPU effects and video rendering require a GPU and
driver that support Godot's Forward+ renderer.

The version and refresh icon in the bottom-right corner let you check for
updates. Ignis checks GitHub when the installed app opens, and downloads an
installer only when you choose to install an available version.

## What you can do

- Import music and artwork and organize them into tracks and albums.
- Animate scenes with GPU particles, masks, vortices and Pulsar lighting.
- Drive effects from bass, mids, treble or beats and preview them against the
  music timeline.
- Export individual tracks and album compilations as MP4.
- Master tracks locally and compare versions at a shared playhead. Run
  `tools/setup-mastering.ps1` from the installation directory to install the
  optional mastering tools.
- Optionally connect your own Google OAuth desktop client to work with
  YouTube from Ignis.

Ignis stores projects as portable `.ignis` archives. Your projects remain
in their chosen folders when you uninstall the app.

## Help and license

Report problems through [GitHub Issues](https://github.com/hangry-labs/Ignis/issues).
Include your Ignis version, Windows version and GPU and describe how to
reproduce the problem.

This repository hosts official Windows releases and documentation. Ignis
release binaries are available under the [Apache License 2.0](LICENSE).
See the [copyright notice](NOTICE.txt) and the
[third-party notices](THIRD_PARTY_NOTICES.md).
