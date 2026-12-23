# SigmaOS-bugtracker

SigmaOS bugtracker component - SigmaOS bug tracking and issue management.

## Features

- Bug tracking with severity levels (critical, high, medium, low, trivial)
- Bug status tracking (open, confirmed, in-progress, resolved, closed)
- Package-based bug listing
- Severity-based bug listing
- JSON persistence at `$XDG_STATE_HOME/sigmaos/bugtracker.json`

## Build & Test

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

## CLI Usage

```sh
sigmaos-bugtracker add <id> <title> <package> <severity> [description]
sigmaos-bugtracker remove <id>
sigmaos-bugtracker list
sigmaos-bugtracker list-package <package>
sigmaos-bugtracker list-severity <severity>
sigmaos-bugtracker save
sigmaos-bugtracker load
```

## License

GPL-3.0-or-later

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
