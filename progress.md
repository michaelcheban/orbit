# Orbit progress

Current state: 0.1.0 browser frontend preview. This is not a Tauri desktop build.

## Done

- Created React + TypeScript + Vite project and local grayscale Orbit interface.
- Added local library CRUD, search, status filtering/sorting, favorites, duplicate/remove, three layouts, light/dark controls, JSON import/export.
- Added documentation, MIT license, issue-independent contribution/security notes, and frontend CI workflow.
- Confirmed `npm run build` succeeds before docs were added; rerun after final changes.

## Blockers / next work

- No Rust toolchain or existing Orbit repository was present in the workspace.
- `https://github.com/michaelcheban/orbit` returned GitHub "Repository not found" to anonymous `git ls-remote`; publication cannot proceed without an accessible repository and authorization.
- Implement Tauri 2 shell, Rust/SQLite backend, discovery, safe launch engine, process tracking, artwork, settings persistence, backups, diagnostics, and tests.
- Verify Ubuntu app behavior and produce DEB/AppImage only after native implementation.

Do not call this production-ready or publish a v1.0.0 release until the above blockers are resolved and release criteria pass.
