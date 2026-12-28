# Contributing

Thank you for contributing to `h4-labs` projects.

## Reporting Bugs

- For non-security bugs, open an issue with the repository version/commit SHA, OS/architecture, minimal reproduction steps, and observed vs. expected output.
- For security vulnerabilities, **do not** open a public issue. Follow `SECURITY.md` and use GitHub Private Vulnerability Reporting.

## Pull Requests

- Keep changes minimal, focused on a single issue, and consistent with the repository's existing style.
- Include a regression test that fails before the fix and passes after.
- Run the repository's local checks before submitting:
  - **Go:** `go vet ./...` and `go test -race ./...`
  - **Rust:** `cargo fmt --check`, `cargo clippy --all-targets`, and `cargo test`
  - **TypeScript/Node:** `npm test` (and build/typecheck scripts where present)
- Avoid bundling unrelated refactors, formatting churn, or unverified claims.
- Do not commit secrets, credentials, or private capture files.

## Licensing

By contributing, you agree that your contributions will be licensed under the target repository's open-source license (`MIT` or `Apache-2.0`).
