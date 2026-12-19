# SDLC — Software Development Life Cycle

We use an iterative, gated SDLC. A milestone is complete only when its acceptance criteria and evidence are recorded.

## Lifecycle gates

1. **Discover** — define user stories, constraints, risks and measurable acceptance criteria.
2. **Design** — record architecture, data contracts, security decisions and any non-obvious trade-offs as ADRs.
3. **Implement** — develop one vertical slice on a feature branch; keep modules independently testable.
4. **Verify** — run type checks, unit tests, integration tests, browser tests and a manual SOP check.
5. **Release** — merge only after CI passes; tag releases and retain build artifacts.
6. **Operate** — monitor runtime diagnostics, collect privacy-safe error information, document incidents and prioritize fixes.

## Milestones and exit criteria

| Milestone | Scope | Exit criteria |
|---|---|---|
| M0 — Product foundation | Requirements, architecture, package contract, risk register | This control pack reviewed; scope and constraints recorded |
| M1 — Repository + scene shell | Git repo, React/Vite, Three.js scene, add/remove multiple demo objects, API + SQLite health | App builds; at least five independent demo objects coexist; health endpoint and DB migration pass |
| M2 — Hand tracking | Camera permission, MediaPipe initialization, two-hand landmarks, diagnostics | Hand count and landmarks update on webcam; stop releases camera; inference FPS measured |
| M3 — H3D package pipeline | Manifest validation, ZIP reader/writer, GLB loading, separate collision loading | Valid package imports; invalid/missing/unsafe package rejected; debug proxy toggle works |
| M4 — Gesture interaction | Pointer ray, pinch acquire, drag, open-palm release, smoothing | Gesture interaction operates only on collision proxies; mouse fallback works |
| M5 — Scene persistence | Asset library, scene save/load, transforms, migrations | Scene round-trip preserves items, asset references and transforms |
| M6 — Quality + performance | Browser tests, profiling, error recovery, accessibility | Acceptance tests pass; measured performance and known limitations documented |
| M7 — Release | CI/CD, versioning, installation and recovery SOP | Reproducible build and release checklist pass |

## Definition of Done

- Requirements and acceptance criteria are satisfied.
- Types, lint rules (once configured), unit tests and relevant integration/e2e tests pass.
- No secrets, raw webcam frames or debug dumps are committed.
- Documentation, `PROJECT_PROGRESS.md` and relevant SOPs are updated.
- A reviewer can reproduce the change from a clean checkout using the documented commands.
- No known critical security issue or data-loss issue remains open.

## Branch and commit convention

- `main`: releasable branch.
- `feature/<issue>-<short-name>`: product work.
- `fix/<issue>-<short-name>`: defect fixes.
- `docs/<short-name>`: documentation-only changes.
- Commit messages use Conventional Commits, for example `feat(scene): add additive object instances`.
