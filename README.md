<!-- ## Warning: Project is not being maintained!
**The original maintainer doesn't own the device to maintain this repo anymore thus this repo is archived, contact us on [Suwayomi discord](https://discord.gg/DDZdqZWaHA) if you want become a maintainer ^^** -->

# Self-hosted sources for Paperback (Tachidesk + Komga)

Two Paperback 0.8 sources in one repository: **Tachidesk** (search and read live through a Suwayomi server) and **Komga** (read chapters saved on a Komga server). Details of this fork are at the bottom. The Tachidesk part below is the original project's README.

## Tachidesk extension
<img src="https://user-images.githubusercontent.com/47613715/230618874-1d8bef58-382a-483e-9a4d-377714648965.png" alt="drawing" width="200"/>

This  [Paperback](https://paperback.moe/) extension lets you use Tachiyomi extensions on iOS!
[Tachidesk](https://github.com/Suwayomi/Tachidesk-Server) is a rewrite of [Tachiyomi](https://tachiyomi.org/) for the Desktop, this extensions queries a  Tachidesk instance to retrieve content.

## Notice
<b>Since iOS 18, Suwayomi-Server MUST be served through HTTPS.</b>

## Setup
-   Setup a Tachidesk server by following this [guide](https://github.com/Suwayomi/Tachidesk-Server#downloading-and-running-the-app).
- Make sure the instance is available through the browser by connecting to the server ip:port (usually runs on port 4567)
- Head to Tachidesk extensions page and install your favorite extensions.
- Now install the this extension on your iOS device by clicking [here](https://suwayomi.github.io/tachidesk-paperback-ext/)
- On Paperback head to Tachidesk extension settings and set the server ip:port (ex: http://192.168.1.10:4567)
- All set! you can now enjoy Tachiyomi extensions on iOS

### How to report a Bug
1) Open an Issue [here](https://github.com/Suwayomi/tachidesk-paperback-ext/issues/new) on Github, describe in details the error and how to reproduce it and attach a log exported from paperback (preferred way).
2) You can message me on Discord at Alles#8932
3) You can message me on [Telegram](https://t.me/Alz_8bit) 

##### Credits
- [AlexZorzi](https://github.com/AlexZorzi) repo author
- [ofelizestevez](https://github.com/ofelizestevez) for the active help on this repo and for the 0.8 upgrade
- [xOnlyFadi](https://github.com/xOnlyFadi) for the active help on this repo
- [TheNetsky](https://github.com/TheNetsky) for the technical help
- Paperback Team for the awesome platform
- Tachidesk Team for the fantastic API
- Tachiyomi Team and Community for the content sources

## This fork: two sources in one repository
- **Tachidesk**: search and read live through Suwayomi (with parallel search, a per-source search timeout, and chapter errors shown instead of an empty list).
- **Komga**: read chapters already saved on a Komga server. This is a copy of the official `Paperback` source from
  [paperback-ios/extensions-default](https://github.com/paperback-ios/extensions-default) (branch `0.8`, GPL-3.0), renamed to `Komga` so it does not clash with the
  built-in source of the same name. The only changes are the rename (source id/name and the id check used for read-progress sync) and the description.
  Original authors: Lemon, Faizan Durrani and the Paperback team.

Add this repository once in Paperback to get both:
`https://wahabji.github.io/paperback-selfhosted-sources/`

## Version history of this fork
Bump the `version` in `src/TachiDesk/TachiDesk.ts` (or `src/Komga/Komga.ts`) on every change, so Paperback shows an update and you can tell which build you have.
- **Tachidesk 3.1.1**: Test Server now reports in plain words (server working + version, authenticated as <user>, number of sources, or why it failed); every settings object (buttons, inputs, sections, forms, not only bindings) is held, to stop "JSManagedValue was released" popups, e.g. when pressing Test Server.
- **Tachidesk 3.1.0**: search all sources in parallel with an 8 s per-source timeout; request limit 12/s; chapter errors shown instead of an empty list; chapters fetched when none are stored; Server Settings no longer throws on a rejected login; settings objects kept alive.
- **Tachidesk 3.0.0**: upstream version this fork started from.
- **Komga 1.3.1**: copy of the official `Paperback` source (same version), renamed to Komga.
