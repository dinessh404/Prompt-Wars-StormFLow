# StormFlow: 3-Hour Build Instructions

Build a web app called **StormFlow**. It is an agentic AI system that helps emergency teams assess a disaster and decide where to send help first. It is for the PromptWars × TechSpark competition and supports ISRO's Disaster Management Support Programme and Earth Observation work.

Work alone and don't ask questions. If something is unclear, make a sensible choice and note it in PLAN.md.

**Golden rule: I have 3 hours. A small app that works beats a big app that is broken. Build in stages. Do not start a stage until the previous one runs with no console errors. After each stage, tell me "CHECKPOINT N passed" in one line.**

**Name:** only "StormFlow" (header, tab title, README, file names like `stormflow-detections.geojson`). Don't invent a longer title.

**Three rules:**
1. The app must work with **no API key and no internet**. Real AI is an optional upgrade.
2. Keep logic out of screens. Math and AI calls live in `domain/` and `ai/`. Screens only display.
3. All data is **synthetic**. Say so in the footer.

---

## STAGE 0: Plan (10 min)

Create `PLAN.md` (half a page): folder layout, data flow, and the stage checklist below. Then scaffold.

**Tech:** Vite + React + TypeScript, plain CSS (no Tailwind, no UI kit), Zod, Vitest. Self-host fonts with @fontsource. No map tiles, no CDNs.

```
src/
  domain/   geo/ (georeferencing)  spatial/ (roads, routing)  priority/  whatif/  export/  edge/
  data/     scenarios (flood, cyclone, quake) + seeded random generator
  ai/       router, config, agents, copilot
  state/    app store
  ui/       screens and components only
  styles/   tokens.css, base.css
tests/
```

---

## STAGE 1: Shell, data and map (35 min)

**Data (keep it small but believable).** Everything is generated in a local metric grid (east/north metres) around a real lat/lon origin, using a seeded random generator so results are always the same.

Build **one fully polished scenario** and **two lighter ones that use the same code**:
1. **Flood, Brahmaputra floodplain, Assam** (polished): washed-out bridge, cut-off villages. Boats and helicopters matter most.
2. **Cyclone, Odisha coast**: storm surge, blocked coastal road, crowded shelters.
3. **Earthquake and landslide, Uttarakhand**: collapsed buildings, blocked mountain road, one access corridor.

Each scenario has: about 25 road segments (with status: open, flooded, blocked), about 20 buildings with damage grade (none, minor, major, destroyed), 4 to 5 zones (named Zone A, B, C, ...), a coarse population per zone, 6 facilities (hospitals, shelters, a helipad), 8 resources (ambulance, boat, helicopter, rescue team, supply truck, each with capacity, speed, base and availability), and a flood or damage polygon.

Include **layer descriptions** for: Before optical, After optical, SAR (all-weather), Hyperspectral. Draw them as simple procedural SVG or canvas tints (for example, SAR shows a dark flood patch). Label SAR and hyperspectral as "synthetic". Show a "Data Sources" strip with each source's type, acquisition time and age, plus one data-quality score.

**Map:** a custom SVG map with a coordinate grid and labels, scale bar, north arrow, live lat/lon readout, and legend. Layer toggles with opacity sliders: Before/After, SAR, Hyperspectral, Affected zones, Roads, Facilities, Population and resources. Add a before/after swipe slider. Clicking any item opens a details panel.

**Layout (desktop):** top bar, left panel (data sources and layers), centre tabs (**Map / UAV Inspector / Compare**), right panel (Priorities, Agent Trace, Copilot), bottom telemetry strip, lower tabs (**Evaluation / What-If / Edge Pipeline**). On tablet the side panels become drawers. On mobile (≤ 640px) use a single column. Nothing scrolls sideways.

The app opens on the Flood scenario. A scenario switcher in the top bar changes all three.

> **CHECKPOINT 1:** all three scenarios load, the map shows every layer, no console errors.

---

## STAGE 2: UAV detection and georeferencing (35 min)

