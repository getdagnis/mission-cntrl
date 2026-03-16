# Mission Control Dashboard – Frontend Prototype

This repository contains a **mission control dashboard prototype** simulating
a UAV operator interface. It demonstrates **real-time telemetry handling, WebRTC video streaming, modular React architecture, and performance-aware UI design**.

Intended for **frontend take-home interview prep task**.

---

## Features

- **Real-time Telemetry Panel**  
  Displays altitude, speed, vertical speed, heading, battery, signal, and latency  
  Updates every 500ms using a buffered mock telemetry stream

- **Video Panel (WebRTC)**  
  Uses browser `MediaDevices.getUserMedia()` to simulate a drone camera feed  
  Displays stream state (active/inactive)

- **Mission Map**  
  Displays base location, drone marker, heading arrow, and optional flight path  
  Uses **React Leaflet** with `leaflet-rotatedmarker` plugin

- **Status Panel**  
  Shows connection state, telemetry last update, video status, and error simulation  
  Simulates telemetry loss for system-awareness demonstration

- **Control Panel**  
  Start Mission / Return to Base / Land buttons  
  Updates mission state in the frontend

- **Performance Awareness**
  - Event buffering (500ms flush)
  - Memoized components using `React.memo`, `useMemo`, `useCallback`
  - Stable props to prevent unnecessary re-renders

---

## Tech Stack

- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **State Management:** Zustand
- **Map Rendering:** React Leaflet
- **Video Streaming:** WebRTC MediaStream API
- **Styling:** SASS Modules
- **Testing:** Vitest (optional)

---

## Architecture

Refer to [ARCHITECTURE.md](./ARCHITECTURE.md) for:

- Detailed data flow diagrams
- Telemetry buffering strategy
- WebRTC video streaming integration
- Component responsibilities and layout

Key design principles:

- **Separation of concerns** (service vs. store vs. UI)
- **Unidirectional data flow**
- **Predictable state management**
- **Performance-aware telemetry updates**

---

## Run Instructions

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run tests (optional)
npm run test
```

Open the app at `http://localhost:3000`.

---

## Project Structure

```md
src/
app/
layout.tsx
page.tsx
components/
VideoPanel/
TelemetryPanel/
MissionMap/
StatusPanel/
ControlPanel/
services/
telemetryService.ts
websocketMock.ts
hooks/
useTelemetry.ts
store/
telemetryStore.ts
types/
telemetry.ts
styles/
variables.scss
ARCHITECTURE.md
README.md
```

- **Components:** UI-only, read state from hooks/store, no direct network logic
- **Services:** Handle mock telemetry and WebRTC setup
- **Store:** Centralized Zustand store for state management
- **Hooks:** Provide component subscriptions to store

---

## Optional Enhancements

- Flight path polyline history (last 30 positions)
- Battery / signal charts (Recharts or minimal chart library)
- Latency indicator
- Additional mock telemetry events

These demonstrate **real-world operator UI awareness** but are not required.

---

## Notes

- This is a **frontend prototype** only
- Demonstrates **WebRTC integration without signaling**
- **Buffered telemetry updates** to mock real-world performance optimization
- **Connection simulation** to mock system-awareness handling
