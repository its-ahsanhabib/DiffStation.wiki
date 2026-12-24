# Building from source

DiffStation is built with Electron, React and TypeScript. Git runs through [dugite](https://github.com/desktop/dugite), which brings its own Git build.

## Requirements

- **Node.js 22** or later
- Git, to work on the repository (the app itself doesn't need it)

## Run it

```bash
git clone https://github.com/its-ahsanhabib/DiffStation.git
cd DiffStation
npm install        # also downloads Electron and dugite's Git; the terminal's
                   # native module comes ready-built (no compiler needed)
npm run dev        # the app with hot reload
npm run web        # the same UI in a browser at http://localhost:5199
npm run typecheck
npm run build
```

## Build an installer

Build each platform on that platform, because dugite downloads the Git build for the system it's installed on:

```bash
npm run dist:win     # on Windows → dist/*.exe (installer + portable)
npm run dist:linux   # on Linux   → dist/*.AppImage
npm run dist:mac     # on a Mac   → dist/*.dmg and *.zip for that Mac's CPU
```

GitHub sign-in needs an OAuth App client ID at build time. See [docs/GITHUB_OAUTH.md](https://github.com/its-ahsanhabib/DiffStation/blob/main/docs/GITHUB_OAUTH.md). Without one, the app works but says that GitHub sign-in isn't set up in this build.

## Where things are

| Folder | What |
|---|---|
| `src/shared/api.ts` | The typed contract between the UI and the main process |
| `src/main/` | Electron main process: Git (`git/`), hosts (`hosting/`, `github/`), KiCad, EasyEDA and Altium drawing, the terminal |
| `src/preload/` | Exposes the API to the UI (context isolation and sandbox) |
| `src/renderer/` | The React UI |
| `src/web/server.ts` | The browser preview: the same main-process code behind a local server |

## Security model

- The UI is sandboxed (context isolation, sandbox, no Node). It can only call the methods in `src/shared/api.ts`.
- The UI refers to repositories by id, and the main process acts only on repositories the user added.
- Git runs with `GIT_TERMINAL_PROMPT=0` and `GIT_LITERAL_PATHSPECS=1`. Paths go to Git on stdin, never as options.

## Contributing

Issues and pull requests are welcome.

- Open an issue before starting a large feature, so we can agree on the approach.
- Run `npm run typecheck` and `npm run build` before sending a pull request.
- DiffStation's code and look are its own. Don't copy code, icons, images or text from other Git clients unless their license allows it, and say where anything borrowed comes from.

DiffStation is licensed under the [GNU GPL, version 3 or later](https://github.com/its-ahsanhabib/DiffStation/blob/main/LICENSE).
