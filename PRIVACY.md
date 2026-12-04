# Vela Privacy Policy

**Effective date:** 4 December 2026
**Applies to:** Vela for Windows, the Vela AI service it uses, and our website vela.ferrate.app.

Polska wersja: [Polityka prywatności](https://github.com/ravenflake/vela-releases/blob/main/PRIVACY.pl.md)

## Summary

- **Most of what Vela stores never leaves your PC.** Settings, clipboard history, notes, snippets, quicklinks, AI
  chats, backups and logs stay on this PC. We can't see them. Clipboard history is encrypted for your Windows account
  unless you turn that off.
- **There are no accounts.** Vela doesn't ask for your name or email address. (Once Vela Pro is for sale: if
  you buy it, Paddle, the merchant of record, handles the payment; our license server keeps your license key and
  email only as keyed hashes, and the PCs on your license by their pseudonymous device ids. It reads your email
  address from Paddle only to send your key and the notices about your subscription that the Terms of Sale promise.)
- **Vela AI sends your requests to Anthropic.** When you use an AI feature, your prompt, your attachments and what AI
  tools read go through our server to Anthropic, which runs the Claude models. Our server doesn't store prompts or
  answers.
- **Your own AI keys stay on your PC.** With Vela Pro you can use your own API key from Anthropic or an
  OpenAI-compatible service, or local models with Ollama. Keys are stored encrypted on your PC and never sent to us.
  Those requests go directly from your PC to the provider you chose, under your agreement with it. We never receive
  their content or your keys.
- **Our server knows this PC only by a pseudonymous device id**, not by your name, and keeps track of its credits.
  Your IP address is used only in hashed form, to prevent abuse. You can delete this PC's record with **Delete My
  Vela AI Data**, and it is deleted automatically after 12 months without Vela AI use.
- **Anonymous usage statistics are off unless you turn them on.** If you do, Vela sends counts once a day, such as
  how often you used Clipboard History, with no id and no content. Vela asks in Welcome and, if you haven't answered,
  once more after a few days of use. You can turn them on or off at any time in Settings → Privacy.
- **Our website sets no cookies and runs no analytics.** Cloudflare delivers it,
  and Paddle's checkout loads only when you choose to buy.
- **You have rights under the GDPR**, including access, deletion and objection. Write to **contact@ferrate.app**.

## Who we are

Vela is published by **Marcin Wojtyniak, trading as Ferrate**, a software developer based in Poland, who is the
controller of your personal data. For privacy requests and questions, write to **contact@ferrate.app**. We have not
appointed a data protection officer.

In this policy, "we" and "us" mean Marcin Wojtyniak, trading as Ferrate. "Vela" means the Vela app for Windows.
"Vela AI" means the AI service that Vela uses, which we run on Cloudflare and which is powered by Anthropic's Claude
models.

## What stays on your PC

Vela stores its data in `%APPDATA%\Vela` on your PC:

- settings and shortcuts;
- what you open from the search bar (apps, commands, settings and files) and what you typed to find it, so results you
  use come first;
- clipboard history, if you turn it on (it is off until you do);
- notes, snippets and quicklinks;
- AI chats and their attachments;
- with Vela Pro, the API keys and server addresses of your own AI providers;
- automatic backups of its database;
- extensions you install, their settings and their data;
- recent weather forecasts, for the rounded coordinates of the places you looked up;
- log files, from which Vela removes paths, user and PC names, email addresses, keys and long numbers.

This data is not encrypted, except passwords, keys and tokens (such as extension passwords, MCP server credentials,
the API keys of your own AI providers and the Vela AI device token), which Windows encrypts for your user account
(Windows Data Protection). Anyone who can sign in as you on this PC, and any
program you run, can read the rest. Exports you make are saved where you choose. We don't receive any of this data
unless you send it to Vela AI.

Clipboard history is encrypted too, while Settings → Clipboard History → Encrypt Clipboard History is on (it is on by
default): its text, titles, the text recognized in images, the apps you copied from, file lists and images are
encrypted with a key that Windows Data Protection ties to your user account, and so are the copies of it in Vela's
backups. This keeps other Windows accounts on the PC, someone with a copy of the data folder or a backup, and anyone
reading the disk on another computer from reading it. It doesn't protect it from you, from anyone who can sign in as
you, or from programs running under your account, which can ask Windows to decrypt it as Vela does. Vela keeps in the
clear what it needs to sort and tidy the history: when each entry was copied and used, its kind and size, and whether
it is pinned. If Windows Data Protection isn't available on the PC, Vela stores clipboard history unencrypted and
Settings says so. Exports that include clipboard history contain it decrypted.

When you uninstall Vela, you can choose to delete this folder. You can also delete it yourself at any time.

## What leaves your PC

