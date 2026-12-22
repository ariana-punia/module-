# Velvet Eclipse — Complete Grimoire Edition

A desktop-first React + TypeScript gothic-celestial productivity journal and monthly mystery game.

## Included
- Velvet entrance, parchment welcome scroll, personal name entry and grimoire cover
- Open-book interface with animated page turns
- Daily intentions and habit ledger
- Field Notes with structured note formatting and a mind-map builder
- Local demonstration Vault (not secure credential storage)
- Lunar weekly timetable
- Focus timer and optional locally generated ambient rain audio (no voice or speech)
- Five-consecutive-perfect-day golden-key milestone
- Case File locked until the five-day milestone; earned clues arrive in individual wax-sealed envelopes
- Five clue milestones per monthly case, four suspects and final accusation
- Twelve prewritten monthly mysteries, automatically rotated by calendar month
- Celestial Archive for previous monthly cases

## Run locally
Install Node.js 20 or later, then in this folder run:

```bash
npm install
npm run dev
```

## Deploy with GitHub Pages
The existing GitHub Actions workflow builds and deploys on pushes to `main`. The Vite base path is set to `/velvet-eclipse/`; if the repository name changes, update `base` in `vite.config.ts`.

To update an existing repository, replace the matching project files while keeping their folder paths, then commit the changes to `main`. The existing Pages URL should remain the same.

## Important notes
- No voice narration or speech synthesis is included.
- The Vault is a local demo only. Its PIN is not secure authentication and its stored values are not encrypted. Do not store real passwords or sensitive credentials.
- App data is stored in the browser's localStorage.
- The project source was syntax-transpiled for TSX validation. A full Vite production build and browser interaction test could not be completed in this environment because npm dependencies could not be installed. The GitHub Actions build should be checked after committing, before treating the deployment as verified.
