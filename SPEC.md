# Gameslop — Specification

**Version:** 1.0.0
**Date:** 2026-12-06
**Status:** Active. Implementation: two single-file browser games (Sleigher,
Void Runner) plus the arcade portal, built with the kids using AI harnesses.
This file is the specification required by the lab4t governance standard
(lab4t-web `SPEC.md` §7.2, GOV-1) — the repo had none before 2026-12-06.

**Spec format:** lab4t SPEC standard v1 — RFC 2119/8174 levels, stable
area-prefixed IDs, EARS-style testability.

---

## 1. Vision & scope

Games built with AI — often with the kids, usually with an AI harness doing
the heavy lifting. No installs, no accounts, no frills: click a game and it
runs. Everything is one HTML file. The arcade portal (lab4t-web
`/gameslop/`) is the public face: real game art, per-game landing pages, and
the game itself embedded.

**Non-goals:** accounts/leaderboards/persistence beyond local best scores,
build toolchains, multi-file bundles, monetization.

## 2. Game requirements

| ID | Level | Requirement |
|---|---|---|
| GS-1 | MUST | Each game is a single HTML file: inline CSS/JS, no external assets, no network calls, runs from `file://` or any static host. |
| GS-2 | MUST | Sleigher — Reign in Snow: fly the sleigh, time the gift release (SPACE/tap), drop gifts down chimneys (drop-in-the-cone scoring: delivered +5%, missed −8%, never delivered −4%), dodge air and ground traffic; levels escalate from backyard cones to head-on jumbo jets; a tutorial level (Training School) teaches before the real run; halve-speed throttle (◀/A, 1.5 s). |
| GS-3 | MUST | Void Runner — outrun the collapse: physics side-scroller; survive 45 s from a chasing collapse; →/D throttle, ←/A brake/reverse, ←→ in-air rotate, R restart, P pause, M mute; the world behind the runner ceases to exist. |
| GS-4 | MUST | Mobile playability: touch controls, fullscreen support, and home-screen/app-library instructions; controls visible under coarse-pointer; canvas self-heals on rotation. |
| GS-5 | SHOULD | Per-game identity: each game keeps its own accent palette derived from its own CSS (Sleigher gold #ffd23d, Void Runner violet #7b5cff) rather than being forced into one lab palette. |

## 3. Arcade portal requirements

| ID | Level | Requirement |
|---|---|---|
| GS-6 | MUST | The portal is an arcade, not a text blob: hero with wordmark + dual CTAs, stats strip (games / files / installs / accounts), per-game cards with REAL captured art (title-screen or gameplay, vision-verified), feature lists, play CTAs, and a how-it-works strip. |
| GS-7 | MUST | Each game has a landing page that embeds the actual game (iframe) with real controls/mechanics described from source — never invented. |
| GS-8 | MUST | Pages share the lab4t design system (see lab4t-web SPEC GOV-4) with back-links to the lab4t root and the source repository (GOV-7). |

## 4. Hard constraints (fleet-level)

| ID | Level | Requirement |
|---|---|---|
| GC-1 | MUST | Build from source; nothing to install to PLAY (the games are the source), and the repo is the distribution (GOV-8, KC-2 equivalent). The product page states the repo link and that games run by opening the file. |
| GC-2 | MUST | No secrets, no tracking, no third-party scripts in any game or portal page. |

## 5. Milestones

| M | Scope | Exit criteria |
|---|---|---|
| G1 | Playable games ship (Sleigher, Void Runner) | Both playable from a single file — **DONE 2026-11-28** |
| G2 | Playability wave (mobile controls, fullscreen, home-screen, tutorial, wanted-Santa, traffic) | Mobile-verified — **DONE 2026-11-28..29** |
| G3 | Arcade portal (hub + landing pages + real art) | lab4t-web `/gameslop/` live — **DONE 2026-12-06** |
| G4 | Governance conformance (this SPEC, releases page, repo link) | Standard adopted — **DONE 2026-12-06** |

## 6. Decision log

1. **Single-file games (standing):** everything in one HTML file — no builds,
   no dependencies, playable forever from any static host or the filesystem.
2. **Real captured art on the portal (2026-12-06):** menus were text-only, so
   gameplay screenshots were captured (START clicked, 4 s in) and vision-
   verified; cards use `object-fit: contain` over themed radial backdrops so
   art never crops.
3. **Per-game accents (2026-12-06):** each game keeps the palette from its own
   CSS variables rather than being forced into the lab palette — the games
   stay recognizable inside the shared design system.