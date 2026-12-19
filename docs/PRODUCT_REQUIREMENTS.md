# Product Requirements — HandStage 3D

## 1. Product statement

HandStage 3D is a webcam-driven 3D scene editor. A user can add multiple independently managed 3D assets to a shared scene and interact with them through hand gestures. Each asset includes a render model, a separate interaction/collision proxy, and machine-readable metadata in a portable package.

## 2. MVP functional requirements

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-01 | Start/stop webcam tracking with explicit permission | Camera state is visible; stop releases the media stream |
| FR-02 | Detect up to two hands | Tracking panel displays detected hand count and handedness |
| FR-03 | Show live tracking diagnostics | Camera state, tracking state, inference FPS, render FPS and last gesture are visible |
| FR-04 | Add multiple assets into one scene | Adding a second asset does not replace or mutate the first |
| FR-05 | Select using a hand pointer/ray | Selection is resolved against collision proxies only |
| FR-06 | Pinch-to-grab and open-palm-to-release | Gesture state machine has debouncing and hysteresis; object follows the configured drag plane |
| FR-07 | Keep render and collision geometry separate | H3D package has separate `model.glb` and `collision.glb` entries |
| FR-08 | Validate H3D metadata | Invalid manifest, missing files, unsupported versions and oversized packages are rejected with clear errors |
| FR-09 | Save and reload scenes | Scene object IDs, transforms, asset references and scene settings survive restart |
| FR-10 | Provide keyboard/mouse fallback | Core scene selection and transform operations remain possible without a camera |

## 3. Later requirements (not MVP blockers)

- Two-hand scaling and rotation.
- Custom gesture bindings per asset.
- Collision proxy editor and automatic proxy suggestions.
- Undo/redo and scene version history.
- Multiple scene tabs and asset-library search.
- Optional physics simulation.
- Optional cloud sync or multi-user collaboration.

## 4. Gesture contract for MVP

| Gesture | Action | Notes |
|---|---|---|
| Pinch (thumb-index distance below threshold) | Acquire/select and hold | Must be stable for a short confirmation window to avoid flicker |
| Open palm | Release | Release must work even if the pointer is no longer over the object |
| Point/hand pointer | Aim/select target | Pointer ray is cast against the collision layer |
| Two-hand pinch | Reserved for later scale/rotate | Do not ship until one-hand interaction is stable |

## 5. Scene rules

- A scene contains zero or more scene items.
- A scene item references an asset package and owns its own transform.
- Multiple instances may reference the same asset package.
- Removing one scene item must not delete the underlying asset package.
- An asset's collision proxy follows the same root transform as its render model, but can have its own local transform and geometry.
- Collision meshes must be excluded from visible rendering and normal render selection.

## 6. Runtime status panel

The application must report, at minimum:

- Camera permission and stream status.
- Hand Landmarker initialization/tracking status.
- Detected hand count.
- Inference FPS and renderer FPS (measured, not guessed).
- Active gesture and selected object ID.
- Scene item count.
- API and database health.
- Current asset/package validation errors.
