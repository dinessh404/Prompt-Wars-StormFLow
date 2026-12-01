# StormFlow

**StormFlow** is an agentic AI disaster assessment and emergency response prototype built for **PromptWars × TechSpark**, supporting **ISRO's Disaster Management Support Programme (DMSP)** and Earth Observation workflows ([ISRO DMSP](https://www.isro.gov.in/DisasterManagementSupportProgramme.html)).

All scenario, satellite, and UAV detection data in this prototype is **synthetic demonstration data**. No real emergency data is used.

## Quick Start

```bash
npm i && npm run dev
```

Run checks and unit tests:
```bash
npm run build
npm test
```

## Optional Gemini API Key & Model IDs
- StormFlow works **100% offline with no API key** using its built-in deterministic rule engine.
- To enable optional Gemini rephrasing, click **AI Models & API Key** in the top bar and paste a key (stored in memory only, masked, never logged).
- Editable model IDs live in `src/ai/config.ts` and can also be edited directly in the **AI Models & API Key** drawer. Any failed call or unknown model ID automatically falls back to the built-in engine.

## Architecture Sketch
- `src/data/` — Seeded Mulberry32 PRNG, 3 disaster scenarios (Assam Flood, Odisha Cyclone, Uttarakhand Quake & Landslide), and 24-frame `SimulatedDetector`.
- `src/domain/geo/` — Local ENU ↔ WGS84 tangent-plane conversion, pinhole + radial distortion camera model, RPY rotation, ray-ground intersection, and 50-sample Monte Carlo 1σ uncertainty.
- `src/domain/spatial/` — Road graph & vehicle-aware Dijkstra routing (`open`, `flooded`, `blocked`) + nearest operational hospital/shelter lookup.
- `src/domain/priority/` — 6-factor zone scoring and capacity-constrained resource allocation.
- `src/domain/whatif/` — Scenario mutations, before/after rank & ETA diffs, and single-action bottleneck impact ranking.
- `src/domain/export/` — RFC 7946 GeoJSON & CSV exporters with Zod validation.
- `src/domain/edge/` — Analytical Jetson edge pipeline FPS/latency/bandwidth estimator (`estimated, not measured`).
- `src/ai/` — Single `callAiRouter` with automatic fallback, 6 sequential agents + Verifier, and scenario-grounded Copilot.

## Georeferencing Math & Accuracy
1. Bottom-centre bounding-box pixel `(u, v)` is undistorted (`k1, k2` fixed-point inversion).
2. Normalized camera ray `(xn, yn, 1)` is rotated from camera frame to world ENU via `Rz(-yaw) · Ry(roll) · Rx(pitch) · BaseNadir`.
3. Ray intersects ground plane `z = terrainElevationM` (`t = (terrainZ - droneAlt) / rz`, rejecting horizon rays `rz >= -0.02`).
4. Local `(east, north)` offsets convert to WGS84 `(lat, lon)` using meridional and prime-vertical radii of curvature.
5. 50-sample seeded Monte Carlo perturbs GPS, attitude, and pixel coordinates to output a 1σ radius. Mean positional error is evaluated live against the **10 m target** in the **Evaluation** tab.

## Simulated vs Truly Computed

| Component | Status | Notes |
| --- | --- | --- |
| Georeferencing & 1σ uncertainty | **Truly computed** | Ray-ground intersection, WGS84 conversion, 50-sample Monte Carlo |
| Routing, ETAs & bottlenecks | **Truly computed** | Dijkstra on road segment geometry with vehicle constraints |
| Zone priority & allocation | **Truly computed** | 6-factor composite scoring and non-overlapping asset assignment |
| GeoJSON & CSV exports | **Truly computed** | RFC 7946 `[lon, lat, alt]` + Zod validation |
| UAV detections, SAR, Hyperspectral | **Simulated** | Forward-projected `SimulatedDetector` and procedural SVG layers |
| Edge Pipeline FPS & latency | **Simulated** | Analytical formula estimates (`estimated, not measured`) |

## Brief Requirement Mapping

| Requirement | Feature | File | Where to see in app |
| --- | --- | --- | --- |
| 3 Scenarios & Seeded Data | Assam Flood, Odisha Cyclone, Uttarakhand Quake | `src/data/scenarios.ts` | Top bar scenario switcher |
| Custom SVG Map & Layers | Grid, scale, north arrow, swipe, 9 layers | `src/ui/components/MapView.tsx` | Center **Map** tab & Left panel |
| UAV Inspector & Georef | 24 frames, canvas boxes, ray-ground + 1σ | `src/domain/geo/georef.ts` | Center **UAV Inspector** tab |
| Accuracy Evaluation | Mean/Median/RMSE/P90/Max + 10 m badge | `src/ui/components/LowerPanels.tsx` | Lower **Evaluation** tab |
| GeoJSON & CSV Exports | Detections + Zones GeoJSON, CSVs + check | `src/domain/export/exporters.ts` | Top bar **GeoJSON** / **CSV** buttons |
| Routing, AI Router & Agents | Dijkstra, 6 agents + Verifier, Replay | `src/ai/agents.ts`, `src/ai/router.ts` | Right **Priorities** & **Agent Trace** tabs |
| What-If, Bottleneck, Copilot | Mutations, ↑↓ diff, bottlenecks, Q&A | `src/domain/whatif/whatif.ts`, `src/ai/copilot.ts` | Lower **What-If** tab & Right **Copilot** tab |
| Edge Pipeline Panel | Jetson Orin/Xavier estimator + 15 FPS | `src/domain/edge/estimator.ts` | Lower **Edge Pipeline** tab |

## Limitations
- Synthetic disaster layers and `SimulatedDetector` outputs are deterministic demonstrations rather than live satellite/UAV telemetry.
- Local tangent-plane WGS84 conversion assumes survey areas within a few kilometres of the scenario origin.
