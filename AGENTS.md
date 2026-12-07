# Repository instructions

- Read [SPEC.md](SPEC.md) and [SECURITY.md](SECURITY.md) before changing behavior. Update the spec first when requirements change and check the implementation against its acceptance criteria.
- Preserve the single-file, offline entry point. Keep runtime code dependency-free and avoid external requests and browser storage.
- Use Web Crypto for all password generation. Preserve unbiased character sampling and the match between valid outputs and the entropy estimate.
- Keep secrets out of logs, tests, screenshots, issue reports, and commits. Use dummy data when documenting or reproducing behavior.
- Keep controls accessible with native HTML, visible focus, and text status. Verify the app directly from disk after changes.
