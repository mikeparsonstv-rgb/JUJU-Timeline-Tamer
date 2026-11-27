# JUJU Timeline Tamer — downloads (beta)

For the job that arrives as one exported offline and nothing else: drop the file in, and JUJU Timeline Tamer reads what the export says about its own sources and rebuilds the cut from that. You get an event list in EDL order, a Premiere XML with the candidates stacked, and a report that says which projects and shots to ask for.

**[Download the latest version](https://github.com/mikeparsonstv-rgb/JUJU-Timeline-Tamer/releases/latest)**. Open the downloaded `.zip` (or `.dmg`), then drag JUJU Timeline Tamer to Applications.

## Requirements

- A Mac with macOS 26 or later.
- The offline as it was exported from Premiere Pro or Media Encoder, with its metadata left on. A re-encoded copy has nothing to read.

## What it gives you

- **The event list**, in CMX 3600 field order: source name, channels, source in and out, record in and out, speed, frames.
- **A Premiere XML**: every candidate stacked, the offline on the top track, missing shots as offline placeholders.
- **A session report (PDF)**: the Premiere projects behind the cut, the cut in pictures, the shots wanted, the file check.
- **A shots wanted list (CSV)**: the sources that are not on your Mac, with reel, timecodes and handles.

## Privacy

Nothing leaves your Mac. The offline and its sources are only read, never changed, and the app collects no data. The only network request it makes is the daily update check against `appcast.xml` in this repository.

## Updates

Updates install from inside the app, from **JUJU Timeline Tamer → Check for Updates…**. The app also checks once a day. Each version is signed with Developer ID and notarised by Apple.

## Beta testers

This is a beta for invited testers, and it has been proved on one master so far. If something doesn't look right, please send the session report PDF and a note of what you expected.

## Third-party components

- Sparkle 2 (MIT), for in-app updates.

Adobe, Premiere Pro and Media Encoder are trademarks of Adobe.

© 2026 JUJU VFX. All rights reserved.
