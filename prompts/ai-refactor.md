# WF-REFACTOR — Refactoring

Mode: PLAN until approval. Use IMPLEMENT after approval.

1. Identify the maintenance problem and affected behavior.
2. Apply ARCH-014 through ARCH-016. Check architecture, consumers, platform boundaries and public contracts.
3. Propose the smallest improvement. Record intentional duplication for independent behavior.
4. Define tests. Run them before edits. Preserve behavior and compatibility. Run tests again.
5. Obtain approval for scope expansion. Use TEST-014 for new behavior.
6. Report evidence and remaining risks.

Do not add unrelated layers or dependencies.
