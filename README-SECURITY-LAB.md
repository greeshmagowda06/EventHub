# EventHub — AFTER FIXING

See the package-level `START-HERE.md` for setup and Phases 1–7 instructions.

This folder is a standalone copy of the MERN EventHub project. Install dependencies in `backend` and `frontend` using `npm install`. Create `backend/.env` locally from `.env.example`.

For the TruffleHog filesystem scan, use `--exclude-paths reports/trufflehog/exclude-paths.txt` to skip dependency fixtures in `node_modules`; `.env` files remain in scope.

**Safety:** local training use only; dummy data only. No real secrets are included.
