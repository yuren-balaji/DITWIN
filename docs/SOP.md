# Standard Operating Procedures (SOP)

## SOP-01: Start a development task

1. Read the relevant product requirement and current progress entry.
2. Create or identify an issue with scope, acceptance criteria, risks and test plan.
3. Create a branch from the latest `main` using the branch naming convention.
4. Inspect existing code and tests before editing. Do not rewrite modules without evidence that it is necessary.
5. Keep the change limited to one reviewable vertical slice.

## SOP-02: Implement and verify

1. Add or update types/contracts before wiring UI behavior.
2. Add tests for pure logic first (gesture math, state transitions, manifest validation, transforms).
3. Implement the smallest production change that satisfies the acceptance criteria.
4. Run formatting/lint (once configured), type checks, unit tests, integration tests and build.
5. Run the manual test steps for camera permissions, scene interaction or asset import when relevant.
6. Record measured results; do not report an unrun test as passed.

## SOP-03: Commit and review

1. Review `git diff` and ensure no generated build output, secrets, personal video or database files are included.
2. Use a Conventional Commit message.
3. Push the feature branch and open a pull request.
4. Require CI success and review of schema/package changes.
5. Merge only after acceptance criteria pass.

## SOP-04: Asset package authoring

1. Create the visible model as `model.glb`.
2. Create a separate simplified collision model as `collision.glb`.
3. Write `manifest.json` with package version, IDs, units, file paths, hashes and interaction configuration.
4. Validate file names, hashes, sizes and JSON Schema.
5. Package into a ZIP container with the `.h3d` extension.
6. Import it into a clean test scene and verify the collision debug overlay aligns with the visible model.

## SOP-05: Camera and privacy verification

1. Camera access must be initiated by a clear user action.
2. Show visible camera/tracking state and an explicit Stop control.
3. Confirm camera tracks are stopped when the user stops tracking or leaves the workspace.
4. Confirm raw video frames are not written to the database, logs or analytics.
5. Verify the app remains usable through mouse/keyboard controls when camera access is denied.

## SOP-06: Release and rollback

1. Confirm all CI checks pass on the release commit.
2. Run database migrations against a copy of the current database before production migration.
3. Back up SQLite database and asset storage before a release that changes persistence/package schemas.
4. Publish a versioned build and release notes.
5. If a release causes data corruption, stop writes, preserve the affected database, roll back the app build and restore from the verified backup only after diagnosing the cause.
