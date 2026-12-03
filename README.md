# Linkpoint-Flip

Linkpoint for Android flip phones.

A lightweight Second Life client for keypad flip phones — no full 3D graphics. Built for devices like the Schok SC3218: D-pad + soft-key navigation only, no touchscreen assumptions.

## Target

- Android 8.0 (API 26) and up
- Small footprint, low memory — must run well on Android Go hardware

## Input model (Joe, Dec 3, 2026)

Designed for flip phones, full stop:

- **D-pad keys and the Back key are the whole interface** — every screen, menu, and list is reachable and operable by D-pad focus movement and Back.
- **No mouse. No scrolling.** Nothing may depend on a pointer, a scroll wheel, swipe, or any touch gesture. Long lists page or step by key focus, never by scroll.
- **Theming stays in.** The Linkpoint themes (Palette, light/dark, the design packs) apply here too, adapted to keypad navigation — small scope does not mean unthemed.

## Minimum feature set (Joe's spec, Dec 3, 2026)

1. **Chat** — local chat and IM
2. **Groups** — group chat and group management basics
3. **Voice** — in-world voice
4. **Nearby sit lookup** — find nearby objects you can sit on, and sit

Explicitly out of scope: full 3D world rendering. If a view of the world is ever added, it stays minimal — the four features above are the product.

## Relationship to the Linkpoint family

- Shares the Linkpoint protocol heritage (linkpoint-base) where it fits; this repo is its own client, per the family rule that each model gets its own repo.
- Open source, consistent with the Second Life viewer policy.

## Status

Repo created Dec 3, 2026 at Joe's direction. Scoping and scaffold come next; no code yet.