**UAV Inspector.** Do **not** build a full video pipeline. Instead:
- Create about 24 "frames" along a survey path. Each frame has telemetry: GPS lat, lon, altitude (with small noise), yaw, pitch, roll, UTC timestamp.
- Use one camera model (focal length, principal point, small lens distortion).
- Place ground-truth objects (people, vehicles, buildings, flooded areas, a bridge, debris) in the scenario's local grid. For each frame, **project them forward into pixel coordinates** with the camera model, add small pixel noise, miss some objects and add a few false alarms. These are the "detections" (a `SimulatedDetector`).
- Draw each frame on a canvas as a simple top-down scene with boxes showing class, confidence, damage level and track ID. Show damage with **a symbol plus text, never colour alone**.
- Controls: frame slider, play/pause, class filter buttons, confidence slider. If nothing passes the filter, show a friendly empty message.

**Georeferencing (must be mathematically correct):** for each detection, work backwards from pixels to a real location:
1. Take the box's bottom-centre pixel and remove lens distortion.
2. Turn it into a ray from the camera.
3. Rotate the ray with yaw, pitch and roll.
4. Intersect the ray with the ground (ground height = drone altitude minus terrain height). Reject rays that point above the horizon, with a clear reason.
5. Convert the east/north offset to latitude and longitude (WGS84).
6. Uncertainty: a simple seeded Monte Carlo (50 samples is enough) that wiggles GPS, angles and pixel error. Output a 1σ radius, draw it as an error circle on the map.

Detections appear on the map as georeferenced markers.

**Accuracy panel (Evaluation tab):** compare estimated against true positions. Show mean, median, RMSE, 90th percentile and max error, plus a histogram and a per-frame error line (plain SVG). Show one big badge: **"Mean positional error X.XX m vs 10 m target: PASS / FAIL"**. Add two toggles that recompute live: "double GPS noise" and "add 5° angle bias".

> **CHECKPOINT 2:** detections appear in the inspector and on the map, the accuracy badge shows a real number, no console errors.

---

## STAGE 3: Exports (10 min)

- **GeoJSON** (RFC 7946, coordinates `[lon, lat, alt]`): one Point per detection with properties `id, object_class, confidence, damage_grade, bbox_x, bbox_y, bbox_w, bbox_h, frame_index, timestamp_utc, lat, lon, alt_m, georef_sigma_m, track_id`. Add a second GeoJSON with polygons for flood or damage zones and priority zones.
- **CSV:** the same fields, with a header row and proper escaping.
- Also export the accuracy evaluation as CSV.
- Check every export before download and show a green "valid" tick or a clear error. The top bar has one-click **GeoJSON** and **CSV** buttons.

> **CHECKPOINT 3:** both files download and validate.

---

## STAGE 4: Routing, AI router and agents (45 min)

**Routing (real, in `domain/spatial`).** Build a road graph from the segments. Blocked or flooded roads are removed or slowed. Use Dijkstra or A*. For each zone report: reachable, degraded, or cut off, and ETA by vehicle type. Also find the nearest open hospital and shelter and the population in cut-off zones. Distances come from road geometry, not straight lines.

**Model router (`ai/router.ts`):** one function the whole app uses to call AI.
- If the user pastes a Gemini API key, call the real API (with a timeout and one retry, and Zod validation of the response).
- If there's no key, or any call fails, use the built-in rule-based engine. **Fall back automatically for each call.**
- Always show a header badge: `LIVE · model-name` or `SIMULATED · rule engine`.
- Model IDs live in an editable config file, never hardcoded in logic:
  - Fast / triage: `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-4-hydrogen`
  - Deep reasoning: `gemini-4-neon`, `gemini-4-argon`, `gemini-4-carbon`
- If a model ID isn't found, show a message naming it, fall back for that call, and let the user edit the ID.
- **"AI Models & API Key" drawer:** a global model selector, a per-agent override, and three modes (Auto, Manual, Simulated only). The key stays in memory only, is masked, and is never logged. Add "Test key" and "Clear key" buttons.
- The AI only explains facts computed by the code. It never invents coordinates, counts or routes.

