# RaySnip releases

Installers for **RaySnip**, a screenshot and annotation tool for Windows that
saves the screenshot and your markings together as one image.

This repository holds releases only. There is no source code here.

## Install

1. Open the [latest release](https://github.com/bossshhh/raysnip-releases/releases/latest).
2. Download `RaySnip-setup-<version>.exe` and run it.

It installs for your Windows user only (no administrator password) and can
be removed in **Settings > Apps**. The installer is not code-signed yet, so
Windows may say "Windows protected your PC": click **More info**, then
**Run anyway**.

A purple icon appears in the notification area (it may be under the `^`
arrow). Press **Print Screen** to take a screenshot.

## Updates

Once installed, RaySnip checks this repository for new versions by itself
and offers them in its tray menu. Nothing installs until you click.

Every installer here comes with a `.minisig` file: a signature made with the
RaySnip release key, which never leaves the developer's computer. RaySnip
refuses any update that isn't signed with that key, so an installer uploaded
here by anyone else would never be installed.

## Licence

RaySnip is copyright (c) 2026 bossshhh, all rights reserved. You may install
and use it on your own computers, but not unpack, change or redistribute the
installer. It includes third-party software under its own licences; see
the `licenses` folder inside the installed app.
