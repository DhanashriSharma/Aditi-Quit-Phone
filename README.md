# Quit Phone (working title)

A free, privacy-first minimalist launcher and app blocker for Android. It turns a smartphone into a calm, text-only "dumb phone" experience to cut screen time and build focus.

## Status

| Phase | State |
|---|---|
| Product R&D | Done, see [docs/RESEARCH.md](docs/RESEARCH.md) |
| Hands-on teardown and screen-by-screen spec | Done, see [docs/TEARDOWN.md](docs/TEARDOWN.md) |
| Android project scaffold | Pending |

## Principles

| Principle | Meaning |
|---|---|
| Free forever | No paywall, no trial, no ads, no account |
| Private by design | Works fully offline, collects no data, no third-party SDKs |
| Calm UI | Text-only, black (OLED) home screen, minimal stimulation |

## Planned stack

Kotlin, Jetpack Compose, Room, DataStore, Hilt, WorkManager. minSdk 26, targetSdk 36.

## Branching

`main` is always stable. All work happens on branches and is merged into `main` with `--no-ff`.

| Prefix | Use |
|---|---|
| `feature/<desc>` | New features |
| `bugfix/<desc>` | Bug fixes |
| `hotfix/<desc>` | Urgent production fixes |
| `release/<desc>` | Release preparation |

Commit messages use `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `test:`.