**Agents.** They run in order and share one results object. Each one computes real results from the code first (the simulated engine writes specific narrative using real IDs, numbers and ETAs; a real model only rephrases it).
1. **Multi-Source & Change Detection:** combines before/after, SAR, hyperspectral, UAV, roads, population, facilities and resources. Outputs evidence per zone and a data-quality score.
2. **Object & Damage:** counts people, vehicles and buildings, and gives damage per zone with confidence and visibility notes.
3. **Georeferencing & Accuracy:** reads the Stage 2 results, compares them with the 10 m target, flags uncertain detections and suggests fixes (fly lower, re-fly, add ground control points).
4. **Spatial Reasoning & Access:** uses the routing results. Reports reachable, degraded and cut-off zones, nearby facilities, population at risk, and any contradiction between sources (for example, optical says dry but SAR says flooded).
5. **Response Planning:** scores each zone from damage severity, people exposed, vulnerability, access difficulty, time criticality and facility dependency. Show a stacked bar of the factors per zone. Assign resources within capacity limits, with routes drawn on the map, ETAs and plain reasons (for example "Boat-3 goes to Zone C because it is the only asset that can cross flooded road R7. ETA 14 min.").
6. **Verifier (last):** simple PASS / WARN / FAIL checks: routes avoid blocked roads, no resource is over-assigned, detection counts agree, error within 10 m, ranking matches the stated weights. On FAIL, re-plan once.

**Agent Trace panel:** a vertical timeline. For each step show inputs, tools used, output summary, duration, a LIVE/SIMULATED badge, model name and check status. Steps expand to raw JSON. Add a "Replay" button that animates through the steps.

> **CHECKPOINT 4:** with no API key, all agents run and the trace and priorities appear. Routes show on the map. Fake a failed call and confirm the app falls back with a toast saying "using built-in engine".

---

## STAGE 5: What-If, Bottleneck and Copilot (25 min)

**What-If tab.** Controls: block or reopen a road or bridge, raise the water level, **SAR-only mode** (optical unavailable, so confidence drops and uncertainty grows), ground a resource, move time forward (T+0, 6, 12, 24 h). Every change reruns routing, priorities and allocation in the code (should feel instant), then refreshes the narrative. Show a **before vs after comparison**: rank changes with ↑↓ arrows, ETA changes, newly cut-off zones, people left unserved. Add Undo and Reset.

**Bottleneck list.** Try reopening each blocked road or bridge, and adding each unavailable resource, one at a time. Rank them by benefit with real numbers (for example "Reopening Bridge B2 cuts average ETA by 11 min and restores access to 3,400 people.").

**Copilot chat.** It answers **only** from the current scenario's results. Include suggested questions: "Which hospital is still reachable?", "Why is Zone 3 priority 1?", "What if Bridge B2 fails?", "Where should the helicopter go first?". Answers contain clickable IDs that focus the map. For anything outside the data, reply "I don't have data for that in this scenario." Use simple keyword matching offline, and the router when a key exists.

> **CHECKPOINT 5:** blocking a bridge changes the ranking and ETAs, the bottleneck list shows numbers, five copilot questions are answered.

---

## STAGE 6: Edge panel, polish and checks (30 min)

**Edge Pipeline tab (clearly labelled "estimated, not measured").** Dropdowns for Jetson model (Orin Nano, Orin NX, Xavier NX, AGX Orin), precision (FP32, FP16, INT8), input size (640, 960, 1280), and **Edge mode vs Full mode** (edge sends only detections, not video). A simple formula table gives estimated FPS, latency, power and bandwidth saved, plus a gauge for the 15 FPS goal. Show the pipeline stages (capture, decode, resize, inference, NMS, georeference, write GeoJSON, send) as latency bars. Add a short `edge/README.md` describing the ONNX export, TensorRT build and inference loop (documentation only).

