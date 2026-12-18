# EGGBOUND

EGGBOUND is a standalone fantasy partner-raising and 3D exploration game.

## Separate project
This repository is independent from \`hwangjiun10/science-arena\`. It has its own root \`index.html\`, PWA assets, backup history, and GitHub Pages workflow.

## Current build
- Original egg choice, egg-stage missions, hatching, partner stages, and lobby kept from the existing EGGBOUND build.
- Full 3D world atlas with the three kingdoms: Ignis, Aquaris, and Verdia.
- Volcanic ridges, coral sea, ancient forest, Everroot tree, connecting route, and 9 3D checkpoint beacons.
- Drag to orbit, wheel/pinch-style trackpad zoom, tap beacons or use the checkpoint list.
- Existing 3D field exploration, wild monsters, CPU trainers, combat rewards, and evolution gauge retained.
- Landscape-first layout and installable PWA.

## Run
Open the GitHub Pages URL after enabling Pages with **Settings → Pages → Build and deployment → Source → GitHub Actions**. The 3D scene loads Three.js from jsDelivr, so the first world-map load requires an internet connection.

## Backups
The initial migrated EGGBOUND source is in \`backups/EGGBOUND-before-full-3D-world-map-2026-12-18.html\`. Keep a dated backup before major gameplay changes.

## Important
This is a client-side static build. Progress is stored in this browser's local storage under the standalone key `eggbound_standalone_v4`. On first launch only, the app imports an existing `eggbound_free_v3` save if present, then writes future changes only to its own key; the original save is left intact. Online accounts, cross-device saves, and server-verified multiplayer require a backend and are not part of this static Pages build.


## Build verification
The workflow checks the inline game JavaScript with `node --check` before publishing the repository root to GitHub Pages.


## Deployment
GitHub Pages deployment is configured through the repository's GitHub Actions workflow.
