# AGENTS.md

Mission Control Dashboard – Frontend Prototype (Agent Guidance)

This document provides instructions, constraints, and expectations
for automated coding agents contributing to this repository.

Focus: **clarity, maintainability, modularity, predictable state flow, and performance awareness**.

---

## 1. Purpose for Agents

Agents should:

- Generate **incremental code** matching existing architecture
- Implement UI components **without breaking unidirectional data flow**
- Respect **layer separation**: telemetry generator → service → buffer → store → UI
- Demonstrate **mission-control thinking** (operator clarity, minimal cognitive load)

Agents should **not**:

- Introduce backend logic
- Add complex state libraries beyond Zustand
- Overengineer the prototype (no microservices, Redux, auth)
- Replace existing architectural decisions

---

## 2. Component Guidelines

- Components are **UI-focused only**:
  - Receive data via props or hooks
  - Avoid direct telemetry access or side effects
  - No global state mutation
- VideoPanel:
  - Use browser **WebRTC MediaStream** (simulated drone camera)
  - Attach stream via `videoRef.current.srcObject = stream`
  - Display connection status
- TelemetryPanel:
  - Display buffered telemetry values
  - Color-coded indicators for alerts (battery, signal)
- MissionMap:
  - Display base, drone marker, heading arrow
  - Optionally render flight path polyline (last 30 points)
- StatusPanel:
  - Show connection, telemetry, video stream states
  - Display simulated errors (connection loss, telemetry timeout)
- ControlPanel:
  - Update **frontend mission state** only
  - Buttons: Start Mission / Return to Base / Land

---

## 3. Telemetry & WebSocket Rules

- Telemetry is **mocked via a WebSocket generator**
- Events may arrive ~500–1000ms
- Implement **buffering layer**:
  - Flush every ~500ms to Zustand store
  - Prevent unnecessary re-renders
- Simulate **connection drops** randomly to demonstrate system-awareness
- Do **not** modify telemetry schema unless instructed

---

## 4. State Management

- Global store via **Zustand**
- Responsibilities:
  - Latest telemetry
  - Connection state
  - Mission state
  - Flight path buffer
- Derived UI state may be computed in components/hooks
- Components **must not** mutate store directly

---

## 5. Performance Awareness

- Batch or throttle updates from telemetry buffer
- Use `React.memo`, `useMemo`, `useCallback` for expensive components
- Avoid passing large objects unnecessarily
- Components subscribe only to required store slices

---

## 6. Styling Guidelines

- Use **SASS modules**
- Keep layout **dense, readable, operator-focused**
- Avoid:
  - Large UI frameworks
  - Global CSS pollution
  - Decorative elements
- Prioritize **functionality over aesthetics**

---

## 7. Testing (Optional)

- Focus on:
  - Telemetry parsing
  - Store updates
  - Component rendering
- Use **Vitest** if tests are implemented
- Do not introduce heavy frameworks

---

## 8. Allowed Dependencies

- State management: **Zustand**
- Map rendering: **React Leaflet** + lightweight plugins
- Testing utilities: **Vitest**
- Minimal chart library for optional telemetry history (Recharts or similar)

Agents must avoid adding heavy or unrelated dependencies.

---

## 9. Things to Avoid

- Redux or other complex state libraries
- Backend communication
- Authentication systems
- Microservices or complex infrastructure
- Large design systems or CSS frameworks

Keep the project **simple, clear, and prototype-focused**.

---

## 10. Agent Philosophy

- Follow **layered architecture**: generator → service → buffer → store → UI
- Respect **separation of concerns**
- Prioritize **operator clarity, real-time awareness, and predictable behavior**
- Implement **WebRTC video correctly**, even if simulated
- Demonstrate **mission-control awareness** (connection simulation, path history, buffered telemetry)
- Explain any architectural or technical changes in commit messages or PR notes

This ensures agents **enhance the prototype** without breaking design decisions.
