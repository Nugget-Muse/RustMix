# AGENTS.md — RustMix

Rules for AI agents (and humans) working on RustMix. Read this file,
`README.md`, and `CONTRIBUTING.md` before making changes.

## Project

- RustMix is a lightweight, native Windows audio mixer written in Rust.
  It routes every app to its own channel — Game, Chat, Media, Mic and
  Aux — with per-channel volume, EQ, presets and ChatMix, without
  the bloat.
- Keep it lightweight and native. Prefer fixing root causes over
  workarounds, and keep changes small, focused, and verifiable.
- Be honest about scope and limitations in issues, PRs, and release
  notes. Never claim a fix or feature works without evidence (tests,
  a running build, or a clear manual verification note).

## Tech stack: WinUI 3, pure Rust

- The packaged WinUI 3 frontend is `apps/rustmix-winui`, written in
  **pure Rust** using `windows-reactor` (not a direct `windows` crate
  dependency). No C#, no XAML app layer, no Electron, no web UI.
  The workspace also contains the legacy `egui`/`eframe` frontend at
  `apps/rustmix`; direct `windows` crate bindings live in low-level
  crates such as `crates/rustmix-audio`.
- Do not introduce another UI framework or a non-Rust application
  layer without explicit approval from Nynele.
- Audio code must respect the existing WASAPI/virtual-bridge
  architecture; do not bypass device exclusions or routing rules.

## Public identity

- Publicly, the maintainer is **Nynele** and the assistant account is
  **Nugget** (`Nugget-Muse`).
- **Never** use the maintainer's full/personal name in any public
  issue, PR, commit, comment, release note, or account profile.
  Only Nynele/Nugget.

## Issue tracking: Linear + GitHub, linked

- Every piece of work is tracked in **both Linear and GitHub**,
  and the two issues are **linked to each other** (cross-reference
  the Linear issue and the GitHub issue in both places).
- Keep both sides in sync: when one changes, update the other.
- Every issue must have:
  - **Labels** (type/area, e.g. bug, enhancement, ui, audio, docs),
  - a **status** (e.g. triage, in progress, in review, done),
  - an **estimate** (size/effort) before work starts.
- PRs reference their linked GitHub issue (and Linear issue where
  applicable) and follow the PR template: summary, linked issue,
  scope & honest limitations, and the checklist.

## Branch workflow

- Flow: feature/fix branches → `development` → `beta` → `main`.
  PRs target `development` unless explicitly told otherwise.
- **`main` is stable: nothing goes to `main` without Nynele's
  explicit OK.** No direct commits, merges, or promotions to `main`
  on an agent's own initiative.
- CodeRabbit auto-reviews PRs targeting `development`/`beta`
  (see `.coderabbit.yaml`); address or explicitly answer its
  findings before merge.

## Development mode

- When running the app in development mode for testing or review,
  **leave the app open** when you finish, so Nynele can inspect
  the result. Do not close/kill the dev app unless asked.
- Because `apps/rustmix-winui` enforces a single-instance guard
  (see `apps/rustmix-winui/src/main.rs`) that signals the existing
  process and exits the new one, ask for permission before
  closing/restarting an existing instance to test a later build
  (do not restart without permission), then leave the new instance
  open for inspection.
- Before opening a PR, run the relevant checks and report results
  honestly (e.g. `cargo fmt`, `cargo clippy`, `cargo test`), or
  state clearly why a check is N/A.

## EQ and UI design

- The EQ (equalizer) UI must follow the app's existing design
  language: native WinUI 3 / Fluent look, consistent spacing,
  typography, accent color, and control styling with the rest of
  RustMix. No one-off visual styles.
- UI changes need screenshots in the PR.
- Keep interactions smooth and native-feeling (e.g. the sliding
  hover pill in dropdowns); avoid jank, layout shifts, and
  non-standard controls.

## License

- RustMix is licensed under the **PolyForm Noncommercial License
  1.0.0** (see `LICENSE`).
- Respect the license in all contributions and documentation:
  noncommercial use only, keep license notices intact, and do not
  relicense or add code whose license is incompatible. Third-party
  components are listed in `THIRD_PARTY_NOTICES.md`.
