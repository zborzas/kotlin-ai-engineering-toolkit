# COMPOSE — UI and state

## MUST

- **UI-001** — Render observable, immutable UI state. Send user actions to the state owner. Keep business and device logic outside composables.
- **UI-002** — Do not perform side effects directly during composition. Use effects with the correct keys. Cancel effects and release resources when their owner leaves.
- **UI-003** — Use stable keys for lists that can change order. Do not retain remembered values across incompatible identities.
- **UI-004** — Preserve accessibility, semantic labels, keyboard and focus behavior. Distinguish applicable loading, empty, unavailable and error states. Check contrast, including system UI, in supported themes. Check desktop resizing where applicable.
- **UI-005** — Collect state according to the lifecycle and available target APIs. Do not import Android-only APIs in shared Compose code.

## SHOULD

- **UI-006** — Use stateless reusable components where useful. Do not optimize without a need. Examine recomposition or performance before you optimize.
- **UI-007** — Test UI behavior and state transitions. Use previews or screenshots as additional evidence. Inspect images before reporting visual findings. Use visual-verification.md for comparison with a selected reference.
- **UI-008** — For desktop tools, verify large datasets, keyboard navigation, window resizing and background progress. Keep expensive I/O and scanning outside composition.
- **UI-010** — For reusable public composables, document state ownership, callbacks, slots, modifier behavior and relevant defaults. Provide verified usage examples when helpful.

## MAY

- **UI-009** — Use stateless previews and fake UI state to review components without hardware or filesystem access.
