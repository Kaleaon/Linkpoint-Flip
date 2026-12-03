# Linkpoint-Flip — design scope

Scope doc for the lightweight Second Life client for Android flip phones.
Commissioned by Joe, Dec 3, 2026 (voice note): a separate repo for Linkpoint
on flip phones — Android 8 and up, minimum of chat, groups, voice, and
looking for nearby items to sit on. No full graphics.

## Target

- **Minimum SDK: API 26 (Android 8.0).** Must run on Android Go hardware.
  Reference device: Schok SC3218 — Android 8.1 Go, 480×800, D-pad +
  soft-keys, no touchscreen, no long-press, no Google Play Store (APKs
  delivered as direct files).
- **Small footprint, low memory.** The phone is the constraint; every
  feature is weighed against what the hardware can carry.

## Keypad-first UX rules

- **D-pad keys and the Back key are the whole interface.** Every action
  reachable by D-pad focus movement + soft-key + Back. No mouse, no
  scrolling — nothing may depend on a pointer, a scroll wheel, swipe, or
  any touch gesture. No long-press, no pinch. Long lists page or step by
  key focus, never by scroll.
- Lists are the primary UI shape: one column, one highlighted row, left /
  right moves between views, centre key confirms, Back returns.
- Text entry through the keypad (T9 / multi-tap); never assume a
  software keyboard with autocorrect.
- Nothing on screen may require reading fine print at a glance — large
  type, high contrast, one task per screen.
- **Theming stays in.** The Linkpoint themes (Palette, light/dark, the
  design packs) apply here too, adapted to keypad navigation — small
  scope does not mean unthemed.

## Minimum feature set — what "minimum" means

### 1. Chat

Local chat and instant messages, send and receive, with a readable
history per conversation. Minimum means: text in, text out, names and
timestamps, unread markers. No rich formatting, no embedded media
rendering, no chat tabs beyond a simple list of conversations.

### 2. Groups

Group chat works like IM with a group behind it — send, receive, see who
is in the group. Minimum means: list your groups, open a group chat,
read and post. Group management basics (notices, member list) come after
chat works; invites and roles are not v1.

### 3. Voice

In-world voice: join the voice channel for the parcel / group you are in,
talk and hear others. Minimum means: push-to-talk on a key, a clear
on-air indicator, and a mute. The voice path reuses the linkpoint-base
voice signaling seam — no Vivox, no separate voice stack. Voice quality
and echo handling are v1 concerns; spatial audio is not.

### 4. Nearby sit lookup

Find nearby objects you can sit on, and sit. Minimum means: a scan of
objects in range, presented as a list with name and distance, sit as a
single key press on the chosen row. There is no rendered scene — the list
*is* the view of the world for this feature.

## Nearby-objects interaction model

- The client asks the simulator for objects in range and keeps a live
  list: object name, distance, and whether it offers a sit target.
- Rows sort nearest-first. Selecting a row shows its sit targets (if it
  has more than one) or sits immediately.
- Sitting sends the standard sit request for that object's UUID — the same
  protocol the full viewer uses, only the presentation differs.
- Teleport-to-object is a later convenience, not v1: v1 sits on what is
  already in range.
- Nothing here renders a scene, a map, or a 3D preview. If a visual ever
  appears, it is a still or a diagram, never a live render.

## Architecture

- Shared protocol and session logic come from linkpoint-base
  (Kotlin Multiplatform) where it fits, over its C ABI — the flip client
  does not re-implement the wire protocol.
- The shell is a lightweight native Android app: no Filament, no 3D
  renderer, no WebView world view.
- This repo is its own client, per the family rule that each model gets
  its own repo. It does not merge into Linkpoint-Android and does not
  borrow that repo's Compose UI.

## Out of scope for v1

- Rendered 3D scene, avatar rendering, EEP / windlight, mesh, sculpted
  prims, flexi prims.
- Parcel media / MOAP, streaming audio/video in-world.
- Full inventory UI (a minimal fetch-and-wear path may come later; the
  inventory browser is not v1).
- Money / payments UI, directory search, profiles and picks.
- Push notifications / microG (same standing halt as the rest of the
  programme — do not build it here).

## Open questions for Joe

- Should the first build also carry a bare login screen against the local
  OpenSim test grid, or go straight to the live grid?
- Voice: push-to-talk on which key — centre key, or a dedicated soft-key?
- Nearby scan radius default — parcel-wide, or a fixed short range
  (e.g. 20 m)?
- Delivery: same bypass rule as TeleFlip (direct link / bridge push, never
  the app's own downloader) until a self-update path is proven?
