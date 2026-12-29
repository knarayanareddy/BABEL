# BABEL

**System design document for an always-on, local-first desktop translation layer.**

> **Status: design only.** This repository contains one specification document
> and no implementation code yet. Everything below describes the intended
> system in [`babeldesigndoc.md`](babeldesigndoc.md), not working software.

## What BABEL is meant to do

BABEL reads visible text from any desktop application, translates it with local
neural machine translation models, and draws translated text in-place through a
transparent overlay. It is OS-level (not a browser extension), local-first (no
cloud translation), and requires no per-app setup.

Planned priority platforms: Windows 10/11 (MVP), macOS 12+, then Linux/X11.
Wayland is listed as future work. Source language detection uses fastText
`lid.176`; translation uses NLLB-200 or OPUS-MT.

## Planned architecture

- **Rust daemon:** screen reader, text-run registry, change detector, overlay
  renderer, and IPC between components.
- **Accessibility backends:** Windows UIA, macOS AX, Linux AT-SPI, with OCR
  (Tesseract) as a fallback when accessibility trees are unavailable.
- **Python translation pipeline:** language detection, cache lookup, adaptive
  batching, and local NMT inference via CTranslate2.
- **Settings UI:** Tauri/WebView configuration app and per-app profiles.

Full component diagrams, data models, IPC/event contracts, platform notes,
performance budgets, test plans, build phases, dependency list, and the
`babel.toml` reference are in [`babeldesigndoc.md`](babeldesigndoc.md)
(2,838 lines, 26 sections).

## How to use this repository

1. Read Sections 1–3 of the design document for the vision, architecture, and
   planned repository layout.
2. Use Sections 4–16 as the module/interface reference while building each
   component.
3. Follow Section 20 for the test strategy and Section 21 for the phase plan.
4. Use Section 23 as the starting point for the default `babel.toml` config.

## Security and privacy requirements (from the design)

- No network calls in normal operation; model downloads happen only on explicit
  user action over HTTPS, with SHA-256 checksum verification.
- No telemetry by default; optional telemetry must never include text content.
- No text logging to disk by default; debug logs must not contain translated
  text.
- IPC is local-only (Unix sockets/Named Pipes) with owner-only permissions.
- Disk cache is opt-in and restricted to the user home with `0600` permissions.
- Request the minimum OS permissions: macOS Accessibility only (Screen
  Recording only when OCR is enabled); respect UAC/SIP-protected dialogs.
- Keep any future API keys, model tokens, or signing keys in environment
  variables or user-only config files, never in the repository.

## Next steps

- Start Phase 0 from Section 21: Cargo workspace crates, shared IPC/config
  crates, Python package skeleton, and cross-platform CI.
- Build and test the translation core (Phase 1) before overlay work.
- Implement one platform backend end-to-end (Windows first) before extending to
  macOS/Linux.
