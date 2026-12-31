# Relay

Relay runs a short-form video agency's production, from raw footage to posted video. It is live and used every day. The code is private, and every name in these screenshots is made up.

![The board, with every video grouped by what needs doing](../images/relay-board.jpg)

## The problem

Footage, feedback and approvals were spread across WhatsApp groups. Nobody could say which videos were waiting, or who they were waiting for.

## What it does

- **Each role sees its own work.** Managers, lead editors, editors, checkers and videographers have different menus and permissions, and the server enforces them.
- **Feedback points to the second.** A checker writes "0:06 cut the pause", and the editor taps the time to jump there. Voice notes work too.
- **Big uploads survive bad internet.** Footage goes straight from the browser to Google Drive and carries on after a dropped connection.
- **Videos start quickly.** Shorter finished videos get a light 720p copy, which cut the wait from 2 to 3 seconds to about 0.2.
- **The same file can't be handed in twice.** Each finished video is fingerprinted, so a re-sent file is refused.
- **Posting is safe.** If a scheduled post stops half-way, Relay marks it as failed and never sends it again by itself.

![Checking a video and sending it back for changes](../images/relay-check.jpg)

## How it's built

```mermaid
flowchart LR
  B[Browser app] -->|API| W[Cloudflare Worker]
  B -->|resumable upload| D[Google Drive]
  W --> S[(Durable Object + SQLite)]
  W --> D
  W -->|720p copies| M[Media Transformations]
  W -->|scheduling| P[Metricool]
  W -->|alerts| N[Web Push]
```

It uses plain JavaScript with no front-end framework and has 39 automated tests, which must pass before a deploy.

## What I learnt

Less is better. After a few weeks I checked which pages people really opened, and the manager's menu went from eleven items to six.

[Back to my profile](https://github.com/Saifali1322)
