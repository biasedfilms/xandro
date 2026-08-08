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

## Running Locally

XANDRO is a client-side web application, so there is no build process or package installation required.

### 1. Clone the repository

```bash
git clone https://github.com/biasedfilms/xandro.git
cd xandro
```

### 2. Open the project

You can open `index.html` directly in a browser, or use a local development server.

For example, with VS Code, install the **Live Server** extension and open the project through it.

A local server is recommended because browser features such as geolocation work more reliably in a served environment.

---

## Weather Configuration

XANDRO uses the **OpenWeather API** for current weather information.

The API configuration is located in:

```text
js/config.js
```

The application expects an OpenWeather API key:

```javascript
const CONFIG = {
    OPENWEATHER_API_KEY: "YOUR_API_KEY"
};
```

Replace `YOUR_API_KEY` with your own key when running your own copy.

> **Security note:** API keys should not normally be committed directly to a public repository. For a production deployment, use a safer configuration or server-side approach and restrict your API key to the appropriate domains and APIs.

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

**Version 1.0.0 — Initial Public Release**

The first public version of XANDRO includes the core dashboard experience and its main productivity modules.

See [`CHANGELOG.md`](CHANGELOG.md) for the release history.

---

## Roadmap

Possible future improvements include:

- More dashboard modules
- Improved customization
- Additional themes
- More productivity tools
- Better weather configuration
- More personalization options
- Additional animation and visual effects
- Further mobile optimization

---

## Inspiration

XANDRO was created as a personal dashboard project focused on combining **productivity, information, and visual design** into one lightweight web application.

The project is also intended as a practical exploration of what can be built using standard web technologies without relying on a frontend framework.

---

## License

This project is licensed under the **MIT License**.

MIT License

Copyright (c) 2026 Mikael Tristan Alexandro Kalesaran

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

<p align="center">
  <strong>XANDRO</strong>
  <br>
  <sub>Personal dashboard.</sub>
</p>
