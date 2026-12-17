# RaySnip releases

Installers for **RaySnip**, a screenshot and annotation tool for Windows that
saves the screenshot and your markings together as one image.

This repository holds releases only. There is no source code here.

## What it does

Press **Print Screen**, drag over part of the screen, and mark it up:

- **Draw:** pen, line, arrow, rectangle, marker (highlighter) and text, in
  any colour; the mouse wheel changes the size.
- **Hide:** pixelate a password, an email or a face before you share.
- **Fix:** drag a mark to a better spot, `Delete` it, double-click text to
  change it; `Ctrl+Z` and `Ctrl+Y` undo and redo.
- **Resize:** drag the squares on the edge of the selection.
- **Keep it:** save as PNG (`Enter`), copy (`Ctrl+C`) or print (`Ctrl+P`).
  The screenshot and your marks are saved together as one image.

RaySnip remembers your last colour and size, and lives in the notification
area until you quit it.

## Install

1. Open the [latest release](https://github.com/bossshhh/raysnip-releases/releases/latest).
2. Download `RaySnip-setup-<version>.exe` and run it.

It installs for your Windows user only (no administrator password) and can
be removed in **Settings > Apps**. The installer asks whether RaySnip should
start when you sign in (ticked, so Print Screen always works); you can change
that later in the tray menu.

A purple icon appears in the notification area (it may be under the `^`
arrow). Press **Print Screen** to take a screenshot.

## Windows may warn you

RaySnip is not code-signed yet. A code-signing certificate is a paid ID card
for programs, and until RaySnip has one, Windows and your browser don't know
who made it, so they play it safe:

- **Your browser** may say the file "isn't commonly downloaded". In Edge,
  click **...** next to the download, then **Keep** (and **Keep anyway**). In
  Chrome, click **Keep**.
- **Windows** may show a blue "Windows protected your PC" screen. Click
  **More info**, then **Run anyway**. You only see this once.
- **Smart App Control** (on some Windows 11 PCs) blocks programs that
  aren't signed and has no "Run anyway" button, so RaySnip can't be
  installed there yet. Turning Smart App Control off just for RaySnip isn't
  worth it; this goes away once RaySnip is signed.

The warning is about the missing signature, not about anything found in the
file. If you want to be sure your download is the real one, compare it with
the SHA-256 shown next to the file on the release page: in PowerShell, run
`Get-FileHash .\RaySnip-setup-<version>.exe` and check the two match.

## Updates

Once installed, RaySnip checks this repository for new versions by itself,
shortly after it starts and then once a day, and offers them in its tray
menu. Nothing installs until you click; then it installs and starts again by
itself. **Check for updates** in the tray menu checks right away.

Every installer here comes with a `.minisig` file: a signature made with the
RaySnip release key, which never leaves the developer's computer. RaySnip
refuses any update that isn't signed with that key, so an installer uploaded
here by anyone else would never be installed.

## Licence

RaySnip is copyright (c) 2026 bossshhh, all rights reserved. You may install
and use it on your own computers, but not unpack, change or redistribute the
installer. It includes third-party software under its own licences; see
the `licenses` folder inside the installed app.
