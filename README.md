# EGGBOUND

EGGBOUND is a standalone fantasy partner-raising and 3D exploration game.

## Separate project
This repository is independent from `hwangjiun10/science-arena`. It has its own root `index.html`, PWA assets, backup history, and GitHub Pages workflow.

## Current gameplay build
- Original egg choice, egg-stage missions, hatching, partner stages, and lobby are retained.
- The lobby and 3D exploration field now use the same personality- and growth-stage-specific partner geometry.
- The world atlas contains three kingdoms — Ignis, Aquaris, and Verdia — with 12 checkpoints, a connected route, volcanic areas, coral/underwater structures, ancient forest landmarks, and the Everroot sanctuary.
- Each field has six differently shaped wild-monster variants, CPU trainers at major checkpoints, ruins, bridges, crystal clusters, and element-specific landmarks.
- Drag the field to orbit the camera; movement is relative to the camera direction. The dash toggle increases speed but drains hunger and thirst faster.
- Food and clean-water pickups are placed throughout each field. Gather them and use the supplies buttons to care for the partner. At zero needs, the partner becomes exhausted and can only move slowly until cared for.
- Combat shows overhead HP bars, red damage flashes, attack/counter lunges, and greyed knockdown states.
- Evolution uses a dedicated light-and-shell-fragment sequence before the new growth stage appears.
- Bonding and playing together share a daily limit of three actions.
- Landscape-first layout and installable PWA.

## Run
Open the GitHub Pages URL after enabling Pages with **Settings → Pages → Build and deployment → Source → GitHub Actions**. The 3D scene loads Three.js from jsDelivr, so the first world-map load requires an internet connection.

## Backups
- Original migrated source: `backups/EGGBOUND-before-full-3D-world-map-2026-12-18.html`
- Before the survival/combat overhaul: `backups/EGGBOUND-before-survival-combat-overhaul-2026-12-19.html`

Keep a dated backup before major gameplay changes.

## Important
This is a client-side static build. Progress is stored in this browser's local storage under the standalone key `eggbound_standalone_v4`. On first launch only, the app imports an existing `eggbound_free_v3` save if present, then writes future changes only to its own key; the original save is left intact. Online accounts, cross-device saves, and server-verified multiplayer require a backend and are not part of this static Pages build.

## Build verification
The workflow checks the inline game JavaScript with `node --check` before publishing the repository root to GitHub Pages. This confirms syntax, not visual browser behavior.

## Deployment
GitHub Pages deployment is configured through the repository's GitHub Actions workflow.
