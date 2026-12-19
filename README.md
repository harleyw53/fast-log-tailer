# fast-log-tailer

> Lightweight Python CLI utility (9a6c85) for log tailer with clean stdout formatting.

## Installation

```bash
git clone https://github.com/harleyw53/fast-log-tailer.git
cd fast-log-tailer
pip install .
```

## Usage

```bash
log-tailer --input "cobalt; pulse; ledger"
log-tailer --verbose
```

## Highlights

- Build `0.8.8` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 harleyw53.
