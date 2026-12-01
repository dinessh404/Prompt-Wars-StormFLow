# StormFlow — Clean Architecture Plan (Nothing × Apple Daylight Precision)

**Tagline:** *Chaos in. Clarity out.*  
**Challenge:** PromptWars × TechSpark (ISRO DMSP & NavIC Disaster Response)

## Modular Folder Structure
```
src/
  domain/
    types.ts          # Core domain types (Scenarios, NavIC, Weather, Detections, Routes, Agents)
    geo/
      coords.ts       # Local ENU <-> WGS84 tangent-plane math + distanceM
      georef.ts       # Pinhole + radial distortion, RPY rotation, ray-ground hit, 50-sample Monte Carlo 1σ
    spatial/
      routing.ts      # Dijkstra road graph (open/flooded/blocked) + nearest Hospital/Shelter lookup
    priority/
      planner.ts      # Multi-factor zone scoring + capacity-constrained resource allocation
    whatif/
      whatif.ts       # Live bottleneck simulator (road/bridge block, SAR-only/heavy rain, unit reallocation)
    export/
      exporters.ts    # Zod-validated RFC 7946 GeoJSON + CSV exports
    edge/
      estimator.ts    # Embedded GPU (Jetson) latency/FPS/bandwidth estimator
  data/
    rng.ts            # Deterministic Mulberry32 PRNG + Box-Muller normal
    scenarios.ts      # Tamil Nadu first: Chennai Flood (default), Cuddalore Cyclone, Nilgiris Landslide
    uav.ts            # 24-frame UAV survey + NavIC L1/L5/S-band constellation telemetry + SimulatedDetector
  ai/
    config.ts         # Editable Gemini model IDs + modes (Auto, Manual, Simulated)
    router.ts         # Unified model router (Gemini API with timeout/retry/Zod + deterministic fallback)
    agents.ts         # Change & Damage, NavIC & Georef, Spatial/GIS, Response Planning, Verifier
    copilot.ts        # Scenario-grounded Q&A (offline keyword + optional Gemini)
  state/
    store.tsx         # App state provider (scenario, layers, What-If, UAV/NavIC, AI pipeline)
  ui/
    components/       # SplashIntro, TopBar, NavicWeatherView, MapView, DroneVideoFeed,
                      # RightPanel (Priorities/Trace/Copilot), DiagnosticsDrawer (Accuracy/What-If/Edge),
                      # AiConfigDrawer, SystemOverviewModal, ErrorBoundary
  styles/
    tokens.css        # Nothing × Apple daylight tokens (#F6F5F0, #101820, #D6D3C9, #C2410C, #0F766E, #A3261B)
    base.css          # Hairline grid, dot-matrix accents, tabular-nums, responsive layout
tests/
  stormflow.test.ts   # Focused Vitest suite (rotations, nadir hit, WGS84 <1cm, routing, GeoJSON, AI fallback, seed)
```
