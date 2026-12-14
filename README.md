# whtr.[live](https://whtr.live)

Simplicity meets precision with the minimalistic design of the website. Designed with a passion that I and my friend [AalokeCode](https://github.com/AalokeCode/) share for clean aesthetics and functional elegance, this website distills the weather data into a beautifully designed and accessible minimalistic interface. Stripping away unnecessary complexity, it provides users with essential weather updates in a straightforward manner.

## How it works

- The website fetches the weather information from an API call.
- Given a location from the search box, it updates the page with the information from that API call.

> **Status:** this repo holds the interface prototype. The temperature on screen is still a placeholder, and wiring the weather API in properly is on the to-do list (see the notes at the top of `src/App.svelte`).

## What's in the prototype

- **Full-screen video background** with a frosted-glass navigation bar and search box
- **Command palette** (via [ninja-keys](https://github.com/ssleptsov/ninja-keys)) for switching between metric and imperial units and turning live wallpapers on or off, with keyboard shortcuts
- **Big, single-number layout** for the current temperature, set in DM Sans and Inter
- Entrance animations built with Tailwind keyframes

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Svelte 4 with Vite 4 |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| UI extras | ninja-keys |

## Getting started

```bash
git clone https://github.com/HemanthTenneti/whtr.live.github.io.git
cd whtr.live.github.io
npm install
npm run dev
```

Vite prints the local URL (usually [http://localhost:5173](http://localhost:5173)).

The background video is loaded from `public/backgrounds/rain-night.mp4`, which isn't committed. Add your own clip at that path to see it.

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build |

## Ideas on the roadmap

From the notes in the code:

- Live wallpapers for every kind of weather
- Proper weather API integration
- A mobile layout
- Tomorrow's forecast
- Saved settings
