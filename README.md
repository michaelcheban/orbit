# Orbit

**Your games. Your library. Your way.**

Orbit is an open source, local-first game library concept by Datorg Studios. It is designed to organize games installed through existing launchers and run user-configured launch commands. Orbit does not distribute games or replace their storefronts.

> Current status: early frontend preview (0.1.0). The current build runs in a browser and stores its library in browser local storage. It is not yet the production Tauri desktop launcher described in the project plan. In particular, launching commands and scanning installed games require the not-yet-implemented Rust desktop backend.

## Current preview features

- Empty first-run library with add and discover entry points
- Add and edit game names, launch command text, platform, and status
- Grid, list, and banner library layouts; search, status filter, and sorting
- Favorites, duplicate and remove actions
- JSON library export and import with basic shape validation
- Light and dark grayscale themes, responsive layout, local Space Grotesk font
- Browser-local persistence; no account, telemetry, or network service

## Run the preview

Requires Node.js 22 or later and npm.

```sh
npm install
npm run dev
```

Create a static production build with:

```sh
npm run build
npm run preview
```

## Roadmap and limitations

The planned desktop release uses Tauri 2, React, TypeScript, Rust, and SQLite on Linux. The desktop shell, Rust command runner, database and migrations, process/session tracking, discovery providers, artwork management, backups, update service, and DEB/AppImage packaging are not implemented in this preview. No launch command is executed by this browser build. Imported commands are plain text and are never run automatically.

The preview is not currently suitable for managing a large or irreplaceable game library: browser storage can be cleared by the user or browser, and imports do not yet merge or reject duplicates. Export a JSON copy before clearing browser data.

## Contributing

Issues and contributions are welcome once the project repository is available. Please keep changes focused, document platform-specific behavior, and do not add game files, credentials, or private artwork to the repository.

## License

MIT. See [LICENSE](LICENSE).
