# HorizonOS

HorizonOS is a companion app for Star Citizen, by Apex Starcomm. It gives
you radio with range on Link Protocol, our own voice network, plus a live
star map, blueprints, mining and trade runs on a second screen, and an
overlay over the game.

This repository holds the builds and their release notes. What HorizonOS
does, with screenshots and tutorials, is at
[horizonos.space](https://horizonos.space).

## Download

Get HorizonOS from **[horizonos.space](https://horizonos.space)**. Its
download buttons always give you the current build.

Install it on the PC that runs the game: Windows 10 or 11, 64-bit. You
sign in once with your UCI account, the Apex Starcomm sign-in, from the
app. The screen can stay on a second monitor, or run on another Windows or
Linux computer or a tablet on your network, paired with a six-digit code.
Each build also comes as a Linux AppImage.

HorizonOS updates itself, with the release notes shown in the app. Every
build is also listed under
[Releases](https://github.com/apexstarcomm/horizonos-releases/releases),
and what changed in each one is in [CHANGELOG.md](CHANGELOG.md).

## Stable and PTB

There are two channels. They install side by side under their own names,
so running one never disturbs the other.

- **PTB**, the Public Test Build. New features land here first, with the
  occasional rough edge. Installs as HorizonOS PTB and updates itself when
  a new PTB ships.
- **Stable**, the build to run for a session that matters. Every stable is
  a PTB build that was tested and then promoted. Installs as HorizonOS and
  updates itself when a new stable ships.

The first stable build has not shipped yet. Until it does, the PTB is the
build to run.

The releases named `ptb` and `stable` are not versions. Each always holds
the newest build of its channel, and installed copies check it for
updates.

## Version numbers

A version is the date the build was made, in UTC: year, month, day.

| Version | Meaning |
|---|---|
| `2026.12.1-ptb` | The PTB made on 1 December 2026 |
| `2026.12.1-ptb.2` | A second PTB made the same day |
| `2026.12.1` | A stable made on 1 December 2026 |

Builds before 25 November 2026 were numbered `0.3.0-ptb.N`. Every dated
build is newer than all of them.

## Help

Support is on the [Apex Starcomm Discord](https://discord.gg/yHFEjcmnaB),
not in this repository's issues.

- A question, or something that is not working: ask in **#help**.
- A bug or an idea for a feature: post it in **#bugs-and-ideas**.
- Anything private or about your account: open a ticket in
  **#create-ticket**.
