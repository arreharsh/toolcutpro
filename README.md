# ToolCutPro

Open-source tool engines that power [ToolCutPro](https://github.com/arreharsh/toolcutpro) — small jobs, done in seconds.

This repository contains the core logic behind hundreds of everyday tools: PDF handling, image and media processing, data and spreadsheet utilities, developer helpers, calculators, and more. Everything runs locally in the browser — no uploads, no accounts, no tracking.

The website and its design live in a separate private repository. This repo is the engine: pure, framework-free TypeScript you can read, reuse, test, and improve.

## Structure

```
src/
  engines/   # One folder per engine — the actual tool logic
  lib/       # Shared helpers used across engines (files, errors, formatting, …)
```

- **`src/engines/`** — 100+ self-contained engines (for example `base64`, `csv`, `color-quantize`, `audio-effects`). Each engine is plain TypeScript with no UI code, so it can be used from any app.
- **`src/lib/`** — shared utilities the engines depend on, such as file detection, error handling, and download helpers.

## Contributing

Contributions are welcome — bug fixes, new engines, better tests, and documentation all help.

1. Fork this repository.
2. Create a branch for your change.
3. Make your change, keeping engines free of UI/framework code.
4. Open a pull request describing what you changed and why.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide, and please follow our [Code of Conduct](CODE_OF_CONDUCT.md).

Found a bug or have an idea? Open an issue — templates are provided for bug reports and feature requests.

## License

MIT — see [LICENSE](LICENSE). Free to use, modify, and distribute, including commercially.
