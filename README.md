# Lumen Missae

A free, Latin-first companion for the Traditional Latin Mass (1962 Missal), for iPhone and iPad, by Luminae Crown Studio LLC. It is written for people who are new to the Latin Mass.

## Features
- **Today:** the feast, liturgical color and season, the Epistle, Gospel and Collect, daily prayers and the day's Rosary.
- **Mass:** the Order of Mass with the day's texts, in Latin and English, with posture and "what's happening" notes, a jump menu and Pew mode.
- **Prayers:** essential and daily prayers, prayers from the Mass, search, favorites and a bead-by-bead Rosary.
- **Calendar:** each day in its liturgical color, from December 2026 through 2036.
- Home Screen and Lock Screen widgets, and an optional daily reminder.
- Wide layouts for iPad and iPhone Duo.

Everything runs on the device: no network calls, accounts, analytics, ads or third-party packages.

## Requirements
- iOS 18 or later
- Xcode 16 or later (most recently built and tested with Xcode 27.2)
- Swift 6

## Run it
1. Double-click `LumenMissae.xcodeproj`.
2. Pick an iPhone or iPad simulator at the top and press Command-R.
3. Press Command-U to run the tests.

## Run it on your iPhone
1. Click the blue project icon, then **Signing & Capabilities**.
2. Choose your Team for **LumenMissae** and **LumenMissaeWidget**.
3. If a bundle ID is taken, change it on both. The widget's must start with the app's.

## Project layout
| Folder | Holds |
|---|---|
| `App/Core` | Models, loader, Mass assembler, calendar and Rosary logic |
| `App/Support` | App state, reminders, saved data and fonts |
| `App/Features` | Screens |
| `Widget` | The feast widget |
| `Shared`, `SharedResources` | Code, colors and calendar used by the app and widget |
| `Resources` | Liturgy JSON, fonts, assets, privacy manifest and notices |
| `Tests` | Unit tests |
| `Docs` | Data format, release checklist and text issues |

Xcode picks up new files in `App`, `Shared`, `Widget` and `Tests` by itself, so don't edit `project.pbxproj` by hand.

## Liturgical text
The text comes only from the JSON in `Resources` and `SharedResources`. Don't write, translate or correct it in code. Log anything missing or wrong in [Docs/TEXT_ISSUES.md](Docs/TEXT_ISSUES.md). The data format is described in [Docs/DATA.md](Docs/DATA.md).

## Sources and licenses
- Texts and calendar data are adapted from the [Divinum Officium Project](https://github.com/DivinumOfficium/divinum-officium) (MIT License).
- EB Garamond typeface by Georg Duffner (SIL Open Font License 1.1).

Full notices are in `Resources/ThirdPartyNotices.txt`.

## Privacy
The app collects no data. See [PRIVACY.md](PRIVACY.md).

## Before release
See [Docs/RELEASE_CHECKLIST.md](Docs/RELEASE_CHECKLIST.md). The English text rights and a priest's review come first.