| What | Sent to | When | Purpose and legal basis |
|---|---|---|---|
| Vela AI requests: prompts, attachments, tool results, web searches | Our server, then Anthropic | When you use an AI feature, and at the times you set for a scheduled task | To answer your request (contract, Art. 6(1)(b) GDPR) |
| With Vela Pro, requests with your own key or local model: prompts, attachments, tool results, and your API key | The provider you chose (Anthropic, an OpenAI-compatible service, or Ollama on your PC or network), directly; never our server | When you use one of its models, save or check its key, or list its models | Your provider's processing under your agreement with it; we receive none of it |
| With Screen Awareness: a screenshot of the window you ask about, the text selected in it, and the app's name and window title | Our server, then Anthropic (with your own key, that provider directly, as in the row above) | Only when you use Ask About the Focused Window and then send your message, never before | To answer your request (contract, Art. 6(1)(b)) |
| Device id, app version, Windows build | Our server | When this PC first uses Vela AI or shows its balance | To give this PC its own credits (contract, Art. 6(1)(b)) |
| Device token and app version | Our server | With every Vela AI request, and when the balance is shown | To identify this PC's credits and keep Vela AI working with this version (contract, Art. 6(1)(b)) |
| IP address, used only as a hash | Our server | With every Vela AI request and weather lookup | To prevent abuse of free credits and of the weather service (legitimate interest, Art. 6(1)(f)) |
| Hashed device ids, declined-request times, blocks and pauses | Our server, our alert emails | When Vela AI is used | To enforce Vela AI's limits and Anthropic's Usage Policy, and to keep the service secure (legitimate interest, Art. 6(1)(f)) |
| Once Vela Pro is for sale: your license key, the device id, app version and Windows build; then the license token | Our license server | When you activate the key, then about once a day, and when Settings → Account lists or removes PCs | To provide the Pro subscription you bought (contract, Art. 6(1)(b)) |
| Once Vela Pro is for sale: your name, email, country, payment details, tax id | Paddle, the merchant of record | When you buy Vela Pro | Paddle's own purposes, under its privacy policy; we receive the subscription's ids, status and dates, and read your email when we send your key or a notice about your subscription (contract, Art. 6(1)(b); legal obligation, Art. 6(1)(c), for notices the law requires) |
| Your IP address and standard request data, when you visit vela.ferrate.app | Cloudflare, which hosts the website | With every page you open | To deliver the website and protect it (legitimate interest, Art. 6(1)(f)) |
| On the website, your IP address and standard request data, then what you enter at checkout | Paddle (its checkout script and checkout) | When you click Subscribe on the Pricing page, or open a payment link from Paddle | Paddle's own purposes, as merchant of record, under its privacy policy |
| A random claim code and the Paddle transaction id, kept in the browser tab of the checkout's success page | Our license server | Right after you pay, until your key is shown (a minute at most) | To show you your new license key (contract, Art. 6(1)(b)) |
| The email address you type on the website's Resend Key page | Our license server | When you send the form | To email a new key to the address the license was bought with (contract, Art. 6(1)(b)) |
| Anonymous usage statistics | Our server (Cloudflare Workers Analytics Engine) | Once a day, only if you turn them on | To learn which features are used, whether people keep using Vela, and what fails. Counting on your PC and sending the counts need your consent (Art. 5(3) of the ePrivacy Directive 2002/58/EC; in Poland, art. 399 of the Electronic Communications Law). The reports are anonymous, so once we receive them they aren't personal data |
| Update checks and downloads | GitHub | Shortly after Vela starts, then about every 6 hours | To keep Vela up to date and secure (legitimate interest, Art. 6(1)(f)) |
| Fixed request for the latest USD-based currency rates (only the base currency, USD, as a parameter), with your IP address and standard request data | Frankfurter | When the launcher loads (normally when Vela starts), unless Vela has rates from the last 6 hours, and when you choose Refresh Currency Rates | To have currency conversions ready at once (legitimate interest, Art. 6(1)(f)) |
| Fixed USD-based request for current cryptocurrency rates; currency or coin codes and dates for price history | Coinbase, Frankfurter | When you look up a coin or a price history | To answer your request (contract, Art. 6(1)(b)) |
| Latitude and longitude of the place you ask the weather for, rounded to about 1 km, with your IP address and standard request data | Our server, which asks MET Norway for the forecast with the coordinates only | When you look up the weather, at most once per place until the forecast's update time (at least 30 minutes in the Nordic countries, 3 hours elsewhere) | To answer your request (contract, Art. 6(1)(b)) |
| Fixed request with no parameters for the public IP address as seen from the internet, with your IP address and standard request data | Cloudflare (1.1.1.1) | Only when you ask for your public IP address in the launcher ("public ip"), at most once a minute | To answer your request (contract, Art. 6(1)(b)) |
| Requests for images that extensions show | The website hosting each image, and Google's favicon service | When an extension shows an image or a website's icon | To show the image (legitimate interest, Art. 6(1)(f)) |
| Whatever an extension or MCP server sends | Its own services | When you use it | Governed by its own terms (see below) |

