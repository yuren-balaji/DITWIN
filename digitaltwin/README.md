# HandStage 3D — Project Control Pack

A browser-based 3D workspace controlled by webcam hand gestures. The scene is additive: users can place multiple independent 3D assets in one scene. Each asset carries its own metadata and a collision proxy that is separate from its visible render model.

## Product objective

Build a local-first desktop web application in which a user can:

1. Start webcam hand tracking and see tracking diagnostics.
2. Add multiple 3D assets to one scene without replacing existing objects.
3. Select and manipulate an asset using hand gestures.
4. Use a separate collision proxy for interaction rather than the visible render mesh.
5. Import/export versioned `.h3d` asset packages.
6. Save and reload scenes through a SQLite database.

## Initial stack

- UI: React + TypeScript + Vite
- Rendering and picking: Three.js
- Hand tracking: MediaPipe Tasks Vision Hand Landmarker
- API: Node.js + Fastify
- Database: SQLite
- Tests: Vitest + Playwright
- CI/CD: GitHub Actions
- Source control: Git + GitHub

## Repository layout target

```text
handstage-3d/
├── apps/
│   ├── web/                 # React UI, Three.js scene, hand tracking
│   └── api/                 # Fastify API and SQLite access
├── packages/
│   ├── shared/              # Shared TypeScript contracts and validators
│   └── h3d/                 # .h3d package reader/writer and validation
├── assets/
│   └── examples/            # Small, redistributable sample assets
├── docs/
│   ├── PRODUCT_REQUIREMENTS.md
│   ├── ARCHITECTURE.md
│   ├── SDLC.md
│   ├── SOP.md
│   ├── AI_MASTER_PROMPT.md
│   ├── CONSTRAINTS.md
│   └── PROJECT_PROGRESS.md
├── schemas/
│   └── h3d-manifest.schema.json
└── .github/workflows/       # CI/CD pipelines
```

## Getting started

The stack and build sequence are defined in the docs. The initial implementation should be developed as small, testable vertical slices rather than generating the entire application in one pass.
