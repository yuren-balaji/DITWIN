# Architecture — HandStage 3D

## 1. System boundaries

```text
Webcam
  │ video frames (ephemeral)
  ▼
MediaPipe Hand Landmarker ──► Gesture State Machine
                                  │ normalized hand pointer + gesture events
                                  ▼
                         Interaction Controller
                                  │ ray / drag / transform commands
                                  ▼
React UI ───────────────► Three.js Scene Runtime
                                  │
                  ┌───────────────┴────────────────┐
                  ▼                                ▼
          Visible render graph             Collision proxy graph
          (model.glb)                      (collision.glb)
                  │                                │
                  └────────── shared item transform ┘

React UI ──HTTP──► Fastify API ──► SQLite
                       │
                       └────────► Asset package storage (.h3d)
```

## 2. Main modules

### Web application

- `camera`: requests/releases camera access and owns the video element.
- `hand-tracking`: MediaPipe initialization, frame scheduling, landmark normalization and diagnostics.
- `gesture-engine`: smoothing, thresholds, hysteresis, gesture state transitions and event emission.
- `scene-runtime`: Three.js renderer, scene graph, camera, lights and render loop.
- `asset-runtime`: reads H3D packages and loads render/collision resources.
- `interaction`: maps hand events to raycasts and object transform commands.
- `scene-state`: scene items, selection, undoable commands and serialization.
- `telemetry`: measured FPS, counts, latency and error states.

### API and persistence

- Fastify exposes validated scene and asset endpoints.
- SQLite stores scene metadata, asset metadata, scene-item transforms, settings and non-sensitive interaction events.
- Binary package data is stored on disk; the database stores stable IDs, versions, hashes and storage paths.
- Use migrations for every schema change. Enable foreign keys and WAL mode. All writes that span multiple rows use transactions.

## 3. H3D asset package

An `.h3d` file is a ZIP container with a versioned manifest:

```text
example.h3d
├── manifest.json
├── model.glb
├── collision.glb
└── preview.webp        # optional
```

The manifest references the two GLB files independently. `model.glb` is the visual representation. `collision.glb` is the interaction proxy and is loaded into a separate, non-rendered collision layer. Do not infer collision geometry from the visible mesh at runtime.

## 4. Collision policy

- MVP supports triangle-mesh proxy collision loaded from `collision.glb`.
- The collision proxy is invisible in normal mode and can be displayed in a debug overlay.
- Raycasting is restricted to collision objects/layers.
- Keep proxies low-poly and authored for interaction, not visual fidelity.
- The package validator verifies the proxy entry exists and is declared in the manifest.
- The initial interaction system is ray-based picking and drag-plane manipulation, not a full rigid-body physics engine.

## 5. Data model (logical)

- `assets`: asset ID, name, package version, package hash, storage path, manifest JSON, created/updated timestamps.
- `scenes`: scene ID, name, scene settings JSON, created/updated timestamps.
- `scene_items`: item ID, scene ID, asset ID/version, transform JSON, item metadata JSON, sort order.
- `interaction_events`: event ID, scene ID, item ID nullable, event type, timestamp, safe diagnostic payload JSON.
- `app_settings`: key, value JSON, updated timestamp.

Do not store webcam frames, face imagery, or raw camera recordings in SQLite.

## 6. Asset import security

- Reject ZIP path traversal, absolute paths, duplicate critical filenames and unexpected executable content.
- Enforce configurable package-size and expanded-size limits.
- Validate manifest schema and referenced file hashes before registration.
- Treat all asset metadata as untrusted input.
- Do not execute scripts or arbitrary code from an asset package.

## 7. Design decisions

| Decision | Choice | Reason |
|---|---|---|
| Render format | glTF 2.0 / GLB | Open 3D interchange format and supported by Three.js GLTFLoader |
| Package | ZIP-based `.h3d` | Keeps visual mesh, proxy and metadata portable as one asset |
| Collision | Separate `collision.glb` | Decouples interaction quality/performance from render detail |
| Tracking | MediaPipe Hand Landmarker | Provides image and world landmarks for multiple hands |
| Initial persistence | Local SQLite | Reliable local persistence without cloud dependency |
| Initial interaction | Raycast proxy + drag plane | Bounded MVP that can be tested and tuned |