Vela doesn't collect crash reports. If you write to us, we use your email and message to answer you (legitimate
interest, Art. 6(1)(f)); for a complaint, a withdrawal or a refund request, to handle it as consumer law requires
(legal obligation, Art. 6(1)(c)). We keep them as long as needed for that and to defend legal claims. We disclose data to
authorities only where the law requires it (legal obligation, Art. 6(1)(c)).

You don't have to provide any of this data. Without the device id and device token, Vela AI can't work; the rest of
Vela works without it.

**Your right to object.** Where we rely on legitimate interests, you can object at any time on grounds relating to
your particular situation (Art. 21 GDPR).

**Withdrawing consent.** You can withdraw your consent to usage statistics at any time, as easily as you can give it,
by turning them off in Settings → Privacy. Withdrawal doesn't affect the lawfulness of what was done on the
basis of your consent before you withdrew it (Art. 7(3) GDPR).

### Vela AI

Vela AI is Vela's AI service. It powers Quick AI, AI Chat, AI Commands, Translate, AI tools and extensions that ask
AI, unless you use one of your own providers' models (Your own AI keys, below). When you use Vela AI, Vela sends the request to our server at `vela-ai.ferrate.app`, which forwards it to
Anthropic and streams the answer back.

**A request can contain:**

- what you type, and the earlier messages of the conversation;
- attachments you add, such as images, files and screenshots;
- the list of tools the AI may use, and what those tools read. Once you turn AI tools on, or pick tools with "@" for
  a request, the AI can read without asking each time: it can search your clipboard history (while Clipboard History
  is on), find files by name, read text files in your user folder and in folders you let AI change, list what is in
  those folders, search your snippets and quicklinks, list the titles of your open windows, calculate, and get the
  date and time. Tools that change something, such as editing a file in a folder you allowed, creating a note,
  copying, opening an app or opening a link, ask you first unless you chose Always Allow for them, and so do MCP
  server tools unless the server marks them as read-only. The changes themselves happen on your PC; what the AI
  writes into a file is part of its answer;
- what MCP servers you set up return. MCP servers receive what the AI asks of them, under their own terms;
- web searches and web pages the AI asks for. Anthropic runs these searches and fetches these pages, not your PC, so
  the websites receive Anthropic's requests, not your IP address.

**Scheduled tasks.** If you set up a scheduled task (Settings → AI → Scheduled Tasks), Vela sends its question as a
Vela AI request at the times you chose, while Vela runs, without you asking each time. Its tools only read, as
listed above, and use the web only if you turned that on for the task. The answers stay on your PC, in AI Chat.

Send only what you are comfortable having processed by Anthropic. A request contains personal data about you or
others only if you or the content you share puts it there.

**What our server does with it.** It checks the request, calculates its cost in credits and passes it on. It does not
store or log prompts, attachments or answers. Its logs hold short event lines, such as one per completed request,
with a result code, the model, the number of tokens, the credits charged, whether the model declined the request,
and a shortened hash of the device id. They contain no content and no IP address.

With each request, our server gives Anthropic a pseudonymous id for this PC: a keyed hash of the device id, made with
a secret only our server holds. It lets Anthropic report misuse by a PC without revealing who you are, and lets us
block that PC.

**When the model declines.** Claude may decline a request that breaks Anthropic's Usage Policy; Vela then shows "Vela
AI can't help with that." Our server records the time of each declined request for the PC, never the request
itself. Three declined requests within 24 hours pause Vela AI on that PC for 24 hours, and we may receive an email
with the PC's shortened hashed id and when the pause ends.

