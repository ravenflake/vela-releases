# Vela

Vela is a keyboard-first launcher for Windows. Press a hotkey, type what you want, press Enter.

**[Download the latest version](https://github.com/ravenflake/vela-releases/releases/latest)** · Windows 11, 64-bit
(x64) · free during the beta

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

The Welcome window opens on the first start. It shows the hotkey, a short tour and what the beta includes, and lets
you choose a theme, Launch at Login, Clipboard History and usage statistics. To open it again, type "Welcome to
Vela" in the launcher.

## The beta

Vela 0.9 is a beta. Vela Pro isn't for sale yet, and while Vela is in beta its Pro features are free to try. They
carry a small PRO mark: Vela AI, Screen Awareness, AI tools and your own keys. Settings → Beta shows what the beta includes and your
Vela AI credits.

## The launcher

- **Open and close:** Alt+Space. Change the hotkey in Settings → General.
- **Search:** type part of a name. Apps, commands, files, Windows Settings pages and quicklinks all show up, and
  results you pick often move up.
- **Run:** Enter runs the selected result. An app that's already open comes to the front; Ctrl+Enter opens a new
  window instead.
- **Open and Save dialogs:** open Vela over one to send it to a folder: one open in File Explorer, Desktop or
  Downloads, or any folder you type the name of.
- **More actions:** Ctrl+K opens the action panel for the selected result.
- **Quick keys:** hold Alt to see numbers on the rows, and press Alt+1…9 to open one.
- **Back:** Esc goes back one step, then clears the search, then hides the launcher.
- **Ask AI:** type a question and press Tab.
- **Calculate:** type math, a conversion ("20 usd in eur", "5 km in miles") or a time ("12pm in tokyo"). Enter
  copies the answer.
- **Instant answers:** dates ("days until christmas", "what day is 3 march 2027", "week number"), this PC ("battery",
  "disk space", "my wifi", "ip", "ram") and the weather ("weather", "paris weather", "will it rain tomorrow",
  "sunset") answer as you type. With an answer on screen, Tab keeps it instead of asking AI. Only the weather and
  "public ip" use the internet: forecasts come from MET Norway through Ferrate's server, and your public IP address
  from Cloudflare. Set your place and units in Settings → Weather.
- **Tips:** short tips show where they help, such as a hotkey for a command you open often. Press Tab to use one, or
  turn them off in Settings → Launcher → Show Tips. After an update, What's New lists what's worth trying.

To give a command an alias, a hotkey or a place in Favorites, select it and press Ctrl+K.

## Tools

- **Clipboard History** keeps what you copy once you turn it on: text, links, colors, images and files. Pin and
  rename entries, edit text before you paste it (Ctrl+Shift+E), search the text in images, or paste several entries
  one after another. History stays on this PC
  and isn't encrypted. Copies that password managers mark as private are skipped, and so are API keys and tokens
  that Vela recognizes. Other passwords you copy are recorded, so turn recording off when you need to.
- **Snippets** expand as you type their keyword in any app. Create one with "Create Snippet".
- **Quicklinks** open a web page or a folder, with arguments you type in the search bar.
- **Notes** is a small Markdown notepad. Ctrl+N creates a note, Ctrl+P browses them.
- **Search Files** uses Windows Search, or Everything when it's running. Ctrl+P filters by type and date.
- **Window management** moves the front window to halves, thirds, quarters, other displays and more. Assign hotkeys
  in Settings → Shortcuts.
- **Timers and reminders** start from the search bar: type "timer 10 min", "pasta timer 9 min" or "remind me at
  15:00 to call mum" and press Enter. Press the Vela hotkey within 4 seconds to undo it. Times follow Windows' clock
  format, and a time that has already passed today means tomorrow (the card says so). When one ends, Windows shows a
  notification with Snooze. Timers ring with an alarm until you answer and reminders chime once; Settings → Timers
  changes either sound (or turns it off) and how long Snooze waits. "Timers" lists what's running, where you can
  pause, add a minute or cancel, and "Stopwatch" times laps. They keep running when the launcher closes and
  after Vela restarts; one that ended while Vela wasn't running tells you when it ended. Nothing leaves your PC.
- **Script Commands** turn your own scripts into commands. Put them in `%USERPROFILE%\Vela\Scripts`, or choose
  another folder in Settings → Advanced. A script that refreshes itself stops refreshing after you edit it; run it
  once to resume.

## AI

Vela AI runs Claude Haiku 5.5 and Claude Sonnet 5.5, hosted by Ferrate, with nothing to set up and no sign-in. During
the beta, each PC gets 100 credits a week. Credits renew every Monday (00:00 UTC) and unused credits expire. Longer
answers, images and web searches use more.

- **Quick AI:** type a question in the launcher and press Tab.
- **AI Chat:** a window for longer conversations. Type "AI Chat" in the launcher.
- **Attachments:** add photos, PDFs, Word, Excel and PowerPoint files with "+" or Ctrl+U, or drop them in. Claude
  reads every page of a PDF, so a long PDF uses more credits; Vela shows how many before you send.
- **AI Commands:** select text in any app, then run a command such as "Fix Spelling and Grammar".
- **Translate:** translate text you type or select.
- **AI tools:** with tools on, the AI can search your files, your clipboard history (while Clipboard History is on)
  and more, without asking each time. Anything that changes your PC asks first. Once an answer has read your data,
  Vela asks before the AI uses the web again, so your data can't leave your PC through a search without your OK.

Every AI feature in Vela runs on Vela AI, including extensions that ask AI, unless you use your own keys (below).

**Your own keys (Vela Pro).** With Vela Pro, and during the beta, you can also use your own API key from Anthropic,
any OpenAI-compatible service (OpenAI, OpenRouter, LM Studio and others) or local models with Ollama. Set them up in
Settings → AI → Your Keys and Local Models; their models then show in every model menu, next to Vela AI's. Requests
with your own key go straight from your PC to that provider, under your agreement with them, and use no Vela AI
credits. Keys are stored encrypted on your PC (Windows Data Protection) and never sent to Ferrate. Without Pro, saved
keys stay on your PC, unused, and Vela uses Vela AI.

**Credits.** Your balance is in Settings → AI, Settings → Beta and AI Chat's model menu, and each answer shows what
it used. When a request needs more credits than you have left, Vela tells you when they renew. If you send many
requests in a row, or Vela AI is busy, Vela tells you when to try again.

**When Vela AI can't help.** Claude declines requests that break Anthropic's Usage Policy. Three declined requests
within 24 hours pause Vela AI on that PC for 24 hours.

**Privacy.** What you send to Vela AI goes through Ferrate's server to Anthropic and isn't stored by Ferrate; what
you send with your own key goes only to that provider. Vela AI
knows this PC only by a device id, not by your name, and uses your IP address only as a salted hash to limit abuse.
**Delete My Vela AI Data** (Settings → Beta or Settings → AI) deletes this PC's record on Ferrate's server; this
week's spent credits stay counted until the week ends. Your chats stay on your PC.

## Screen Awareness

Ask AI about the app you're working in. Run **Ask About the Focused Window** from the launcher, or press its hotkey
(Ctrl twice, if you choose it) in any app: AI Chat opens with a screenshot of that window, the text selected in it and
its title, each as a chip you can remove. Nothing is sent until you send your question; then it goes through
Ferrate's server, which doesn't store it, to Anthropic, like any Vela AI request.

- The first time, Vela tells you exactly this and asks before it reads anything.
- It never captures Vela's own windows, password managers, private browsing windows or windows that ask not to be
  captured. A minimized window, or an app running as administrator, is said plainly.
- Turn it off in Settings → AI → Use Screen Awareness. Its hotkey is there too.

Screen Awareness is part of Vela Pro, free to try during the beta.

## Extensions

Install an extension from a folder or a .zip in Settings → Extensions. Extensions run with your Windows user's
rights, so install only those you trust.

## Updates

Vela checks for updates shortly after it starts and then every 6 hours. Updates download in the background and
install when you quit Vela or choose Restart to Update (in the tray menu or Settings → About). To check now,
open Settings → About → Check for Updates. If an update can't be checked, downloaded or installed, Settings → About says
why. A download that doesn't match its release is never installed.

To go back to an earlier version, quit Vela, then download and run that version's Setup from the releases page. If
the newer version changed the data format, the older one won't open it and says so. In that case, while Vela is
closed, rename the copy Vela made before the update (`vela.db.bak-v<number>`, next to `vela.db`) to `vela.db`.

## Where your data lives

| What | Where |
|---|---|
| Settings, clipboard history, notes, snippets, quicklinks, AI chats, passwords and tokens (encrypted), backups, logs, installed extensions | `%APPDATA%\Vela` |
| Your Script Commands (unless you chose another folder) | `%USERPROFILE%\Vela\Scripts` |
| Downloaded updates waiting to install | `%LOCALAPPDATA%\vela-updater` |
| The app | `%LOCALAPPDATA%\Programs\Vela` |

To copy your data, run "Export Data" in the launcher. Clipboard History is included only if you select it. Run
history is included unless you deselect it; it records commands as you typed them, so their arguments may contain
passwords. Recognized API keys and tokens are left out. Vela also keeps its last 7 daily database backups in
`%APPDATA%\Vela\backups`. To go back to one, use Settings → Privacy → Restore from Backup: your data returns to that
day, your settings stay, and what you had is kept as "Before Last Restore" so you can undo it.

## Usage statistics

Usage statistics are off unless you turn them on. While they are on, Vela sends anonymous usage statistics once a
day: how often each built-in feature was used, AI requests and error
codes per feature, how many extensions are installed, and the Vela version, Windows build, processor type, language,
theme and interface style. Never what you type, copy, ask or open, no names or files, and no id that identifies you
or your PC.

To turn them on or off, use **Share Anonymous Usage Statistics** in Welcome or in Settings → Privacy.
Vela stops at once and deletes the counts it hasn't sent. **Show What's Sent**, in the same place, shows the last
report exactly as it was sent.

## Uninstall

1. Open Windows Settings → Apps → Installed apps.
2. Find Vela, choose ⋯ → Uninstall, and confirm.
3. Vela asks whether to delete your data too. Choose **No** (the default) to keep it, for example to use it again if
   you reinstall, or **Yes** to delete `%APPDATA%\Vela`.

The uninstaller also removes the app, its Start menu shortcut, the `vela://` link handler, the Launch at Login entry
and downloaded updates. It doesn't touch your Script Commands folder or files you exported.

To remove your data after uninstalling with No, or after a silent uninstall (`/S`, which always keeps it):

1. Quit Vela if it's still running.
2. Press Win+R, type `%APPDATA%` and press Enter.
3. Delete the `Vela` folder.

## Help and feedback

- **Send Feedback** in the launcher opens a new issue on GitHub. Issues are public, so don't include personal data,
  keys or clipboard contents.
- **Security problems:** report them privately, not in a public issue. See
  [SECURITY.md](https://github.com/ravenflake/vela-releases/blob/main/SECURITY.md).
- **Support and privacy questions:** contact@ferrate.app.
- **What's new:** the [release notes](https://github.com/ravenflake/vela-releases/releases).
- **Third-Party Notices:** the licenses of the software Vela includes, in Settings → About.

## Terms and privacy

By installing or using Vela you accept the
[Terms of Use](https://github.com/ravenflake/vela-releases/blob/main/TERMS.md). The
[Privacy Policy](https://github.com/ravenflake/vela-releases/blob/main/PRIVACY.md) explains what Vela and Vela AI send
and keep. You must be 18 or older to use Vela.

Vela is published by Ferrate. © 2026 Ferrate. All rights reserved.
