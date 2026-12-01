# Vela

Vela is a keyboard-first launcher for Windows. Press a hotkey, type what you want, press Enter.

**[Download the latest version](https://github.com/ravenflake/vela-releases/releases/latest)** · Windows 11, 64-bit
(x64) · free during the beta · **[Read the manual](https://vela.ferrate.app/manual)**

![The Vela launcher: one search bar for apps, commands, files and AI](screenshots/launcher-root.png)

| | |
|---|---|
| ![Clipboard History with a pinned color and its details](screenshots/clipboard-history.png) | ![Quick AI answering a PowerShell question](screenshots/quick-ai.png) |
| **Clipboard History**: everything you copy, a keystroke away | **Quick AI**: type a question and press Tab |
| ![Snippets with a date placeholder](screenshots/snippets.png) | ![Settings, General page](screenshots/settings.png) |
| **Snippets** expand as you type | **Settings**: search finds every setting |

## Install

1. On the [latest release](https://github.com/ravenflake/vela-releases/releases/latest), under **Assets**, download
   `Vela-Setup-<version>-x64.exe` (about 150 MB). The `.blockmap` and `latest.yml` files are for updates; you don't
   need them.
2. If Edge says the file isn't commonly downloaded, point at the download, choose **⋯** → **Keep**, then
   **Show more** → **Keep anyway**. New releases are downloaded by few people at first, so Edge doesn't know them yet.
3. Run it. It isn't code-signed yet, so Windows SmartScreen may say "Windows protected your PC" and show "Unknown
   publisher". Choose **More info** → **Run anyway**.
4. Vela installs for your Windows user only, into `%LOCALAPPDATA%\Programs\Vela`, and needs no administrator rights.

If Smart App Control is on, Windows blocks unsigned apps without offering Run anyway, so Vela can't run on that PC
until it's code-signed.

**Check your download (optional).** Each release ends its notes with the installer's SHA-256. To compare, run this
in PowerShell (change `~\Downloads` if you saved it somewhere else):

```powershell
Get-FileHash ~\Downloads\Vela-Setup-*-x64.exe
```

The `Hash` it prints must match the release's SHA-256. If it doesn't, delete the file and download it again.

## Learn Vela

The [Vela Manual](https://vela.ferrate.app/manual) has a page for every feature, with its keys and settings, and a
search. Good places to start:

- [Quickstart](https://vela.ferrate.app/manual/quickstart): the moves you'll use every day, in ten minutes
- [The Search Bar](https://vela.ferrate.app/manual/search-bar) and [Keyboard Shortcuts](https://vela.ferrate.app/manual/keyboard-shortcuts)
- [Clipboard History](https://vela.ferrate.app/manual/clipboard-history), [Snippets](https://vela.ferrate.app/manual/snippets),
  [Notes](https://vela.ferrate.app/manual/notes) and [Window Management](https://vela.ferrate.app/manual/window-management)
- [Quick AI](https://vela.ferrate.app/manual/quick-ai), [AI Chat](https://vela.ferrate.app/manual/ai-chat) and
  [Vela AI and Credits](https://vela.ferrate.app/manual/vela-ai)
- [Your Data](https://vela.ferrate.app/manual/your-data), [Privacy](https://vela.ferrate.app/manual/privacy) and
  [Install, Update and Uninstall](https://vela.ferrate.app/manual/install-and-update)

In Vela, type "manual", or press Ctrl+K in Settings and choose **Open Manual** to read about the page you're on.

## The beta

Vela 0.9 is a beta. Vela Pro isn't for sale yet, and while Vela is in beta its Pro features are free to try. They
carry a small PRO mark: Vela AI, Screen Awareness, AI tools and your own keys. Settings → Beta shows what the beta
includes and your Vela AI credits.

## Help and feedback

- **Send Feedback** in the launcher opens a new issue on GitHub. Issues are public, so don't include personal data,
  keys or clipboard contents.
- **Security problems:** report them privately, not in a public issue. See [SECURITY.md](SECURITY.md).
- **Support and privacy questions:** contact@ferrate.app.
- **What's new:** the [changelog](https://vela.ferrate.app/changelog) and the
  [release notes](https://github.com/ravenflake/vela-releases/releases).

## Terms and privacy

By installing or using Vela you accept the [Terms of Use](TERMS.md). The [Privacy Policy](PRIVACY.md) explains what
Vela and Vela AI send and keep. You must be 18 or older to use Vela.

Vela is published by Ferrate. © 2026 Ferrate. All rights reserved.
