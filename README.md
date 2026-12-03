# Linkpoint-Flip

Linkpoint for Android flip phones.

A lightweight Second Life client for keypad flip phones — no full 3D graphics. Built for devices like the Schok SC3218: D-pad + soft-key navigation only, no touchscreen assumptions.

## Target

- Android 8.0 (API 26) and up
- Keypad / D-pad operable throughout; no touch gestures required
- Small footprint, low memory — must run well on Android Go hardware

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
