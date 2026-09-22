# XANDRO

> **A minimal personal dashboard for tasks, goals, notes, progress, time, weather, and daily inspiration.**

XANDRO is a personal dashboard built with **vanilla HTML, CSS, and JavaScript**. It combines everyday productivity tools with a focused, minimal interface and an animated first-launch experience.

## Live Demo

**[Open XANDRO](https://mikaelkalesaran.com/xandro/)**

Try the deployed version directly in your browser.

---

## Overview

XANDRO is designed to give you a simple place to check your day and manage a few things that matter:

- Today's tasks
- Personal goals
- Notes
- Task completion progress
- Live time and date
- Current weather
- Daily inspirational quotes
- Personalized greeting
- First-launch onboarding

Your dashboard data is stored locally in your browser, allowing your tasks, goals, notes, and profile information to persist between sessions.

---

## Features

### Personal Dashboard
A single dashboard brings your daily information and productivity tools together.

### First-Launch Experience
XANDRO starts with an animated boot screen and a short onboarding flow where you enter your name.

### Task Management
Create and complete tasks for the day. Your progress is reflected automatically in the progress module.

### Goals
Keep track of personal goals directly from the dashboard.

### Notes
A simple notes area for writing down anything you want to keep accessible.

### Progress Tracking
XANDRO calculates your completed tasks and displays your progress as a percentage.

### Live Clock & Date
The dashboard displays the current time and date in real time.

### Weather
XANDRO uses your browser's location permission to retrieve local weather information. If location access is unavailable, the application uses its configured fallback location.

### Daily Quotes
An inspirational quote is displayed on the dashboard.

### Responsive Design
The interface is designed to adapt to different screen sizes.

### Animated Background
The dashboard uses a looping background video with a dark overlay to keep the interface readable while maintaining the visual style.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling, layout, responsiveness, and animations |
| Vanilla JavaScript | Application logic and modules |
| Local Storage API | Persistent local data |
| OpenWeather API | Weather information |
| Web Geolocation API | User location for weather |
| WebM Video | Animated dashboard background |

XANDRO does not use a frontend framework or JavaScript library.

---

## Project Structure

```text
xandro/
│
├── assets/
│   └── video/
│       └── topo.webm
│
├── css/
│   ├── style.css
│   ├── modules.css
│   ├── animations.css
│   └── responsive.css
│
├── js/
│   ├── app.js
│   ├── clock.js
│   ├── config.js
│   ├── goals.js
│   ├── greeting.js
│   ├── notes.js
│   ├── progress.js
│   ├── quotes.js
│   ├── setup.js
│   ├── storage.js
│   ├── todo.js
│   └── weather.js
│
├── favicon.png
├── index.html
├── CHANGELOG.md
├── LICENSE
└── README.md
```

The JavaScript functionality is separated into individual modules so each part of the dashboard can be developed and maintained independently.

---

## Data & Privacy

XANDRO uses the browser's **localStorage** to persist dashboard data.

This includes information such as:

- Your name
- Tasks
- Goals
- Notes
- Weather cache
- Other local dashboard state

This data stays in the browser's local storage unless you clear it or the application removes it.

Weather information requires access to your location through the browser's Geolocation API. If permission is denied, XANDRO falls back to its configured default location.

---

## Design

XANDRO follows a dark, minimal visual style with:

- High-contrast typography
- Red accent colors
- Animated transitions
- Floating dashboard cards
- A muted animated background
- Responsive layouts

The interface uses **Inter**, **Bebas Neue**, and **JetBrains Mono** for different parts of the experience.

---

## Current Version

**Version 2.0.0 — Initial Public Release**

The first public version of XANDRO includes the core dashboard experience and its main productivity modules.

See [`CHANGELOG.md`](CHANGELOG.md) for the release history.

---

## License

MIT License

---

## Author

**Mikael Kalesaran**

<p align="center">
  <strong>XANDRO</strong>
  <br>
  <sub>Personal dashboard.</sub>
</p>
