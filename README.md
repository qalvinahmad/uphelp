# UpHelp

**A neighbourhood help board.** Post a request ("borrow jumper cables", "pick up medicine for me", "lost cat"). Neighbours in your circle offer help, you choose the most helpful reply, and the helper earns points.

A Flutter app for Android, iOS and the web. The source code lives in a private repository; this repository is the showcase.

**Web demo:** https://uphelp-ivory.vercel.app

![UpHelp promo](assets/promo.gif)

## Features

- **A board per circle.** Join circles by place (housing estate, campus, market) or by topic (tech, study, parents). The board puts the requests that most need help first: urgency, no replies yet, upvotes from neighbours, point rewards and age.
- **Tear-off cards.** Each request is a pinned note with "Help" tabs. Missing tabs show how many offers have come in.
- **Ask for help.** Add a title, a short story, a category, urgency (relaxed, today, urgent), a circle and an optional point reward. The reward is returned if the request is deleted before anyone helps.
- **Replies, upvotes and "most helpful".** The owner picks one best reply. That helper gets 10 points plus the reward, and every upvote gives 1 point.
- **Safe from the start.** People use pseudonyms (fruit + colour). Phone numbers in titles, stories or replies are rejected. There is guidance on meeting in public places, and a report button that hides a request immediately.
- **Profile.** Levels (New neighbour, Helper, Go-to, Community pillar), helping streak, point history, and your requests and help given.
- **Leaderboard, notifications and dark mode.**

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshots

Taken from the release web build. The interface is in Indonesian.

**Desktop**

| | |
|---|---|
| ![](assets/screenshots/d-1-onboard.png) | ![](assets/screenshots/d-2-board.png) |
| ![](assets/screenshots/d-4-replied.png) | ![](assets/screenshots/d-5-compose.png) |
| ![](assets/screenshots/d-8-leaders.png) | ![](assets/screenshots/d-10-profile.png) |
| ![](assets/screenshots/d-dark-2-board.png) | |

**Phone**

| | | |
|---|---|---|
| ![](assets/screenshots/m-2-board.png) | ![](assets/screenshots/m-3-detail.png) | ![](assets/screenshots/m-7-sim.png) |
| ![](assets/screenshots/m-10-profile.png) | ![](assets/screenshots/m-dark-2-board.png) | ![](assets/screenshots/m-dark-8-leaders.png) |

## Demo mode

There is no server yet. Data is stored on the device. Sample neighbours and replies are simulated, and the app says so on the welcome screen and on the leaderboard.

## Built with

Flutter, Dart, Material 3, shared_preferences, Bricolage Grotesque typeface (SIL OFL). Rule logic and storage are covered by unit tests.

## Status

Version 1.0.0 · Android, iOS, Web
