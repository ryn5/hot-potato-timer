# Hot Potato Trivia Timer

An interactive countdown timer and trivia deck built for Hot Potato trivia games.

**[Play it live on GitHub Pages →](https://ryn5.github.io/hot-potato-timer/)**

## Features

- **Adjustable Start Time:** Defaults to `30s` (adjust with `−` / `+` in 5-second steps or type any duration from 1–600s).
- **Adjustable Next Bonus:** Defaults to `+2s` (adjust with `−` / `+` in 1-second steps or type any increment from 0–120s).
- **1,428 Shuffled Trivia Questions:** Covers 12 categories (Geography, History, Science, Animals, Movies & TV, Music, Sports, Food & Drink, Literature & Myth, Tech & Gaming, Art & Culture, and General Knowledge) with a Fisher–Yates shuffle and a **Show answer** toggle.
- **Next vs. Pass vs. Host Skip:**
  - **Next (`+Xs`)** adds the bonus time to the timer, increments the pass counter, marks the question as seen, and cycles to a new question.
  - **Pass** skips to a new question without adding time to the timer (and marks the question as seen).
  - **Skip (seen)** lets the host immediately swap out a question the group has seen before without touching the timer or pass count, retiring it in `localStorage` so it won't repeat across rounds or sessions.
- **Persistent Seen-Question History:** Automatically remembers seen/skipped questions in the browser (`localStorage`), shows how many unseen questions remain, and includes a two-click **Reset seen** button to start fresh.
- **Urgency Cues & Web Audio SFX:** Color shifts, pulse/shake animations, countdown ticks under 5 seconds, and a buzzer at `0.0` (with a mute toggle).
- **Light & Dark Mode:** Automatically matches your system theme.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Start / Pause |
| `Enter` / `N` / `→` | **Next** (+time & new question) |
| `P` / `S` / `↓` | **Pass** (no time & new question) |
| `X` / `K` | **Host Skip** (mark seen & new question, no timer change) |
| `A` | Show / Hide answer |
| `R` | Reset timer |

## Usage

Play directly at **[https://ryn5.github.io/hot-potato-timer/](https://ryn5.github.io/hot-potato-timer/)**, or open `index.html` locally in any browser—no build step or server required.
