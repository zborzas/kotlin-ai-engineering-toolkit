# Technical English style guide

## Purpose

This toolkit uses controlled technical English. The style follows principles from ASD-STE100, Issue 9 (January 2025). It is a project convention, not a verified ASD-STE100 conforming publication.

## Write instructions

- Put the condition before the action when the reader needs the condition first.
- Start the instruction with a direct action verb.
- Limit an instruction sentence to 20 words.
- Use a separate sentence for each action, except when actions occur together.
- Use a vertical list for complex sequences.
- State the expected result and the action for a failure.
- Do not put instructions in informational notes.

## Write descriptions

- Limit each descriptive sentence to 25 words.
- Use active voice when the actor is known.
- Give each paragraph one topic. Use no more than six sentences in a paragraph.
- Use one term for each concept. Define new technical terms and abbreviations at first use.
- Use articles where necessary. Do not omit words to make a sentence shorter.
- Do not use contractions, ambiguous pronouns or unnecessary synonyms.

## Preserve engineering meaning

- Keep rule IDs and priority headings (MUST, SHOULD, MAY).
- Keep approved requirement text and references unchanged when you quote them.
- Keep code, API names, identifiers, paths, commands, units and protocol values exact.
- Mark conditions, assumptions, exceptions and unknown results explicitly.
- Do not remove security, compatibility, risk or verification constraints to shorten text.

## Project technical terms

Use the following terms consistently. Project contracts can define more specific terms.

| Term | Meaning in this toolkit |
| --- | --- |
| KMP | Kotlin Multiplatform |
| BLE | Bluetooth Low Energy |
| GATT | Generic Attribute Profile |
| ATT | Attribute Protocol |
| API | Application programming interface |
| DI | Dependency injection |
| TDD | Test-driven development |
| UI | User interface |
| QA | Quality assurance |
| SRS | Software requirements specification |
| SDD | Software design description |
| IDD | Interface design description (use the project definition) |
| QMS | Quality management system |
| ADR | Architecture decision record |
| KDoc | Kotlin code documentation |
| Dokka | Kotlin API documentation engine |
| OpenAPI | Description format for HTTP API contracts |
| CI | Continuous integration |
| session identity | Identity that distinguishes one connection session from another |
| terminal outcome | Final result of an operation |
| uncertain outcome | Result with no confirmed device completion |
| checksum verification | Comparison of checksums with the approved algorithm |
| evidence | Recorded observation that supports a verification result |
| DRY | Do Not Repeat Yourself (ARCH-014) |
| KISS | Keep It Simple, Stupid (ARCH-015) |

Names such as StateFlow, GlobalScope, GATT, MQTT, SDK and Gradle are technical terms. Keep the exact names when they identify a specific API or technology.

## Review text

1. Check each sentence for one action or one main subject.
2. Check sentence length and the position of conditions.
3. Check term consistency against the project glossary.
4. Compare the new text with the approved source.
5. Check that each rule keeps its ID, priority and technical meaning.
6. Record any unresolved difference. Ask the developer to approve changes to requirements.

Full conformance requires a review against all applicable ASD-STE100 writing rules and the official dictionary. Sentence length checks alone do not show conformance.

Reference: [ASD-STE100 official website](https://www.asd-ste100.org/).
