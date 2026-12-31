# 🤖 MediRover

A web dashboard for controlling a medical rover for quarantine care, built with React, Vite and Leaflet.

![Rover control screen](screenshots/rover-control.png)

## Research theme
**A remotely controlled rover to support people in quarantine while reducing close contact with them.**

**The problem:** people in quarantine still need medicines and regular attention, and each visit can expose caregivers to infection.

**The idea:** a rover driven from a web dashboard that is designed to reach quarantined people, so caregivers can stay at a distance.

## Prototype
<!-- Put your rover photo at photos/prototype.jpg, then delete this line and the closing line below
![MediRover prototype](photos/prototype.jpg)
-->
*Prototype photo to be added.*

## How it works
```mermaid
flowchart LR
    A[Operator] --> B[MediRover web dashboard]
    B -- HTTP commands --> C[ESP32 on rover]
    C --> D[Motors]
    E[GPS feed, optional] --> B
```

## Current status
| Part | Status |
|---|---|
| Dashboard and Demo map | Working (simulated data) |
| Rover commands | Implemented, needs an ESP32 to test |
| Live GPS | Needs a GPS feed |
| Patient data and Telegram prescriptions | Planned |

## Features
- **Rover control:** direction pad and speed slider that send HTTP commands to an ESP32
- **Auto-sequence planner:** record, save and play a series of moves
- **Live map:** OpenStreetMap view with a simulated Demo mode and a Live GPS mode
- **Patient beds:** 1 to 12 beds (patient data is not connected yet)
- **Prescription form:** layout only (Telegram sending needs a bot backend)
- **Settings:** rover IP, access key, medical shop ID, bed count and GPS feed URL

## Settings screen
![Settings screen](screenshots/settings.png)

## Tech stack
React 18 · Vite 5 · Leaflet / React-Leaflet · OpenStreetMap

## Getting started
```bash
git clone https://github.com/NaveenVenkatSai/Medi-Rover.git
cd Medi-Rover
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
```

## Connecting the rover
Enter the ESP32 IP address in **Settings**. Commands are sent as:

`http://<ESP32-IP>/<forward|left|right|backward|stop>?speed=..&key=..`

Browsers block these `http://` calls from an `https://` site, so run the app locally or use an HTTPS proxy.

## Live GPS
Set **GPS Feed URL** to a `ws://`, `wss://`, `http://` or `https://` endpoint that sends:

```json
{ "lat": 12.9, "lng": 79.1, "timestamp": "2026-01-01T10:00:00Z", "status": "En route",
  "destination": { "lat": 12.91, "lng": 79.11 }, "speed": 1.0 }
```
The line on the map is a straight-line distance, not a navigable route.

## Project background
Rebuilt from the publicly visible structure of https://medirover-nc.vercel.app/ (original source was not available), with an interactive map added.
