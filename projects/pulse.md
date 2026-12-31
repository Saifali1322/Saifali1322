# Pulse

Pulse shows a video agency which videos worked, which didn't, and what to script next. It is live. The code is private, and every name and number in these screenshots is made up.

![Formats ranked against each client's usual views](../images/pulse-formats.jpg)

## The problem

The scriptwriter needed to know what had worked for each client, but the results were split across many TikTok and Instagram accounts.

## What it does

- **Collects results by itself.** It reads every client's TikTok and Instagram numbers every three hours.
- **Compares fairly.** Each video is measured against that client's own typical result, so a small account isn't judged against a big one.
- **Warns early.** It flags a client whose views have dropped or who hasn't posted. Alerts use the median, so one viral video doesn't make a normal week look bad.
- **Labels formats with AI.** The model suggests a format for each video, and a person's own label always wins.
- **Helps write scripts.** A chat drafts new scripts using that client's best and worst videos.

![Client overview with alerts](../images/pulse-clients.jpg)

## How it's built

```mermaid
flowchart LR
  T[TikTok and Instagram results] -->|every 3 hours| W[Cloudflare Worker]
  W --> S[(Durable Object + SQLite)]
  S --> F[Format labels, AI]
  S --> A[Alerts and comparisons]
  S --> C[Script chat, AI]
```

The same code runs on a laptop with Node's built-in SQLite and on Cloudflare. Login keys are stored hashed, and exported spreadsheets are protected against formula injection.

[Back to my profile](https://github.com/Saifali1322)
