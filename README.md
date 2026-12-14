# streamer-control

Multi-platform live streaming control panel — a single-file, dependency-free web app for controlling live streams across platforms.

## Features

### Scene item controls (OBS / Simulator)
- Scene list with current-scene indicator
- Per-item visibility (show/hide), lock/unlock, and transform controls (position X/Y, scale, rotation)
- Kind-aware icons for sources (webcam, game capture, browser, image, …)

### Audio mixer (OBS / Simulator)
- Audio source list with live peak meters
- Volume faders (0–200%), mute toggles, and monitoring modes (Off / Monitor Only / Monitor & Output)

### Title & category (Twitch / YouTube / Simulator)
- Stream title editor
- Category / game search with pick-list chips (Twitch categories or YouTube video categories)
- Free-form sub-category field (e.g. "Speedrun · Casual · Tutorial")
- Push updates to the platform API

## Platforms

| Platform | Scenes/items | Audio | Title & category |
|----------|--------------|-------|------------------|
| Simulator  | ✅ | ✅ | ✅ |
| OBS Studio | ✅ (obs-websocket) | ✅ (obs-websocket) | ❌ (use Twitch/YouTube) |
| Twitch     | ❌ | ❌ | ✅ (Helix API) |
| YouTube    | ❌ | ❌ | ✅ (Data API v3) |

## Usage

Open `index.html` in a browser (works from `file://` — no build step, no dependencies).

1. Pick a platform from the sidebar. **Simulator** lets you preview everything without credentials or a running backend.
2. Click **Connect** (or "Enter Simulator").
3. Use the sections that appear for your platform:
   - **Scene Items**: pick a scene, toggle visibility/lock, adjust transform.
   - **Audio Mixer**: faders, mute, monitoring with peak meters.
   - **Title & Category**: edit title, search categories, set sub-category, push to platform.

### Connecting to OBS Studio
Install the [obs-websocket](https://github.com/obsproject/obs-websocket) plugin in OBS, enable the WebSocket server (default `ws://localhost:4455`), enter URL/password in the sidebar, and click Connect.

### Twitch / YouTube
Enter a Client ID and OAuth access token (Twitch: `user:edit:broadcast` scope; YouTube: `youtube.force-ssl`) and click Connect. Stream info is pushed via the Helix / Data API v3 endpoints.

## Architecture

`js/app.js` is a self-contained bundle:
- `PlatformAdapter` base class with capability flags (`sceneItems`, `audio`, `streamInfo`)
- Adapters: `SimulatorAdapter` (offline mock), `OBSAdapter` (native obs-websocket protocol 5 client, no external library), `TwitchAdapter` (Helix), `YouTubeAdapter` (Data API v3)
- Feature modules: scene items, audio mixer, stream info
- UI layer with toast notifications, all in ~1100 lines of vanilla ES module JavaScript and CSS

## Files

- `index.html` — everything: HTML shell, bundled vanilla-JS application (core, adapters, features, wiring) inline in a module script, and link to the stylesheet. No build step, no dependencies, works from `file://`.
- `css/style.css` — dark, responsive stylesheet
