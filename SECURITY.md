# Security

## Reporting a vulnerability

Please don't report security problems in public issues. Report them privately on GitHub:

1. Open [Report a vulnerability](https://github.com/ravenflake/vela-releases/security/advisories/new) (the
   Security tab of this repository).
2. Describe the problem, the Vela version, your Windows version and the steps to reproduce it.

Only the maintainer can see the report. You'll get an answer there, and you'll be credited for the finding if you
wish.

If you can't use GitHub, write to **contact@ferrate.app**. Leave out exploit details until we reply, and we'll agree
on a private way to send them.

## Scope

For example:

- a `vela://` link, web page or file that makes Vela run code, open something or send data without asking;
- a way for an extension, a script or an AI tool to get past an approval Vela asks for;
- passwords, tokens or clipboard history that Vela stores becoming readable by another Windows user;
- the updater accepting a file it shouldn't;
- a way to use Vela AI beyond its limits, or to reach another PC's data on the Vela AI server.

Extensions and Script Commands run with your Windows user's rights by design. Problems in a third-party extension
belong with its author.

Test only on your own PC. Don't access other people's data, and don't disrupt or overload the Vela AI service. If you
find a problem on the server, stop and report it.

## Supported versions

Security fixes go into the latest version only. Updates usually install automatically, but please make sure you're
up to date (Settings → About → Check for Updates) before you report.
