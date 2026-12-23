[中文](README.md) | **English**

# 🍅 Pomodoro Timer

A simple, zero-dependency Pomodoro timer web app: open it in a browser and use it. No install, login or build.

**Purpose:** a small front-end tool that shows web implementation, interaction details and visual consistency; in the portfolio it is the "other / front-end skills" project.

## At a glance (STAR)

| | |
| --- | --- |
| **Situation** | People who only want to time their focus often have to install an app or sign up (design assumption). |
| **Task** | Build a Pomodoro timer that works on page load, with no account or backend. The author decided requirements and trade-offs. |
| **Action** | One file with three modes, progress ring, shortcuts, themes and two languages; added system notifications after 5-user testing. |
| **Result** | All 5 could start and pause at once; only 2 clearly noticed time was up, so notifications were added; not yet retested. |

## Users and pain point

**For (design assumption, no interviews):** people who want to focus for a while when studying or working.

**Pain:** they only want a timer but often have to install an app or sign up.

![Pomodoro timer interface](preview.png)

**Try it online:** [Open the timer →](https://sjiayi093-debug.github.io/pomodoro-timer/)

## 🎯 Design trade-offs

- Goal: a Pomodoro timer that works as soon as the page opens, with no app, account or backend.
- A single `index.html` in plain HTML / CSS / JavaScript: no dependencies and no build.
- Data is kept only in this browser's `localStorage`: no account needed, but it does not sync across devices and is lost if browser data is cleared.
- Deliberately small: no task list or statistics; only focus / short break / long break, a progress ring, shortcuts, themes, Chinese/English, and system notifications added after testing.

## ✨ Features

- **Three modes:** focus (25 min), short break (5 min), long break (15 min); durations are adjustable in settings
- **SVG progress ring:** color follows the mode (orange, green, blue), with 5 color themes
- **Controls:** start / pause / reset, with icon and text on each button
- **Shortcuts:** `Space` start / pause, `R` reset
- **Auto flow:** moves to the next stage when time is up; a long break after every 4 focus sessions
- **Light / dark theme**, following the system setting
- **Chinese and English**, one-click switch
- **Saved data:** settings, theme, language and today's focus count in `localStorage`
- **Responsive:** works on desktop and mobile

## 🛠 Tech stack

- Plain HTML / CSS / JavaScript, **no dependencies, no build**
- Single file (`index.html`), semantic tags, CSS variables for themes

## 🚀 Run locally

Open `index.html` in a browser, or start a static server:

```bash
python3 -m http.server 8000
# visit http://localhost:8000/
```

## 📁 Structure

```
.
├── index.html               # the whole app
├── preview.png              # README screenshot
├── .nojekyll                # disables Jekyll
├── .github/
│   └── workflows/
│       └── deploy.yml       # GitHub Pages deployment
├── .gitignore
└── README.md
```

## ⚙️ Deployment

- Static site with no build step; the workflow copies `index.html` to `_site/` and publishes it
- GitHub Actions deploys to GitHub Pages on every push to `main`
- In Settings → Pages, choose **Source: GitHub Actions**

## Results

5 real users: a student who shops online often, an office worker who cooks, a person not used to digital products, an operations worker and a person with design and technical background. A small sample: it shows where problems are, not a statistical conclusion. This tested the version before notifications were added; no retest yet.

| Measure | Result |
| --- | --- |
| Start and pause | 5 knew at once |
| Change durations | alone 4, with a hint 1 |
| Noticed when time was up | yes 2, not obvious 2, missed 1 |
| Would use it to focus | yes 2, maybe 3 |
| What is missing | system notification 3, statistics 1, nothing 1 |

> "It was in English by default, so I looked for Chinese first." (translated)

**Changed as a result:** a system notification when time is up (permission is asked on the first Start). The language already follows the browser and remembers a manual switch, so it was not changed.

## Failure cases

1. **After launch the home page showed the project notes, not the timer.** The site had no root `index.html`. Added it and disabled Jekyll.
2. **The same page existed in three copies**, so a change could miss two of them. Now there is only one `index.html`.

## Who did what

The author decided requirements and trade-offs; AI (Claude Code and others) took part in code and docs.

**Short PRD and notes (Chinese):** [docs/PRD.md](docs/PRD.md)
