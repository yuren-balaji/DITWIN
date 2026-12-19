# Constraints, Assumptions and Risk Register

## Initial product constraints

| Area | Constraint / assumption | Handling |
|---|---|---|
| Platform | Desktop browser first; mobile and native apps are out of MVP | Target current Chromium-based browsers first; expand after validation |
| Camera | Webcam permission is required for hand interaction | Graceful denial path and mouse/keyboard fallback |
| Processing | Hand inference runs on the client | Avoid uploading video; package runtime/model assets locally for offline-capable builds where licensing permits |
| User model files | Imported packages are untrusted | ZIP path checks, size caps, schema validation, hashes and safe storage |
| 3D assets | MVP supports GLB render and collision resources inside `.h3d` | Additional formats require a separate design decision |
| Collision | MVP uses an explicit proxy mesh | No assumption of accurate physical simulation |
| Persistence | Single-user local SQLite database | Cloud sync and collaboration are future scope |
| Tracking accuracy | Relative hand position is not calibrated room-scale 6DoF tracking | Use screen-space ray + constrained drag plane in MVP |
| Browser performance | Depends on device, lighting, camera quality, model complexity and GPU | Measure on target devices; do not promise a fixed FPS before profiling |

## Provisional performance targets (to be measured, not guaranteed)

- Aim for interactive rendering at 30 FPS or better on the agreed baseline desktop.
- Keep hand inference scheduling independent from the Three.js render loop so inference cannot stall rendering unnecessarily.
- Start with at most two tracked hands.
- Start with a modest scene budget (for example, five to ten ordinary GLB assets) and increase only after profiling.
- Record actual inference FPS, render FPS, asset load time and frame-time spikes.

## Privacy and security constraints

- No raw video or camera frame persistence.
- No camera upload to backend in the MVP.
- Camera permission must be explicit, visible and revocable.
- No scripts or executable content inside `.h3d` packages.
- Validate untrusted package content and prevent path traversal during extraction.
- Hash assets so package integrity can be checked.
- Avoid collecting identifiable telemetry; local diagnostic counters are sufficient for MVP.

## Known risks

| Risk | Impact | Mitigation |
|---|---|---|
| Gesture jitter / accidental grabs | Poor usability | Landmark smoothing, dwell/debounce, hysteresis, confidence checks and cancel/release paths |
| Hand occlusion or poor lighting | Tracking loss | Show confidence/status, support recovery and provide mouse fallback |
| High-poly collision proxies | Slow raycasts | Require simplified proxy authoring and profile collision complexity |
| Large model packages | Long load times / memory pressure | Size budgets, progress display, disposal of unused GPU resources |
| ZIP-based asset attacks | File write/parse compromise | Safe extraction, allowlisted paths, limits and validation |
| SQLite schema drift | Data loss or migration failures | Versioned migrations, backups and migration tests |
| Browser/GPU variance | Inconsistent frame rate | Baseline browser/device matrix and measured diagnostics |

## Open decisions (do not silently assume)

- Exact supported browser/device baseline.
- Maximum `.h3d` compressed and expanded package sizes.
- Whether collision proxies are authored manually only or generated with an optional tool.
- Whether scene snapshots need undo/redo history in the first public release.
- Whether a later version needs room-scale AR/VR or remains screen-space 3D.
