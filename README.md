# Hot Potato Trivia Timer

An interactive, single-file countdown timer built for Hot Potato trivia games.

**[Play it live on GitHub Pages →](https://ryn5.github.io/hot-potato-timer/)**

## Features

- **Adjustable Start Time:** Defaults to `30s` (adjust with `−` / `+` in 5-second steps or type any duration from 1–600s).
- **Adjustable Next Bonus:** Defaults to `+2s` (adjust with `−` / `+` in 1-second steps or type any increment from 0–120s).
- **270 Shuffled Trivia Questions:** Covers 10 categories (Geography, Science, Animals, History, Movies & TV, Music, Sports, Food & Drink, Tech & Gaming, and General Knowledge) with a Fisher–Yates shuffle and a **Show answer** toggle.
- **Next vs. Pass:**
  - **Next (`+Xs`)** adds the bonus time to the timer, increments the pass counter, and cycles to a new question.
  - **Pass** skips to a new question without adding time to the timer.
- **Urgency Cues & Web Audio SFX:** Color shifts, pulse/shake animations, countdown ticks under 5 seconds, and a buzzer at `0.0` (with a mute toggle).
- **Light & Dark Mode:** Automatically matches your system theme.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Start / Pause |
| `Enter` / `N` / `→` | **Next** (+time & new question) |
| `P` / `S` / `↓` | **Pass** (no time & new question) |
| `A` | Show / Hide answer |
| `R` | Reset timer |

## Usage

Play directly at **[https://ryn5.github.io/hot-potato-timer/](https://ryn5.github.io/hot-potato-timer/)**, or open `index.html` locally in any browser—no build step or server required.