**Look and feel.**
- **Forbidden:** dark neon dashboards, glassmorphism or blur, glowing or purple-blue gradients, emoji icons, a pile of identical cards, default Tailwind look, overlapping badges, crowded sidebars.
- **Style:** a calm daylight "survey office" look, like a clean weather-map tool combined with precise space-agency instruments. Warm off-white background, 1px lines instead of shadows, 2px max corner radius, plenty of whitespace. Make a simple SVG logo (flow lines or isobars, not a cloud or lightning bolt) beside the "StormFlow" wordmark.
- **Colours in `tokens.css`:**
```
--canvas:#F6F5F0;  --canvas-2:#EEECE4;  --border:#D6D3C9;
--ink:#101820;  --ink-2:#3A444F;  --ink-3:#6B737C;
--urgent:#B7611F;  --verified:#1F7A74;  --severe:#A3261B;
--water:#2F6F8F;  --sar:#5B5F97;
Damage: none #7C9A92, minor #D9B44A, major #D2772B, destroyed #A3261B
```
- **Fonts:** Newsreader for the wordmark and headings, IBM Plex Sans for the interface, **IBM Plex Mono with tabular numbers** for every coordinate, error value, FPS, latency, timestamp and score. Right-align number columns.
- **Top bar:** logo and name, scenario switcher, LIVE/SIMULATED badge, "AI Models & API Key" button, Run button, GeoJSON and CSV buttons, and two quiet outline badges ("PromptWars × TechSpark" and "ISRO DMSP · Earth Observation"). Under about 1100px, move secondary items into a menu.
- **Bottom strip:** drone telemetry in monospace (lat, lon, alt, yaw, pitch, roll, frame, UTC time, mean error vs 10 m).
- **Overview text** (plain language, in a collapsible intro): StormFlow is an agentic AI system for disaster assessment and emergency response. It supports disaster management and Earth Observation workflows, including ISRO's Disaster Management Support Programme. It is designed for current and future satellite data (optical, SAR, hyperspectral) and drone imagery, and targets a mean georeferencing error of 10 m or less.
- **Footer:** "StormFlow · PromptWars × TechSpark · Prototype with synthetic demonstration data. No real emergency data is used."
- **Accessibility:** visible focus outlines, keyboard use, ARIA labels, good contrast, respect `prefers-reduced-motion`. Use motion only for pipeline progress, agent status and route drawing.
- **Friendly states (no blank panels):** no API key (calm info banner), invalid key, unknown model, offline or rate limit (toast), no detections, empty filters, no resources, unreachable zone. Wrap each major panel in an error boundary.

**Tests (keep them focused).** Vitest tests for: rotations, a camera pointing straight down at 100 m maps the centre pixel directly below the drone, lat/lon round trip (under 1 cm), distance calculation, routing with a blocked road, no resource over-allocation, GeoJSON validity, router fallback on a failed call, and same-seed same-result.

**Final checks:**
1. `tsc --noEmit`, tests and `vite build` all pass.
2. In the browser preview: all 3 scenarios load, every layer toggles, every tab opens, two what-ifs work (including SAR-only), exports validate, the no-key path works, and the layout looks right at 390, 768 and 1440 px wide.
3. **The browser console has zero errors and zero warnings.** Fix everything, including React key warnings.

**README (short):** what StormFlow is (with the ISRO link), `npm i && npm run dev`, how to add an API key and edit model IDs, an architecture sketch, the georeferencing math, accuracy results, and limitations. Include a table mapping each brief requirement to its feature, file and where to see it in the app. Be honest about what is **simulated** (detections, SAR and hyperspectral layers, edge estimates) and what is **truly computed** (georeferencing, uncertainty, routing, prioritisation, allocation, exports).

---

## IF YOU FALL BEHIND

Cut in this order (never cut Stages 1 to 4):
1. Edge panel animations and gauge (keep the table)
2. Copilot's real-model mode (keep keyword matching)
3. The two lighter scenarios' extra detail
4. Replay animation
5. Bottleneck list (keep the before/after diff)

## START NOW

Create `PLAN.md`, then work through Stages 0 to 6 in order. Report each checkpoint in one line. Finish with a short summary: what was built, test results, and confirmation that the console is clean.