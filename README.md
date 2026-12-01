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

## Getting started

The Welcome window opens on the first start. It shows your hotkey, a short tour and what the beta includes, and lets
you choose a theme, Launch at Login and Clipboard History. To see it again, type "welcome" in the launcher.

Then try these:

1. Press **Alt+Space** anywhere. The launcher opens.
2. Type the first letters of an app ("note" for Notepad) and press **Enter**.
3. Type `20 usd in eur` or `days until christmas`. The answer shows as you type; Enter copies it.
4. Type a question and press **Tab**. Quick AI answers.
5. Press **Ctrl+K** on any result to see everything you can do with it.

Everything has a name you can type: a command ("Clipboard History"), a setting ("theme"), a file, a Windows Settings
page. If you're not sure something exists, type it.

The tray icon (next to the clock) opens the launcher, AI Chat, Notes, Settings and this manual, and pauses Vela.

## The beta

Vela 0.9 is a beta. Vela Pro isn't for sale yet, and while Vela is in beta its Pro features are free to try. They
carry a small PRO mark: Vela AI, Screen Awareness, AI tools and your own keys. Settings → Beta shows what the beta
includes and your Vela AI credits.

## The launcher

- **Open and close:** Alt+Space. Change it in Settings → General → Vela Hotkey. It can be a double tap (Ctrl Ctrl),
  a Win key chord or a Hyper key chord (see [Keys and shortcuts](#keys-and-shortcuts)).
- **Search:** type part of a name. Apps, commands, files, quicklinks, bookmarks, Vela's own settings and Windows
  Settings pages all show up, ranked by how well they match and how often you pick them. What you pick for a search
  is learned: type the same letters again and it's on top.
- **Run:** Enter runs the selected result. An app that's already open comes to the front; **Ctrl+Enter** opens a new
  window instead.
- **More actions:** **Ctrl+K** (or Alt+K) opens the action panel for the selected result: copy its path, run as
  administrator, add it to Favorites, give it an alias or a hotkey, and more.
- **Back:** **Esc** goes back one step, then clears the search, then hides the launcher. **Shift+Esc** goes straight
  back to the search. Backspace in an empty field goes back too.
- **Search history:** **↑** in the field brings back your previous searches.
- **Favorites:** **Ctrl+F** adds the selected result to Favorites, at the top of the empty launcher. Move them with
  Ctrl+Shift+↑ / ↓.
- **Aliases:** give a result a short name ("ch" for Clipboard History): Ctrl+K → Configure → Set Alias. Typing the
  alias puts it first.
- **Hotkeys:** give an app, command or quicklink its own global hotkey: Ctrl+K → Configure → Set Hotkey. All of them
  are listed in Settings → Shortcuts.
- **Arguments:** some quicklinks and Script Commands ask for values right in the search bar. Press Tab between them.
- **Open and Save dialogs:** open Vela over a file dialog and it offers folders to jump to: the ones open in File
  Explorer, Desktop, Downloads, Documents, or any folder you type the name of. Enter sends the dialog there.
- **Fallbacks:** when nothing matches, "Use … with" offers Quick AI, Search Files, a web search and your quicklinks.
  Choose and order them in Settings → Launcher → Fallback Commands.
- **Undo:** right after an action that closed the launcher (snapping a window, a paste), a line drains under the
  confirmation. Press the Vela hotkey before it's gone and Enter undoes it.
- **Tips:** now and then a short tip shows where it helps, such as a hotkey for a command you open often. Press Tab
  to use it, or turn tips off in Settings → Launcher → Show Tips. After an update, "What's New" lists what changed.

## Instant answers

Type a question and the answer shows as you type, above the results. **Enter** copies it; Ctrl+K has more (paste it,
copy it in another format). **Tab** keeps the answer instead of asking AI. Nothing here uses AI.

| Type | You get |
|---|---|
| `12% of 340`, `(4+5)*3`, `2 to the power of 10` | Math |
| `5 km in miles`, `5 ft in cm`, `3 days in hours`, `1 gb in mb` | Unit conversions |
| `20 usd in eur`, `€50 in pln`, `0.5 btc in usd` | Currency and crypto conversions, with today's rates |
| `btc`, `eth price`, `euro` | A price chart (24 hours to 5 years: Alt+← / →) |
| `12pm in tokyo`, `time in london` | Times around the world |
| `days until christmas`, `3 weeks ago`, `week number`, `what day is 3 march 2027` | Dates and countdowns |
| `battery`, `disk space`, `my wifi`, `ip`, `public ip`, `ram`, `cpu`, `uptime`, `windows version` | Facts about this PC |
| `weather`, `paris weather`, `will it rain tomorrow`, `sunset` | The weather and the sun |
| `timer 10 min`, `remind me at 15:00 to call mum` | A timer or reminder (Enter starts it) |
| `translate good morning to spanish` | A translation (uses Vela AI) |

Numbers, dates and times follow Windows' regional format. Only the weather, prices and rates, and "public ip" use the
internet (see [Privacy](#privacy)). Calculator History lists answers you copied.

### Weather

Type a weather word with or without a place: "weather", "forecast london", "temperature in tokyo", "will it rain
tomorrow", "weather friday". A city alone never shows the weather. The card shows the next 12 hours; Ctrl+K → Show 7
Days (Alt+→) shows the week. Your place is the one set in Settings → Weather → Location, otherwise the city of
Windows' time zone; Vela never uses your IP address or Windows location to find you. Units follow your region, or
Settings → Weather → Units. Forecasts are from MET Norway, through Ferrate's server, which sees only the place rounded
to about a kilometer.

## Keys and shortcuts

Everything you can do in a view is in its action panel (**Ctrl+K**), with its keys. **Hold Ctrl** for a moment to see
the view's Ctrl shortcuts without opening anything.

| Keys | What they do |
|---|---|
| Alt+Space | Open or close the launcher (your Vela hotkey) |
| Enter / Ctrl+Enter | Run the selected result / its second action |
| Ctrl+K or Alt+K | Actions for the selected result |
| Tab | Ask Quick AI (or keep an instant answer) |
| Esc / Shift+Esc | Back one step / back to the search |
| Hold Alt, then 1–9 | Open one of the first nine results |
| ↑ in the search field | Previous searches |
| Ctrl+F | Add to or remove from Favorites |
| Ctrl+, | Settings |
| Ctrl+= / Ctrl+- / Ctrl+0 | Text size in Vela's windows |

**Settings → Shortcuts** lists every command, app and quicklink with its alias, its hotkey and a switch to turn it
off. Filter by With Hotkey to see all your hotkeys at once.

**Settings → Keyboard** has the keys themselves:

- **Hyper Key:** turns Caps Lock, Right Ctrl or Right Alt into one key for Ctrl+Alt+Shift+Win, so Hyper+K can be a
  hotkey no app uses. A quick press still does what the key did.
- **Double-tap hotkeys** such as Ctrl Ctrl, and how fast the two presses must be.
- **Action Panel:** another shortcut instead of Ctrl+K. **Escape Key Behavior** and **Alt Quick Keys** are here too.

**Pause Vela** (tray menu) releases every hotkey and stops snippets, for a game or a remote session. A restart always
resumes. Settings → General → Don't Open over Full-Screen Apps leaves the hotkey to full-screen games; press it twice
to open Vela anyway.

## Clipboard History

Clipboard History keeps what you copy once you turn it on: text, links, colors, images and files. Open it by typing
"clip". Type to filter; **Ctrl+P** changes the filter.

- **Paste:** Enter pastes into the app you were in. Ctrl+K → Copy only copies.
- **Edit before pasting:** Ctrl+Shift+E opens a text entry in an editor; Ctrl+Enter pastes what you changed.
- **Pin and rename:** pinned entries stay on top and are never removed by age or Clear. Ctrl+E names an entry.
- **Text in images:** text in copied images is found by search, and Copy Text from Image copies it.
- **Paste several entries in order:** select them with Ctrl+S (or "Paste Sequentially from Here"), then run Paste Next
  Entry (best with a hotkey) for each one.
- **Delete:** Ctrl+X deletes an entry; Undo brings it back for a few seconds. Clear Clipboard History can be undone
  too: press Undo, or the Vela hotkey while the HUD's line drains. Pinned entries are never cleared.
- **Privacy:** copies that password managers mark as private are skipped, and so are API keys and tokens that Vela
  recognizes. Other passwords you copy are recorded, so turn recording off when you need to (Settings → Clipboard
  History), or add the app to Ignored Applications. History stays on this PC for 90 days unless you choose otherwise,
  encrypted with Windows Data Protection for your Windows account (Settings → Clipboard History → Encrypt Clipboard
  History; Settings says so if your PC can't encrypt it). Other Windows accounts, copies of the data folder or backups
  and a disk read elsewhere can't open it; apps running as you still can.

## Snippets

Snippets expand as you type their keyword in any app: type `;sig` and it becomes your signature. Create one with
"Create Snippet"; find, edit and paste them with "Search Snippets". Turn expansion off in some apps in Settings →
Snippets → Ignored Applications.

Placeholders fill in when the snippet is used:

| Placeholder | Becomes |
|---|---|
| `{clipboard}` / `{selection}` | What you copied / the text selected in the app |
| `{date}`, `{time}`, `{datetime}`, `{day}` | Now, in your regional format; `format="yyyy-MM-dd"` and `offset="+1d"` change it |
| `{cursor}` | Where the caret goes after expanding |
| `{argument name="Name"}` | Asks you for a value first |
| `{snippet name="Other"}` | Another snippet's text |
| `{uuid}` | A new random id |

Modifiers change a value: `{clipboard | trim | uppercase}` (also `lowercase`, `percent-encode`, `json-stringify`).

**Coming from another tool?** "Import Snippets" (also in Search Snippets' Ctrl+K and Settings → Snippets) reads
Raycast and Beeftext exports, Espanso match files (pick all the files in your `match` folder at once), AutoHotkey
hotstrings and CSV files with keyword and text columns. Dates, the clipboard and the cursor position carry over;
matches that use forms, regex triggers or scripts, and hotstrings that run code, are left out, and the preview says
which. You see what will be added before anything changes, and nothing you already have is replaced.

## Quicklinks

Quicklinks open a web page, a folder or an app link with what you type: "Search YouTube" with
`https://youtube.com/results?search_query={argument}` asks for the words, then opens the page. Create one with "Create
Quicklink"; it shows up in search like a command, and can have an alias and a hotkey.

"Import Quicklinks" brings in Raycast quicklinks or the bookmarks file a browser exports (HTML), after a preview.

## Notes

Notes is a small Markdown notepad in its own window, there whenever you need to jot something down. Open it from the
launcher ("Notes"), the tray, or a hotkey.

- **Ctrl+N** creates a note, **Ctrl+P** finds one. Notes save as you type.
- **Ctrl+\** shows your notes in a list beside the note (Settings → Notes → Show Sidebar keeps it there).
- **Ctrl+F** finds text in the note, **Ctrl+H** replaces it.
- Pin notes to keep them on top; Ctrl+1–9 opens the pinned ones.
- Lists continue themselves; `- [ ]` makes a checklist.
- **Export:** Ctrl+K → Export Note… saves the note as a Markdown file, and Export All Notes… saves every note into a
  folder. Copy as Markdown copies it.
- **Deleting** a note offers Undo, and the note waits in Recently Deleted (at the foot of the list, and in Search
  Notes) until you delete it for good.
- "Search Notes" finds notes from the launcher by any words in them.

## Search Files

"Search Files" finds files by name with Windows Search, or with Everything when it's running (Settings → File Search
→ File Search Engine). **Ctrl+P** filters by type and date, or searches inside documents (File Contents). Type
`ext:pdf` or `in:Documents` to narrow it down. Strong matches also show in the launcher's own results, ranked with
everything else; files you open from there rank higher next time.

To find portable programs, add their folder in Settings → File Search → App Folders.

## Window Management

Commands move the front window: halves, thirds, quarters, fourths, sixths, center, maximize, almost maximize, next
display and more. Give the ones you use a hotkey in Settings → Shortcuts. Right after a move, press the Vela hotkey and
Enter to undo it, or Ctrl+K for "Maximize instead".

- **Window Layouts:** "Save Window Layout" remembers where your windows are; "Window Layouts" puts them back.
- **Switch Windows** lists open windows. **Virtual desktops:** switch, create and close them.
- **Window Gap** (Settings → Window Management) leaves space around snapped windows.

## Timers and reminders

Type "timer 10 min", "pasta timer 9 min" or "remind me at 15:00 to call mum" and press Enter. Press the Vela hotkey
within 4 seconds to undo it. A time that has already passed today means tomorrow (the card says so). When one ends,
Windows shows a notification with Snooze. Timers ring until you answer; reminders chime once. Settings → Timers
changes either sound and how long Snooze waits.

"Timers" lists what's running, where you can pause, add a minute or cancel; "Stopwatch" times laps. They keep running
when the launcher closes and after Vela restarts. Nothing leaves your PC.

## Emoji and Symbols

"Search Emoji & Symbols" finds emoji and symbols by name. Enter pastes, Ctrl+Enter copies; Ctrl+P picks a category. Set a default skin
tone in Settings → Emoji & Symbols.

## Browser Bookmarks

Turn on the browsers whose bookmarks you want in search (Settings → Browser Bookmarks: Edge, Chrome, Brave, Vivaldi,
Opera or Firefox). Strong matches show in the launcher's results; "Search Bookmarks" lists them all. Bookmarks are
read where your browser keeps them; Vela never reads your history.

## System commands

Lock Screen, Sleep, Restart, Shut Down, Log Out, Empty Recycle Bin, Toggle Dark Mode, Toggle Wi-Fi or Bluetooth,
volume and media keys, Show Desktop, Task Manager, Capture Screenshot, Run (like Win+R) and more. The ones that can't
be taken back ask first. Windows Settings pages ("bluetooth", "display", "startup apps") and Control Panel items open
straight from search.

## Script Commands

Script Commands turn your own scripts (PowerShell, cmd, Node, Python, Git Bash) into commands. Put them in
`%USERPROFILE%\Vela\Scripts`, or choose another folder in Settings → Advanced. Start from "Create Script Command". They
use Raycast-style `@raycast.*` (or `@vela.*`) headers for their title, mode and arguments. A script that refreshes
itself stops refreshing after you edit it; run it once to resume.

## AI

Vela AI runs Claude Haiku 5.5 and Claude Sonnet 5.5, hosted by Ferrate, with nothing to set up and no sign-in. During
the beta, each PC gets 100 credits a week. Credits renew every Monday (00:00 UTC) and unused credits expire. Longer
answers, images and web searches use more; each answer shows what it used.

- **Quick AI:** type a question in the launcher and press **Tab**. Ask follow-ups in the same field. Enter pastes the
  answer into the app you were in; Ctrl+J continues the conversation in AI Chat. With an empty field, Recent lists
  your last Quick AI chats.
- **AI Chat:** a window for longer conversations: chats in a sidebar you can search, pin and rename (F2), edit a
  question you asked (Ctrl+E), choose the model and how long it thinks.
- **Search AI Chats:** every chat, from the launcher, found by anything said in it. Enter continues it in Quick AI,
  Ctrl+Enter opens it in AI Chat.
- **Attachments:** add photos, PDFs, Word, Excel and PowerPoint files with "+" or Ctrl+U, or drop or paste them.
  Claude reads every page of a PDF, so a long PDF uses more credits; Vela shows how many before you send.
- **"@" mentions:** type "@" to point the AI at your files, clipboard history, notes, snippets, open windows, the
  calculator or the web.
- **AI Commands:** select text in any app, then run a command such as "Fix Spelling and Grammar" or "Summarize".
  "Create AI Command" makes your own, with `{selection}` where the text goes.
- **Translate:** translate text you type or select; Ctrl+S swaps the languages.
- **AI tools:** with tools on (Settings → AI → Tools), the AI can search your files and clipboard history and more
  without asking each time. Anything that changes your PC asks first. Once an answer has read your data, Vela asks
  before the AI uses the web again, so your data can't leave your PC through a search without your OK.

Deleting a chat offers Undo for a few seconds. If you close AI Chat with a question half typed, it's there when you
come back to that chat.

**Your own keys (Vela Pro).** With Vela Pro, and during the beta, you can also use your own API key from Anthropic,
any OpenAI-compatible service (OpenAI, OpenRouter, LM Studio and others) or local models with Ollama. Set them up in
Settings → AI → Your Keys and Local Models; their models then show in every model menu, next to Vela AI's. Requests
with your own key go straight from your PC to that provider, under your agreement with them, and use no Vela AI
credits. Keys are stored encrypted on your PC (Windows Data Protection) and never sent to Ferrate.

**Credits.** Your balance is in Settings → AI, Settings → Beta and AI Chat's model menu. When a request needs more
credits than you have left, Vela tells you when they renew. If you send many requests in a row, or Vela AI is busy,
Vela tells you when to try again.

**When Vela AI can't help.** Claude declines requests that break Anthropic's Usage Policy. Three declined requests
within 24 hours pause Vela AI on that PC for 24 hours.

**Privacy.** What you send to Vela AI goes through Ferrate's server to Anthropic and isn't stored by Ferrate. Vela AI
knows this PC only by a device id, not by your name, and uses your IP address only as a salted hash to limit abuse.
**Delete My Vela AI Data** (Settings → AI → Vela AI) deletes this PC's record on Ferrate's server; this week's spent
credits stay counted until the week ends. Your chats stay on your PC.

## Screen Awareness

Ask AI about the app you're working in. Run **Ask About the Focused Window** from the launcher, or press its hotkey
(Ctrl twice, if you choose it) in any app: AI Chat opens with a screenshot of that window, the text selected in it and
its title, each as a chip you can remove. Nothing is sent until you send your question; then it goes through
Ferrate's server, which doesn't store it, to Anthropic, like any Vela AI request.

- The first time, Vela tells you exactly this and asks before it reads anything.
- It never captures Vela's own windows, password managers, private browsing windows or windows that ask not to be
  captured. A minimized window, or an app running as administrator, is said plainly.
- Turn it off in Settings → AI → Screen Awareness. Its hotkey is there too.

Screen Awareness is part of Vela Pro, free to try during the beta.

## Extensions

Install an extension from a folder or a .zip in Settings → Extensions, or with "Manage Extensions". Extensions run
with your Windows user's rights, so install only those you trust.

## Settings

Open Settings with Ctrl+, in the launcher, from the tray, or by typing what you want to change in the launcher
("theme", "launch at login", "clipboard settings"): the setting opens in Settings, highlighted. In Settings, the
search field finds every setting, Ctrl+K lists the page's actions and **Open Manual** opens this manual at the
matching section, and Esc steps back (a subpage to its page) and then closes.

| Page | What's there |
|---|---|
| General | Launch at Login, the Vela hotkey, theme, interface style, text size, launcher size |
| Launcher | Which screen it opens on, when it goes back to the search, switching to open apps, tips, search history, fallback commands, the web search engine |
| Keyboard | The Hyper key, double-tap speed, the action panel key, Esc and the Alt quick keys |
| Shortcuts | Hotkeys and aliases for every command, app and quicklink, and a switch to turn each one off |
| Privacy | What leaves this PC and what stays on it, in one place; backups |
| Advanced | Your data folder, Export and Import, apps running as administrator, Script Commands, Reset All Settings |
| Beta | What the beta includes, and your Vela AI credits |
| About | Version, updates, licenses |
| Features | One page per feature (AI, Clipboard History, Snippets, File Search, Timers, Weather and more), with its commands |

## Your data

| What | Where |
|---|---|
| Settings, clipboard history (encrypted unless you turn that off), notes, snippets, quicklinks, AI chats, passwords and tokens (encrypted), backups, logs, installed extensions | `%APPDATA%\Vela` |
| Your Script Commands (unless you chose another folder) | `%USERPROFILE%\Vela\Scripts` |
| Downloaded updates waiting to install | `%LOCALAPPDATA%\vela-updater` |
| The app | `%LOCALAPPDATA%\Programs\Vela` |

**Export and Import.** "Export Data" saves your settings and data in one file (Clipboard History only if you select
it; run history unless you deselect it, which may contain what you typed as arguments). Recognized API keys and tokens
are left out. "Import Data" adds what's new from a Vela export after showing you what will change; snippets and
quicklinks from other tools come in with "Import Snippets" and "Import Quicklinks".

**Backups.** Vela keeps its last 7 daily database backups in `%APPDATA%\Vela\backups`. To go back to one, use
Settings → Privacy → Backups → Restore from Backup: your data returns to that day, your settings stay, and what you had
is kept as "Before Last Restore" so you can undo it.

**Taking things back.** Most things you remove can be brought back:

| You removed | To bring it back |
|---|---|
| A clipboard entry, or the whole history | Undo, for a few seconds |
| A note | Undo, or Recently Deleted in Notes (or Search Notes) |
| An AI chat | Undo, for a few seconds |
| A window move, a paste, a timer | The Vela hotkey within 4 seconds, then Enter |
| Your data, as it was on an earlier day | Settings → Privacy → Backups → Restore from Backup |

## Privacy

Vela works on your PC. These leave it, and only when you use them:

- **Vela AI** (Quick AI, AI Chat, AI Commands, Translate, Screen Awareness): what you ask goes through Ferrate's server
  to Anthropic. With your own key, straight to your provider.
- **The weather:** the place, rounded to about a kilometer, through Ferrate's server.
- **Currency rates and prices:** fixed requests to Frankfurter and Coinbase; **"public ip"**: one request to
  Cloudflare.
- **Updates:** checks and downloads from GitHub.
- **Usage statistics**, only if you turn them on (Welcome or Settings → Privacy): anonymous counts of which features
  are used, once a day; never what you type, copy, ask or open. **Show What's Sent** shows the last report exactly as
  it was sent.

Settings → Privacy shows what is sent and what is kept, in one place. The
[Privacy Policy](https://github.com/ravenflake/vela-releases/blob/main/PRIVACY.md) has the details.

## Updates

Vela checks for updates shortly after it starts and then every 6 hours. Updates download in the background and
install when you quit Vela or choose Restart to Update (in the tray menu, the launcher, or Settings → About). To check
now, open Settings → About → Check for Updates. If an update can't be checked, downloaded or installed, Settings →
About says why. A download that doesn't match its release is never installed.

To go back to an earlier version, quit Vela, then download and run that version's Setup from the releases page. If
the newer version changed the data format, the older one won't open it and says so. In that case, while Vela is
closed, rename the copy Vela made before the update (`vela.db.bak-v<number>`, next to `vela.db`) to `vela.db`.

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

- **This manual:** "Manual" in the launcher or the tray, or Ctrl+K → Open Manual in Settings.
- **Send Feedback** in the launcher opens a new issue on GitHub. Issues are public, so don't include personal data,
  keys or clipboard contents.
- **Security problems:** report them privately, not in a public issue. See
  [SECURITY.md](https://github.com/ravenflake/vela-releases/blob/main/SECURITY.md).
- **Support and privacy questions:** contact@ferrate.app.
- **What's new:** "What's New" in the launcher, or the
  [release notes](https://github.com/ravenflake/vela-releases/releases).
- **Third-Party Notices:** the licenses of the software Vela includes, in Settings → About.

## Terms and privacy

By installing or using Vela you accept the
[Terms of Use](https://github.com/ravenflake/vela-releases/blob/main/TERMS.md). The
[Privacy Policy](https://github.com/ravenflake/vela-releases/blob/main/PRIVACY.md) explains what Vela and Vela AI send
and keep. You must be 18 or older to use Vela.

Vela is published by Ferrate. © 2026 Ferrate. All rights reserved.
