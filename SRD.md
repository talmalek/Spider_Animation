# Software Requirements Document (SRD) — STARWEB

## 1. Overview
STARWEB is a single-file HTML5 Canvas interactive game and procedural spider animation. The player navigates a cubic-Bezier corridor from a start zone to a goal zone while avoiding walls and procedural spiders.

## 2. Functional Requirements
| ID | Requirement | Implementation |
| :--- | :--- | :--- |
| FR-01 | Full-viewport 2D Canvas | `canvas` sized to `100vw` × `100vh` with `touch-action: none` |
| FR-02 | Level Geometry | `buildLevelGeometry` constructs start, goal, safe zones, and cubic-Bezier corridor (`evalCubic`) |
| FR-03 | Movement & Collision | `evaluateMovementSegment` and `isPointPlayable` enforce corridor boundaries and safe zones |
| FR-04 | Procedural Spiders | Configurable spider count (`#spider-count`) and speed (`#spider-speed`) |
| FR-05 | HUD & State Overlay | Live timer (`#timer-out`), status badge (`#status-badge`), restart (`#restart-btn`), and end-state overlay (`#overlay`) |

## 3. Non-Functional Requirements
- **Zero Dependencies**: Pure HTML, CSS, and vanilla JavaScript in `index.html`.
- **Input Support**: Pointer/touch drag interaction (`grab` / `grabbing` cursor states).
- **Static Hosting**: Compatible with GitHub Pages without a build step.
