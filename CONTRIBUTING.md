# Contributing to ToolCutPro

Thanks for your interest in contributing! This repository holds the open-source tool engines behind ToolCutPro. Bug fixes, new engines, tests, and docs improvements are all welcome.

## Getting started

1. **Fork** this repository on GitHub.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/toolcutpro.git
   cd toolcutpro
   ```
3. **Create a branch** with a clear, professional name:
   ```bash
   git checkout -b fix/csv-parser-quotes
   ```
4. Make your change, then commit with a clear message:
   ```bash
   git commit -m "fix(csv): handle quoted commas in headers"
   ```
5. **Push** your branch and open a **pull request** against `main`. Fill in the PR template so reviewers can understand the change quickly.

## Project structure

- `src/engines/` — one folder per engine. Engines are pure TypeScript logic: no UI, no framework code, no DOM rendering.
- `src/lib/` — shared helpers used by multiple engines.

## Code style

- TypeScript, strict types where practical. Avoid `any` unless there is no reasonable alternative.
- Keep code in small, focused modules — one responsibility per file.
- Engines must stay UI-free so they can run anywhere (browser, Node, workers).
- No personal data, API keys, or secrets in code. Configuration belongs in environment variables.
- Match the style of the surrounding code: naming, formatting, and comment density.
- Add or update tests (`*.test.ts` next to the code) when you change engine behaviour.

## Pull requests

- Keep PRs focused: one fix or one feature per PR.
- Explain **what** changed and **why** in the PR description.
- Make sure existing tests still pass.
- Be ready to discuss feedback — small iterations are normal.

## Issues

- Use the bug report template for bugs, with steps to reproduce.
- Use the feature request template for new engines or improvements.
- Search existing issues first to avoid duplicates.

## Code of conduct

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md). Be kind, be constructive.
