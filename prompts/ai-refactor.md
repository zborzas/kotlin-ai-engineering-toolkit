# WF-REFACTOR — Refactoring

Mode: PLAN until approval. Use IMPLEMENT after approval.

1. Identify the maintenance problem and affected behavior.
2. Apply ARCH-014 through ARCH-016. Check architecture, consumers, platform boundaries and public contracts.
3. Propose the smallest improvement. Record intentional duplication for independent behavior.
4. Obtain approval. Follow the documentation preparation step in ai-implement.md. Define and run tests before edits. Preserve behavior and compatibility. Rerun tests.
5. Obtain approval for scope expansion. Use TEST-014 for new behavior.
6. Complete the documentation and reporting steps in ai-implement.md. Record evidence, design impact and remaining risks.

Do not add unrelated layers or dependencies.
