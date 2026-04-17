# Build Prompt: Google Meet Bot with Structured Timer

## What to build

A Google Meet bot that joins a meeting as a participant and displays a structured session timer in its video feed. Built on top of [screenappai/meeting-bot](https://github.com/screenappai/meeting-bot) (TypeScript, Node.js 20+, Playwright).

The bot joins the meeting, renders a timer page in its browser context, and shares that tab as its video — everyone in the call sees the current segment and countdown in the bot's video tile.

## v1: Timer display

- Bot joins a Google Meet URL as a participant
- Renders a local timer HTML page inside its Playwright browser context
- Shares that page as the bot's video feed (tab sharing)
- Timer shows: current segment name, large countdown, next segment preview
- Facilitator controls the timer via a separate web UI (REST API call to the bot)
- Timer state stored in memory (no persistence needed for v1)

## v2: Audio capture + transcript

- Capture meeting audio via the Playwright browser context
- Pipe to a transcription service (Whisper, Deepgram, or Google Speech-to-Text)
- Store transcript per segment (aligned with the timer structure)
- Expose via REST or webhook on session end

## Default session template (Seatfull Vision Alignment)

```
00:00 – 15:00  Présentation — Discovery work + integration into the vision
15:00 – 35:00  Réactions — Questions and reactions to the presentation
35:00 – 50:00  Brainstorm — Concrete ideas inspired by the presentation
50:00 – 60:00  Alignement — How each person feels, team alignment check
```

Sessions must be configurable via the REST API before starting.

## Starting point

Fork or clone: https://github.com/screenappai/meeting-bot

Architecture already in place:
- Playwright-based bot joining Google Meet
- REST API (Express.js) for job control
- Docker + Node.js 20+
- AbstractMeetBot base class for platform-specific extensions

**Important**: This bot joins meetings that do NOT require authentication. For meetings with a waiting room, the host must manually admit the bot.

## What to add on top

1. **Timer page** (`timer.html`): a simple HTML page rendered inside the bot's Playwright context — segment name, countdown, next segment. Auto-advances. Styled to be readable as a video tile.

2. **Tab sharing**: configure Playwright to share the timer tab as the bot's video feed instead of a blank camera.

3. **Control API**: extend the existing Express REST API with:
   - `POST /session` — create session with segments config
   - `POST /session/start` — start timer
   - `POST /session/pause`
   - `POST /session/next` — skip to next segment
   - `GET /session` — current state

4. **Facilitator UI** (optional, simple): a minimal webpage that calls the control API — big Start/Pause/Next buttons.

## Tech stack

- Node.js 20+, TypeScript
- Playwright (already in screenappai/meeting-bot)
- Express.js (already in screenappai/meeting-bot)
- Docker for running the bot

## Key challenge to solve

Getting Playwright to share a specific tab as video. The approach: use `page.evaluate()` to inject the timer overlay directly into the Meet page DOM, OR open a second page with the timer and use `getDisplayMedia` to share it. Research which approach works most reliably for Google Meet's tab-sharing detection.

## Research

Full technical background in `docs/meeting-manager/research/`.
