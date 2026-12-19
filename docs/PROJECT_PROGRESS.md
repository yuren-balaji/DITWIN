# Project Progress — HandStage 3D

> Update this file at the end of every implementation task. Status must reflect observed evidence, not intention.

## Current release

- Release: `0.1.0-dev`
- Overall status: `SPECIFICATION BASELINED — IMPLEMENTATION NOT STARTED`
- Last updated: `2026-12-07`

## Milestone tracker

| Milestone | Status | Evidence / exit criteria | Blockers |
|---|---|---|---|
| M0 — Product foundation | In progress | Product requirements, architecture, H3D manifest contract, SDLC, SOP, constraints and AI master prompt drafted | Review package constraints and platform assumptions |
| M1 — Repository + scene shell | Not started | React/Vite app, Three.js scene, additive demo objects, Fastify API, SQLite health and migration | Awaiting repository bootstrap |
| M2 — Hand tracking | Not started | Webcam + MediaPipe, up to two hands, tracking diagnostics | Depends on M1 |
| M3 — H3D package pipeline | Not started | Import/validate package; separate model and collision resources | Depends on shared contracts and scene shell |
| M4 — Gesture interaction | Not started | Collision-proxy ray selection, pinch-grab, drag, open-palm release | Depends on M2 and M3 |
| M5 — Scene persistence | Not started | Save/load scene and asset references using SQLite | Depends on M1 and M3 |
| M6 — Quality + performance | Not started | Automated and manual tests, profiling and recovery behavior | Depends on M2–M5 |
| M7 — Release | Not started | CI/CD, release checklist and versioned build | Depends on M6 |

## Current decisions

1. Browser-first desktop application.
2. React + TypeScript + Vite, Three.js, MediaPipe Tasks Vision, Fastify and SQLite.
3. Portable `.h3d` ZIP package contains `manifest.json`, `model.glb`, `collision.glb` and optional `preview.webp`.
4. Collision proxy is separate and is the target for normal selection raycasts.
5. Raw webcam frames are transient and are not persisted.
6. MVP manipulation uses a hand-pointer ray and camera-facing drag plane; full physics and room-scale tracking are out of scope.

## Task log

| Date | Task | Result | Evidence |
|---|---|---|---|
| 2026-12-07 | Initial project definition | Drafted | Project control pack |

## Next task

Bootstrap the Git repository and React/TypeScript/Vite frontend. Confirm Node/npm versions and create the first clean commit. Then add the Three.js scene shell and Fastify/SQLite health path.
