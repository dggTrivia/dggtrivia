# dggTrivia

Community voting and trivia for streams, with a shared host console, audience website and OBS stage.

[Open dggTrivia](https://play.dggtrivia.workers.dev) · [Host controls](https://play.dggtrivia.workers.dev/host)

Games include Best Of Movies, Best Of Music, Movie Arcade, DGG Quiz, Millionaire companion, Read the Room, Movie Themes and DGG Games.

## Play or host

Viewers sign in on the website or participate in DGG chat when the host enables it. Approved hosts control the show from the website and add their private stage link as a Browser Source in OBS at 1920 × 1080.

Hosting with website answers requires only the website and OBS. Hosting with DGG chat answers also uses the small helper below. Install it on the PC that will stay online during the show.

## Download the DGG chat bridge for Windows

[**Download the Windows chat bridge ZIP**](https://github.com/dggTrivia/dggtrivia/raw/refs/heads/main/downloads/dggtrivia-chat-bridge-windows.zip)

**Preview release.** This download uses the new temporary host authorization flow. The matching website update has passed local release checks but has not yet been deployed. Until that update is live, continue using an already configured private bridge. The ZIP alone cannot enable the new connection flow on the current hosted version.

1. Install **Node.js 22.13 or newer** if it is not already installed. Use the [official Node.js download page](https://nodejs.org/en/download).
2. Download the ZIP above and choose **Extract All**.
3. Open the extracted folder and double-click **`Start-DGG-Chat-Bridge.cmd`**.
4. Keep that window open. Open the [host page](https://play.dggtrivia.workers.dev/host) and sign in with an **approved DGG host account**.
5. Click **Connect DGG chat**. If your browser asks for local-network access for the website, allow it.
6. Wait for **DGG chat connected**, then set up and start the game.

The helper package includes its dependencies. You do not need to clone this repository, install the game project, or run `npm install`.

The helper reads public DGG chat and forwards eligible answers to the website. It does not post to chat or ask for your DGG password. The ZIP contains no private site key. Temporary authorization is held in memory and lasts up to 12 hours. Connect again after it expires.

Only one host PC needs to run the bridge for this shared game room. Viewers do not install it.

## Restarting and troubleshooting

- **After restarting your PC** — run `Start-DGG-Chat-Bridge.cmd` again before clicking Connect.
- **Connect does nothing** — check that the helper window is open and shows it is ready. The website cannot launch a program that is not running on your PC.
- **Node is missing or too old** — install or update Node.js, then reopen the launcher.
- **Port 5175 is in use** — an older Host Tools copy may already be running. Keep using that copy, or close it before opening this download.
- **Host sign-in is denied** — ask the site owner to approve your verified DGG account. Signing in as an ordinary player does not grant host controls.
- **Website-only show** — select Website input. The bridge is optional for this mode.
- **OBS audio** — use the private stage link from OBS link settings. Enable browser-source audio and verify the mixer meter during a song preview.

## Files in this repository

- `downloads/` contains the portable Windows ZIP.
- The ZIP includes readable helper source and the WebSocket dependency license.

The game runs at the hosted website above. This repository currently distributes its host helper and setup instructions.

## Running against your own site

If you maintain a separate compatible dggTrivia deployment, change `site.json` in the extracted helper to your website's HTTPS origin. That deployment must include the new bridge-session and verification endpoints. Sign in on that website with an approved host account and use its Connect button. Each deployment has its own game state and authorization.
