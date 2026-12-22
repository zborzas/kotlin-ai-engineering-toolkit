# ANDROID — Platform engineering

## MUST

- **AND-001** — Follow the manifest, minimum and target SDK versions, permission model and runtime API behavior. Handle denied permissions, revoked permissions and unavailable services.
- **AND-002** — Use the correct lifetime for context, callbacks, listeners and resources. Do not keep Activity or View references in long-lived components.
- **AND-003** — Keep expensive I/O off the UI thread. Do not use lifecycle assumptions that the app cannot support for long-running tasks.
- **AND-004** — Define UI state explicitly. Handle process recreation and saved state only as necessary for user experience and privacy requirements.
- **AND-005** — Verify Android behavior on the supported API levels. Distinguish unit tests from instrumented tests and device tests.
- **AND-008** — For Android BLE, verify permissions and adapter state on the supported SDK versions. Handle permission loss during a session.
- **AND-011** — Document non-obvious platform contracts: permissions, SDK gates, lifecycle owner, thread requirements and behavior after process recreation when applicable. For apps with persistent local data, document the OS backup and device transfer policy. Verify the manifest and applicable backup configuration. Ask the owner if the policy is unknown.
- **AND-013** — Follow the approved device-test policy. Record physical device, emulator or other environment. Do not substitute an emulator for a required physical-device check.

## SHOULD

- **AND-006** — Prefer the existing Jetpack libraries and patterns for navigation, persistence and background work. Define failure paths and behavior during configuration changes.
- **AND-007** — Record platform prerequisites for integration problems. Give reproducible steps for the emulator or device.
- **AND-009** — Use the existing Room, Retrofit, navigation and notification conventions when applicable.
- **AND-012** — Document app entry points, variants, permissions, architecture, state ownership and test environment. Link to the sources of truth.
- **AND-014** — Keep screen state and user actions with the presentation owner. Avoid View, Context or lifecycle-owner dependencies in ViewModels. Preserve approved framework contracts.
- **AND-015** — Keep screen-specific state models near their feature. Follow existing module boundaries and lifecycle-aware state collection.

## MAY

- **AND-010** — Add instrumented tests or an emulator harness if pure JVM tests cannot verify the platform behavior.
