# Sylva

First published release of Sylva, an automatic plant-care product concept with future IoT development.

**Live site: https://samsonzh0ng.github.io/sylva/**

GitHub Pages deploys automatically from `main`. The workflow assembles `dist/`
and verifies every public file against `.release/verify.json` before publishing.

Some first-release files are stored in a split archive in `.release/`. The archive
contains only the remaining static website files and is unpacked during deployment.

For further updates, the complete website and its release manifest/archive
together. 
  - No current plan to host with http/s
  - Asset loading latency as the primary issue
  - Planning on replacing Pre-cyclys-rendered animation with WebGL & Three.js
  - Potential 3DGS with Mixed Reality features

Improvement to be implemented:
  - Dynamic Scroll Motion
  - Micro-interaction _e.g. Glassmorphism_ 
  - UI layering
  - Colour Palette 
  - UX

The working source remains in the local Sylva project; the initial full
source snapshot is retained locally on branch `release-v1-snapshot`.

