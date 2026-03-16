# ARCHITECTURE.md

Mission Control Dashboard – Frontend Architecture (Prototype)

This document describes the architecture, data flow, and design decisions
for the mission control dashboard prototype.

Focus: **clear frontend architecture + real-time handling + WebRTC video**.

---

## 1. System Overview

The prototype simulates a UAV operator interface with:

- Live telemetry updates (altitude, speed, battery, signal, heading, etc.)
- WebRTC video stream (simulated drone camera)
- Map with drone location + orientation
- Status indicators (connection, telemetry, video)
- Basic mission control buttons

Real life goal for this prototype: demonstrate **senior engineering skills** in a **4–8 hour** task.

---

## 2. Data Model (Telemetry)

```ts
type Telemetry = {
  timestamp: number;
  altitude: number;
  speed: number;
  verticalSpeed: number;
  heading: number;
  battery: number;
  signal: number;
  latency: number;
  lat: number;
  lng: number;
};
```

Optional buffer for charts / flight path:

```ts
const pathBuffer: LatLng[] = []; // store last 30 positions
```

---

## 3. Telemetry Flow

```md
Telemetry Generator (mock WebSocket)
↓
Telemetry Service
↓
Event Buffer (flush every 500ms)
↓
Zustand Store
↓
UI Components
```

**Notes:**

- Event buffer here is used to demonstrate awareness of real life high-frequency telemetry.
- Status panel shows **connection drop simulation** (random telemetry loss).
- Mission path buffer stores **last 30 coordinates** for polyline rendering.

---

## 4. Telemetry Generator

- Simulates drone telemetry events at ~800ms intervals
- Randomized values (altitude, speed, battery, heading, etc.)
- Connection drop simulation example:

```ts
if (Math.random() < 0.05) setConnectionState('lost');
```

- Event buffer flushes to Zustand store every 500ms
- We use this to show **performance awareness** for real-time updates

---

## 5. State Store (Zustand)

Holds global application state:

```ts
{
  telemetry: Telemetry | null
  connected: boolean
  missionState: "idle" | "active" | "returning" | "landing"
  lastUpdate: number
  pathBuffer: LatLng[]
}
```

- Components read from store via hooks
- Components never mutate store directly
- Only telemetry service updates state

---

## 6. Components

### VideoPanel

- Renders **WebRTC MediaStream** (browser camera feed)
- Prototype:

```ts
const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
videoRef.current.srcObject = stream;
```

- Shows real-time video without peer signaling
- Status indicator shows **stream active / inactive**

---

### TelemetryPanel

- Displays live values: altitude, speed, verticalSpeed, heading, battery, signal, latency
- Color-coded warnings (green/yellow/red)
- Reads from Zustand store
- Updates every 500ms (buffer flush)

---

### MissionMap

- Uses **React Leaflet**
- Displays:
  - Base location
  - Drone marker
  - Drone heading arrow (via `leaflet-rotatedmarker`)
  - Optional flight path polyline (last 30 points)
- Updates position + heading in real-time

---

### StatusPanel

- Shows:
  - Connection state
  - Telemetry last update
  - Video stream state
  - Error simulation (connection loss)

---

### ControlPanel

- Buttons:
  - Start Mission
  - Return to Base
  - Land
- Only modify **frontend state**
- Updates reflected in StatusPanel + missionState

---

## 7. Video Streaming Architecture

```md
Drone Camera (simulated)
↓
MediaStream (WebRTC API)
↓
VideoPanel
```

- Demonstrates **WebRTC media pipeline knowledge**
- No signaling server needed
- Easy extension to actual peer streams if required

---

## 8. Performance Handling

- Buffer telemetry events before state updates
- Update UI at fixed interval (500ms)
- Use `React.memo` / `useMemo` / `useCallback` for expensive components
- Keep props stable to prevent unnecessary re-renders

---

## 9. Optional Enhancements

- Flight path history (polyline of last 30 positions)
- Battery / signal charts (minimal, e.g., Recharts)
- Latency indicator in TelemetryPanel

---

## 10. Layout (CSS Grid Example)

```md
+--------------------------------------+
| VIDEO |
+---------------+----------------------+
| TELEMETRY | MAP |
+---------------+----------------------+
| STATUS | CONTROLS |
+--------------------------------------+
```

- Video = main focus
- Telemetry + map = secondary focus
- Status + controls = lower panel
- Use **SASS modules** for styling
- Avoid decorative UI; focus on **clarity & density**

---

## 11. Example Run Flow

1. Start project
2. Telemetry generator emits events
3. Telemetry service buffers events
4. Flush buffer → update Zustand store
5. Components read store → render UI
6. WebRTC MediaStream attached to VideoPanel
7. StatusPanel updates on connection / telemetry / video events
8. ControlPanel buttons update missionState

---

## 12. Diagram

Telemetry & WebRTC Flow:

```md
Telemetry Generator (mock WebSocket)
│
▼
Telemetry Service (processes events)
│
▼
Event Buffer (batch every 500ms)
│
▼
Zustand Store
--│
--├──> TelemetryPanel
--│
--├──> StatusPanel
--│
--├──> MissionMap (drone marker + heading + optional path)
--│
--└──> ControlPanel (mission state buttons)

WebRTC Video Flow:
Browser Camera (getUserMedia)
│
▼
MediaStream (WebRTC API)
│
▼
VideoPanel (videoRef.srcObject)
│
▼
StatusPanel (stream active/inactive)
```

- Shows **unidirectional data flow**
- Includes buffering, video, and telemetry

---

## 13. Summary

- Prototype is **frontend-only**
- Demonstrates **real-time telemetry handling + WebRTC**
- Shows **performance awareness + connection simulation**
- Clear **modular component architecture**
- Supports **flight path history + mission control actions**

This setup is **sufficient for a take-home interview** while signaling **senior frontend system thinking**.
