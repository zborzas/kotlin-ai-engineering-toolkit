# KOTLIN — Language and correctness

## MUST

- **KOT-001** — Use explicit nullability and meaningful names. Do not use !! unless you verify and record the invariant.
- **KOT-002** — Use immutable values and read-only collection interfaces by default. Do not expose mutable internal state.
- **KOT-003** — Define units and distinct identifiers. Use explicit conversions for protocol, time and numeric values. Test boundaries, overflow, and signed and unsigned values.
- **KOT-004** — Do not discard exceptions or cancellation. Prefer the existing typed error model. Preserve diagnostic information without exposing secrets.
- **KOT-005** — Use exhaustive when expressions for sealed states where applicable. Verify untrusted input before conversion. Distinguish invalid, absent and zero values.
- **KOT-006** — Use monotonic time for durations and timeouts. Use Instant for actual timestamps where applicable. Convert local calendar time with explicit time zone rules. Do not discard the time of day when you calculate elapsed time.
- **KOT-011** — Put each named interface and each named concrete implementation in separate Kotlin source files. Do not create an interface solely to follow this rule. Anonymous local implementations remain local.
- **KOT-012** — Write KDoc for public types, methods, functions, constructors and properties. Document named interfaces and data models regardless of visibility. Include protected extension points in supported APIs. Describe purpose, parameters, results, units, constraints, side effects and documented failures as applicable. Use inherited documentation if it fully defines the contract. Do not repeat obvious implementation details.
- **KOT-013** — Use explicit internal visibility for declarations that must be accessible only within the module. Use private when access must be narrower. Use protected only for required subclass access. Expose public declarations only when they are part of an approved API. Preserve required override visibility and check compatibility before you change an existing public API.
- **KOT-014** — Document observable concurrency contracts. Include thread requirements, cancellation, callback order, callback failures and resource ownership where applicable.
- **KOT-015** — For public API changes, document availability, experimental status, deprecation and the replacement or migration path. Follow ARCH-006.

## SHOULD

- **KOT-007** — Keep each function focused on its purpose. Use idiomatic expressions only if they make the code clearer. Use data classes for values, not mutable resources with identity.
- **KOT-008** — Do not optimize without a demonstrated need. Test subtle equality, numeric and time behavior.
- **KOT-009** — Use value classes or typed identifiers at public domain boundaries if they prevent likely mix-ups. First verify export and serialization compatibility.
- **KOT-016** — Use a short KDoc summary, Markdown links and relevant tags. Prefer verified examples for non-obvious API use. Use the optional KDoc template when useful.
- **KOT-017** — Use guard clauses and explicit decisions when they clarify control flow. Prefer named values or a simple loop over an opaque chain.
- **KOT-018** — Prefer injected classes for services. Use object for intentional single-instance behavior or cohesive constants. Avoid uncontrolled global mutable state.

## MAY

- **KOT-010** — Use sealed interfaces, inline classes or extension functions if they improve the API without making behavior unclear.