**What Anthropic does with it.** Anthropic processes requests for us under its
[Commercial Terms](https://www.anthropic.com/legal/commercial-terms) and
[Data Processing Addendum](https://www.anthropic.com/legal/data-processing-addendum). Under those terms, as published
when this policy was written:

- Anthropic may not train its models on what you send through Vela AI or on the answers;
- under its standard retention, Anthropic deletes API inputs and outputs within 30 days;
- if Anthropic's automated safety systems flag a request as breaking its
  [Usage Policy](https://www.anthropic.com/legal/aup), Anthropic may keep that request and its answer for up to
  2 years, and safety scores for up to 7 years;
- Anthropic may keep data longer where the law requires it.

Anthropic is responsible for its own processing under those terms and its
[Privacy Center](https://privacy.claude.com). We don't control it.

### Your own AI keys (Vela Pro)

With Vela Pro (and during the beta) you can use your own API key from Anthropic or an OpenAI-compatible service (such
as OpenAI, OpenRouter or LM Studio), or local models with Ollama, instead of Vela AI.

- **Your keys stay on your PC.** Vela stores them encrypted with Windows Data Protection for your user account, with
  the server addresses you enter. They are never sent to us. A key for an OpenAI-compatible service is only ever sent
  to the server it was entered for.
- **Requests go directly to your provider.** When you use one of its models, Vela sends the request, with the same
  kinds of content as a Vela AI request (what you type, the conversation, attachments, and what AI tools and MCP
  servers return) and your key, straight from your PC to the provider you chose (for Ollama, to the address you set,
  usually this PC). Vela also contacts it when you save or check a key and to list its models. None of this goes
  through our server, and we receive nothing from these requests: not their content and not your key. They use no
  Vela AI credits. (If you turn on anonymous usage statistics, their daily counts of AI requests include these too,
  without the provider, the model or any content.)
- **Your provider handles them under your agreement with it.** The provider processes these requests as your own
  provider, as your processor or as a controller in its own right, depending on its terms, under its terms and
  privacy policy, not ours. We aren't a party to that agreement, and we don't control how it processes your data,
  where, or for how long. Check its terms before you use it, especially for personal data.

Without Vela Pro, saved keys stay on your PC, encrypted and unused, and Vela uses Vela AI. You can remove a key in
Settings → AI at any time.

### Screen Awareness

Screen Awareness (**Ask About the Focused Window**) lets you ask Vela AI about the app you're working in. It is part of
Vela Pro and free to try during the beta.

**What it reads, and when.** Only when you use it (from the launcher or its hotkey), Vela reads the window in front of
you on your PC: a screenshot of that window, the text selected in it, and the app's name and the window's title. Only
that window is attached, not your whole screen. Vela shows these in AI Chat as attachments, and you can remove any of
them.

**When it leaves your PC.** Nothing is sent when Vela reads the window. Only when you send your message do the
attachments you kept go with it to Vela AI, as described above: through our server, which doesn't store them, to
Anthropic. If the chat uses one of your own keys (Vela Pro), they go directly to that provider instead, as described in
"Your own AI keys". If you don't send them, they never leave your PC. If you send them, they are saved with the chat on your
PC, like other attachments.

**Your choice.** Before the first use, Vela tells you what it sends and where, and reads nothing until you allow it.
You can turn Screen Awareness off at any time in Settings → AI → Use Screen Awareness.

**What it never reads.** Vela's own windows, password managers, Windows sign-in prompts, private browsing windows,
and windows that ask Windows not to be captured.

A screenshot can show other people's information, such as names in an email. Send it only if you may share it.

### Your device id and credits

There is no sign-in. Vela AI gives credits to each PC, so Vela creates a pseudonymous device id for this PC. It is
derived from Windows' machine id (MachineGuid) with a one-way function specific to Vela, so it can't be turned back
into the machine id or matched with ids that other apps derive from it. If the machine id can't be read, Vela uses
the id it saved earlier, or a random id.

When this PC first uses Vela AI or shows its balance, Vela sends the device id, the app version and the Windows build
to our server, which replies with a device token. Vela stores the token encrypted on this PC (or only in memory, if
Windows encryption isn't available) and sends it, with the app version, with every Vela AI request and whenever it
shows the balance. Our server doesn't store the app version or the Windows build.

Our server stores, for each device:

- the device id, and whether it is registered or blocked;
- the credits spent each week, and the credits reserved by requests still running;
- for about a day, the ids of finished requests, so that no request is charged twice;
- when the PC last used Vela AI, including showing its balance;
- the times of declined requests, and a pause, if there is one;
- the two hashed forms of the device id (the one in our logs and the one Anthropic receives), in an index that lets
  us find the device's record from them, for example to block a PC that Anthropic reports. The index holds no device
  ids.

From these records our server also makes two kinds of counts without any id: how many devices registered each day, and
how many devices spent anything in a week and passed 10%, 25%, 50%, 75%, 90% and 100% of their weekly credits. Each
count holds only the day or the week, the step and the weekly credits at the time, never a device id, a hash or what a
device spent, so it can't be linked to a PC. We use them to set fair credit limits (legitimate interest, Art. 6(1)(f)).
They are made whether or not usage statistics are on, because they use only what our server already has, and they are
kept for three months.

**Delete My Vela AI Data** (Settings → Beta, or Settings → AI) deletes this PC's record on our server at once,
including its usage counters, its declined requests and its entries in the index. Two things remain, so that
deleting can't be used to get around limits: the amount of credits spent this week, as a single number, until the
week ends; and a block or a pause, if there is one (a pause until it ends). Your chats on this PC are not affected.
The next time you use Vela AI, this PC registers again, which counts as a new device toward your network's limits.
Deleted data can remain in Cloudflare's storage recovery history for up to 30 days.

### Vela Pro: buying and licenses

This applies once Vela Pro is for sale.

**Buying.** Vela Pro is sold by **Paddle** (Paddle.com Market Limited), which is the merchant of record: it takes the
payment, charges sales tax and sends the receipts. When you buy, you give your name, email address, country,
payment details and, where needed, your tax id to Paddle, under [Paddle's privacy policy](https://www.paddle.com/legal/privacy).
Paddle is an independent controller of that data. We never see your payment details or postal address.

**From Paddle we receive** the ids of your subscription, customer account and transactions, the subscription's status
and dates (when it renews, ends or is paused, a failed payment), and refunds and chargebacks. We use them to issue and
end your license (contract, Art. 6(1)(b)).

**Your license key.** Our license server makes a random license key and shows it once on the checkout's success page.
It also emails it to you: for that it reads your email address from Paddle once, and sends the email through
Cloudflare's email service. It then keeps only a keyed hash of the address (an HMAC with a secret key), so that
**Resend Key** can send a new key to the address you type if it matches. Our server never stores a key itself, only
its keyed hash (of the key from the purchase and of the last keys Resend Key sent, 5 at most); until the key has been emailed (and for an hour after, so the success page can show it again) it is
kept encrypted, for 7 days at most.

**Activating a PC.** When you activate the key, Vela sends the key, this PC's pseudonymous device id (see Your device
id and credits), the app version and the Windows build to our license server. It stores, for the license: the device
ids of up to 3 PCs with the dates each was activated and last checked, and for 30 days the PCs added (to limit how
often a key moves between PCs). Our license server doesn't store the app version or the Windows build. It sends
back a signed license token, which Vela stores encrypted on this PC and renews about once a day. With Vela Pro, Vela
AI requests carry this token, so our server can apply Pro's credits, which belong to the license and are counted for
all its PCs together.

**Abuse protection.** Failed activations are counted per network under a keyed hash of the IP address for 2 days,
and Cloudflare limits how many requests one network can send (legitimate interest, Art. 6(1)(f)).

**Removing a PC.** Deactivating a PC in Settings → Account removes its device id from the license at once.

**Notices about your subscription.** When we must tell you about a change to Vela Pro, its price or its terms, or
about your license (for example before we end it), we read your email address from Paddle at that time and email you
through Cloudflare Email Service, as with your key (contract, Art. 6(1)(b); legal obligation, Art. 6(1)(c), where the law requires the notice). We don't store the
address for this. We send no marketing emails.

### Our website

**Visiting.** Cloudflare hosts our website, vela.ferrate.app, and processes your IP address and standard request data
(such as the page you ask for, your browser and the time) for us, to deliver the website and protect it (legitimate
interest, Art. 6(1)(f)). We have turned the website's logs off, so we keep nothing about your visit. The website sets
no cookies, runs no analytics and loads nothing from other sites, except Paddle's checkout when you choose to buy.

**Downloading.** The Download buttons link to the installer on GitHub, which receives your IP address and standard
request data when you download, under the GitHub Privacy Statement (see Updates).

**Buying.** The Pricing page loads Paddle's checkout script (Paddle.js) from Paddle only when you click Subscribe, or
when you open a payment link from Paddle. From then on, Paddle receives your IP address, standard request data and
what you enter at checkout, as an independent controller under
[Paddle's privacy policy](https://www.paddle.com/legal/privacy), and its checkout may store data in your browser, for
example to prevent fraud. See "Vela Pro: buying and licenses" for the purchase itself.

**Showing your new key.** Before the checkout opens, the page makes a random claim code and keeps it in that browser
tab (its session storage, which is cleared when you close the tab). The checkout carries only a one-way hash of the
code, which our license server keeps with your new key. After you pay, the page also keeps the Paddle transaction id
in the tab and sends both to our license server, vela-license.ferrate.app, which shows the key once the code matches
(contract, Art. 6(1)(b)). The page never stores the key.

**Resend Key.** The address you type is sent to our license server. It compares the address's keyed hash with the
licenses' and, if it matches a live license, emails a new key to it (contract, Art. 6(1)(b)). To limit how often one
address can ask, it counts the requests for each address per day under that keyed hash, and deletes the counts within
2 days (legitimate interest, Art. 6(1)(f)). The page answers the same whether or not the address matched.

### Your IP address

Every connection reveals your IP address. Our server uses it only to prevent abuse, for example to limit how many
new devices one network can register and how many free credits one network can use each week.

Our server never stores your IP address. It stores only a keyed hash of it (an HMAC with a secret key). IPv6
addresses are grouped by their first half (/64), and everyone sharing an address or a /64 counts as one network. Under
that hash it keeps the times of new-device registrations for 30 days, a per-minute request counter and the network's
credit spend for the week. It deletes all of them once they have expired, within about a month of the network's
last use of Vela AI.

Cloudflare, which hosts our server, processes connection data, including your IP address, to deliver and protect the
service. We have turned off Cloudflare's request logs for our server.

### Anonymous usage statistics

Usage statistics are **off unless you turn them on**: in Welcome, in Settings → Privacy, or when Vela asks once in
the launcher after a few days of use, if you didn't answer in Welcome (ignoring that question leaves them off). While they
are on, Vela sends a small report once a day, to show us which features people use, whether they keep using Vela,
and what goes wrong. It contains:

- the app version and update channel;
- the Windows build, processor architecture and display language;
- the interface style and theme;
- roughly how long ago Vela first started on this PC, in steps (for example "7 to 13 days");
- on a day you used Vela: whether it was this PC's first day of use that week and that month, and on how many of the
  last 7 days you used it;
- how many times each built-in feature was used that day;
- how many times extension commands were used, as one number for all of them;
- how many extensions are installed (not which ones);
- how many times the launcher opened; what kind of result you picked, such as an app, a command or a calculator
  answer (never which one); how you started it (from the launcher, by alias, by hotkey or by link); and how many
  times you closed the launcher without picking anything, by what it showed (nothing typed, an answer, results, or
  nothing found);
- how many AI requests were made from each part of the app;
- how many times each error code occurred.

It contains no install id, no device id and no content: no searches, clipboard contents, files or prompts, and no names
of the apps, files or anything else you pick. To tell a first day of use and count the days, Vela keeps on this PC the
week and month of its last day of use and the days of use of the past week; they are deleted with the counts when you
turn usage statistics off. Our endpoint doesn't read, hash, store or log your IP address. Each report is stored as
separate rows, without a report id: one with the app and PC facts, and one for each count or day fact with only that
fact, the day, the app version and the update channel, so the rows can't be joined back into one PC's report. They are
kept for three months. Reports for days when Vela couldn't send them are sent later.

Counting on your PC and sending the reports from it need your consent, which you give by turning usage statistics on
(Art. 5(3) of the ePrivacy Directive; in Poland, art. 399 of the Electronic Communications Law). The reports
themselves are anonymous, so once we receive them they aren't personal data.

You can turn usage statistics off at any time in **Settings → Privacy**. Vela then sends nothing more and
deletes the counts it hadn't sent. While they are off, Vela doesn't count anything. **Show What's Sent**, in the same place, shows the last report exactly as it was
sent. Because reports carry no id, we can't link a report to you or delete one person's reports.

### Updates

Vela checks GitHub for a new version shortly after it starts and then about every 6 hours while it runs, and
downloads it if Download Updates Automatically is on (Settings → About) or when you choose to update. GitHub, Inc.
receives your IP address and standard request data, under the
[GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### Currency and cryptocurrency rates

So that currency conversions answer at once, Vela fetches the latest currency rates from api.frankfurter.dev
(Frankfurter) when the launcher loads (normally when Vela starts), unless it already has rates from the last 6 hours,
and when you choose Refresh Currency Rates. Vela sends a fixed request for the latest USD-based rates, with no other
parameter; Frankfurter receives your IP address and standard request data.

When you look up a coin or a price history, Vela fetches directly from your PC (current cryptocurrency rates with a
fixed USD-based request, price history with the currency or coin codes and dates):

- cryptocurrency rates from api.coinbase.com and price history from api.exchange.coinbase.com (Coinbase);
- currency price history from api.frankfurter.dev (Frankfurter, based on European Central Bank rates).

These requests contain no other data from you. Each provider receives your IP address and standard request data, under
its own privacy policy. We don't receive any of it.

### Weather

When you look up the weather in the launcher ("weather", "paris weather", "will it rain tomorrow"), Vela asks our
server for the forecast. The request is sent once you stop typing and contains only the place's latitude and
longitude, rounded to two decimals (about 1 km). Our server gets the forecast from api.met.no, run by the Norwegian
Meteorological Institute (MET Norway), a public body in Norway, and sends MET Norway only those rounded coordinates and
Vela's name, which MET Norway's terms ask every app to give. MET Norway never receives your IP address or anything
else about you with these requests. (The card's **Open Forecast in Browser** and **Data from MET Norway** actions open
Yr's and MET Norway's websites in your browser, like any other link.)

Our server keeps each forecast in Cloudflare's cache, under its rounded coordinates only, for up to a day, so everyone
asking for the same place gets the same copy until MET Norway's update time (at least 30 minutes in the Nordic
countries and 3 hours elsewhere, as MET Norway's terms require). It doesn't log
these requests or store your IP address. To stop one network from flooding the service, it counts weather requests
per network for one minute under the same keyed hash of your IP address that Vela AI uses (see "Your IP address"),
in Cloudflare's rate limiter. Cloudflare, which hosts our server, sees your IP address and the rounded coordinates
while delivering the request. The most recent forecasts are also kept on your PC, so the last one can be shown when
you are offline or our server can't be reached.

Places are found in a list included in Vela, and sunrise and sunset are computed on your PC: neither sends anything.
When a search names no place, Vela uses the city of your Windows time zone, or the place you choose in Settings →
Weather. Vela never uses your IP address or Windows location services to find where you are.

### Your public IP address

Answers about this PC in the launcher (battery, storage, uptime, Wi-Fi, local IP address, memory, processor, Windows
version, displays) and date answers are worked out on your PC and are not sent anywhere. The one exception is your
public IP address: your PC can't know it, so when you ask for it (for example by typing "public ip"), Vela sends one
fixed request with no parameters, cookies or identifiers to https://1.1.1.1/cdn-cgi/trace (or, without an IPv4
connection, to Cloudflare's IPv6 address for the same service). Cloudflare, Inc. receives your IP address and standard
request data and answers with the address it sees and its country code, which Vela shows and keeps in memory for a
minute; it isn't stored. Cloudflare processes this request as an independent controller under the
[Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/). We don't receive any of it.

### Images shown by extensions

Extensions with network permission can show images from any https address. Vela fetches each image from your PC, so
the website hosting it receives your IP address and standard request data. When an extension shows a website's icon,
Vela may fetch it from Google's favicon service, which receives the website's domain name (for example
`example.com`), your IP address and standard request data, under
[Google's Privacy Policy](https://policies.google.com/privacy).

### Extensions, MCP servers and links

Extensions and MCP servers are made by others, not by us. An extension with network permission, or an MCP server you
add, can send data to its own services, under their own terms and privacy policies, which we don't control. Review
them before you install. When an extension asks AI, that request goes through Vela AI as described above.

Links you open from Vela open in your browser, and the websites you visit handle your data under their own policies.

## Who receives data

We don't sell your data or share it for advertising. These providers process data for us as processors, under data
processing agreements:

| Provider | Purpose | Location |
|---|---|---|
| Cloudflare, Inc. | Hosts our server, its storage and usage statistics, and our website vela.ferrate.app; once Vela Pro is for sale, also our license server and the license key email | Global network; company in the USA |
| Anthropic (Anthropic Ireland, Limited, and Anthropic, PBC) | Runs the Claude models, web search and web fetch for Vela AI | USA and other countries |

These receive data directly from your PC and process it as independent controllers under their own privacy
policies: Paddle (once Vela Pro is for sale: the purchase, as merchant of record, and its checkout on our
website), GitHub (updates and the installer our website links to), Frankfurter and Coinbase (rates), Cloudflare (the public IP address lookup), Google and the websites extensions show images from, and the services of extensions and MCP servers you
install. With Vela Pro, the AI provider you use with your own key receives your requests directly from your PC and
handles them under your agreement with it, not for us.

We may also disclose data where the law requires it.

## Transfers outside the EEA

Cloudflare and Anthropic process data in the United States and other countries outside the European Economic Area.
These transfers are protected by:

- **Anthropic:** the European Commission's Standard Contractual Clauses in Anthropic's Data Processing Addendum;
- **Cloudflare:** the EU-U.S. Data Privacy Framework, under which Cloudflare is certified, and the Standard
  Contractual Clauses in Cloudflare's Data Processing Addendum.

You can ask us for a copy of these safeguards at contact@ferrate.app.

## How long we keep data

| Data | Kept |
|---|---|
| Prompts, attachments and answers (our server) | Not stored; passed through only |
| Prompts, attachments and answers (Anthropic) | Up to 30 days; up to 2 years if flagged for a Usage Policy breach |
| Device record (device id, status, credits, last use, hashed ids) | Until you delete it with Delete My Vela AI Data, or 12 months after this PC last used Vela AI or showed its balance. A block stays until we lift it |
| This week's spent credits after Delete My Vela AI Data (one number) | Until the end of the week |
| A device's weekly credit spend | Deleted at the PC's next Vela AI use after the week ends, or with the record |
| Times of declined requests | Deleted at the PC's next Vela AI use after 24 hours, or with the record; a pause lasts 24 hours |
| Ids of finished requests | About 1 day |
| Hashed IP counters | Until they expire, within about a month of the network's last use |
| Cached weather forecasts (rounded coordinates and the forecast, nothing about you) | Up to 1 day |
| Server logs (no content, no IP address) | Up to 7 days, under Cloudflare's log retention |
| Alert emails to us (amounts spent, error codes, the hashed id of a paused PC) | Up to 90 days |
| Emails you send us | As long as needed to answer and to defend legal claims |
| Usage statistics, and our server's counts of registrations and weekly credit use | Three months |
| Once Vela Pro is for sale: the license (Paddle's subscription and customer ids, status and dates, refunds and chargebacks, the key's and the email's keyed hashes) | While the subscription lasts, then 6 years after it ends, while claims about it can be made (art. 118 of the Polish Civil Code); then deleted |
| Your email address for a notice about your subscription | Not stored; read from Paddle when we write to you |
| A PC on a license (device id, activated, last checked) | Until it is deactivated, or with the license |
| A new license key, encrypted, with the transaction id and the hash of the success page's claim code | Until it has been emailed and an hour has passed, 7 days at most |
| PCs added to a license; failed activations per hashed network; Paddle event ids | 30 days; 2 days; 90 days |
| A Pro license's weekly Vela AI credit spend (our Vela AI server, under a keyed hash of the license id, with the reservations of running requests) | Until the week has ended |
| Resend Key requests per address (a daily count under the address's keyed hash) | Up to 2 days |
| Visits to our website (Cloudflare) | Not logged or kept by us |
| The claim code and transaction id on the website's success page | In that browser tab, until you close it |
| Data on your PC | Until you delete it |

## Your rights

Under the GDPR, you have the right to:

- **access** the personal data we hold about you and receive a copy;
- **rectify** it if it is inaccurate;
- **erase** it;
- **restrict** its processing;
- **object** to processing based on our legitimate interests;
- **data portability**: to receive the personal data you provided to us in a structured, commonly used and
  machine-readable format and to transmit it to another controller or, where technically feasible, to have us transmit
  it directly to that controller, where we process it by automated means on the basis of your consent or a contract
  (Art. 20).

To exercise them, write to **contact@ferrate.app**. We reply without undue delay and in any case within one month of
receiving your request. Where needed, taking into account the complexity and number of requests, we may extend this by
two further months; if we do, we'll tell you, with the reasons, within one month of receiving your request (Art. 12(3)
GDPR).

**Deleting your data yourself.** Use **Delete My Vela AI Data** on the PC concerned. It proves that it is that PC with
the PC's device token and deletes its record on our server at once (see "Your device id and credits"). Data on your
PC is deleted when you delete it in Vela or remove `%APPDATA%\Vela`.

**Identifying you.** There are no accounts, so we can't find your data by name or email address. (Once Vela
Pro is for sale: we can find your license from the email address you bought it with, by its keyed hash, or from
your license key.) We can't identify you
from hashed IP counters, or from a device record until you show which PC it belongs to. Where we can demonstrate that
we can't identify you in such data, the rights in Art. 15 to 20 GDPR apply if you give us additional information that
lets us identify you in them (Art. 11(2) GDPR). For this PC's Vela AI device record, the app does this for you: Delete
My Vela AI Data uses the device token to authenticate the deletion request for that PC's record. For other requests,
write to us from the PC concerned or tell us how to identify the record, and we may ask you to confirm the request
from that PC. If we still can't identify your data, we'll tell you where possible. Usage statistics are anonymous and
carry no id, so we can't find or delete one person's statistics.

We handle requests for data that Anthropic and Cloudflare process for us. For data that GitHub, the rate providers,
Google and other independent providers hold, contact them directly.

**Complaints.** You can lodge a complaint with a supervisory authority, in particular in the EU member state of your
habitual residence, your place of work or the place of the alleged infringement (Art. 77 GDPR). In Poland, that is the
President of the Personal Data Protection Office (Prezes Urzędu Ochrony Danych Osobowych),
[uodo.gov.pl](https://uodo.gov.pl).

## Automated decisions

We don't make decisions about you based solely on automated processing that produce legal or similarly significant
effects. Vela AI's automatic limits, such as a network's weekly limit or the 24-hour pause after declined requests,
only pause free AI use for a time. Blocking a PC is decided by us, not automatically. Write to us if you believe a
pause or a block was wrong.

## Children

Vela is for adults aged 18 or older. We don't knowingly process data of anyone under 18. If you believe a minor has
used Vela AI, write to us and we'll delete what we can.

## Security

Our server runs on Cloudflare and is reached over encrypted connections (HTTPS). Its keys are stored as encrypted
Cloudflare secrets. Device tokens are signed by our server and stored encrypted on your PC. No system is completely
secure. If a breach occurs, we'll notify the supervisory authority and affected people as the GDPR requires.

## Our responsibility

We are responsible for our processing of your data as described in this policy. What you choose to send to Vela AI,
your own AI providers, extensions, MCP servers or other services is your decision. Independent providers, such as
GitHub, the rate providers, Google, the AI providers you use with your own keys, extension and MCP server authors and
websites, are responsible for their own processing, and so is Anthropic for processing it does under its own terms.

## Changes to this policy

We may update this policy, for example when Vela adds features, when the beta ends or when the law changes. The date
at the top shows the current version. We'll announce significant changes in Vela or in the release notes before
they take effect.

## Contact

Marcin Wojtyniak, trading as Ferrate · Poland · **contact@ferrate.app**
