# VIS — Evidence-driven visual verification

Use for an implemented screen with a selected visual reference. Read ui-design.md and the applicable platform rules. A reference must be user-owned or authorized.

## MUST

- **VIS-001** — Resolve one target screen and its selected reference. Preserve the original image. Stop if the target or reference is ambiguous or cannot be inspected.
- **VIS-002** — Treat the selected image as the visual target for its depicted state. Preserve functional contracts, truthful data, accessibility and approved shared design conventions. Resolve conflicts first.
- **VIS-003** — Actually inspect the reference and fresh actual captures as images. A path, hash, capture command or text description does not prove visual inspection.
- **VIS-004** — Record comparable conditions: build, state, fixture, viewport, density, theme, font scale, locale and system chrome. Record unknowns. Do not infer exact design tokens from pixels.
- **VIS-005** — Record meaningful differences before edits, with stable IDs, region, expected/observed appearance, severity, classification, evidence and acceptance criteria. Prioritize functional and accessibility problems.
- **VIS-006** — Refine only approved presentation scope. Use synthetic fixtures or authorized test data. Do not hardcode reference content, replace functionality with an image or modify production data.
- **VIS-007** — Rebuild, recapture and inspect after each correction. Run applicable behavior and regression checks. Stop at the iteration limit or if fresh inspection is unavailable.
- **VIS-008** — Preserve immutable approved references and screenshot baselines. Do not self-approve visual results or update goldens without approval. Report remaining mismatches and missing checks.
- **VIS-009** — When consolidating visual reports, inspect linked evidence and reconcile contradictions. Distinguish historical findings, current defects, approved deviations, product decisions and unverified checks.

## SHOULD

- **VIS-010** — Use three correction iterations per screen by default. Use unique run IDs and evidence paths. Recheck affected shared components and relevant alternate states.
- **VIS-011** — Verify screenshot findings with suitable semantics, interaction and accessibility checks. Use measurements or overlays only under comparable conditions. Do not claim pixel-perfect equivalence from a similarity score.
