---
name: green-launcher
description: Build a double-clickable green-emoji macOS launcher .app for any local dev project. Use when the user says "🟢 launcher for <project>", "make a launcher", "double-click starter", "quick starter button", or invokes `/green-launcher`. macOS only — uses AppleScript + Terminal + sips/iconutil. The .app starts the dev server (pnpm/yarn/npm) and lets the dev server (typically Vite) open the browser.
allowed-tools: Bash, Read, Write, Edit, Glob
---

# green-launcher

Build a macOS `.app` (green-emoji icon) that, when double-clicked, opens Terminal, starts the project's dev server, and brings up the browser. One file in the project root, zero runtime dependencies beyond what AppleScript and macOS already ship.

## When to fire

- "🟢 launcher for <project>"
- "make a launcher for X"
- "give me a double-click starter / quick starter button"
- "make a green emoji launcher"
- `/green-launcher`

## When NOT to fire

- The project has no dev server (static file, library, CLI).
- Non-macOS target. AppleScript is macOS-only.
- A launcher `.app` already exists in the project root — confirm before overwriting.

## Steps

1. **Pick the project path.** Use the user's stated path, else the current working directory. Confirm `package.json` exists there.

2. **Pick the launcher name.** Default = `Start <basename>.app` where `<basename>` is the project folder name. Use the user's override if supplied.

3. **Detect the package manager** from the lockfile:
   - `pnpm-lock.yaml` → pnpm
   - `yarn.lock` → yarn
   - `package-lock.json` → npm
   - none → default pnpm

4. **Read `scripts.dev` from `package.json`** to confirm a dev script exists. If absent, ask the user which command to run.

5. **Detect auto-open behavior.** Check `vite.config.ts` / `vite.config.js` / `vite.config.mjs` for `server.open: true`. If yes, the dev server opens the browser itself and the launcher should only start the server. If no, the launcher does its own `(sleep 4 && open 'http://localhost:<port>') &` before the dev command.

6. **Detect the port.** Read `server.port` from `vite.config.*`. Default 5173. Note the assumption in the report.

7. **Write the AppleScript** from `templates/start.applescript.tmpl`. Substitute:
   - `{{PROJECT_PATH}}` — absolute path
   - `{{INSTALL_CMD}}` — `pnpm install` / `yarn install` / `npm install`
   - `{{LAUNCH_LINE}}` — see below

   `LAUNCH_LINE` shape:
   - **Vite auto-opens (`server.open: true`):**
     `pnpm dev --port 5173` (or yarn/npm equivalent)
   - **Manual open:**
     `(sleep 4 && open 'http://localhost:5173') & pnpm dev --port 5173`

8. **Compile the `.app`:**
   ```
   osacompile -o "<project>/Start <name>.app" /tmp/start.applescript
   ```

9. **Build the green-emoji icon.** From `templates/green-emoji.svg`:
   ```bash
   mkdir -p /tmp/green.iconset
   for sz in 16 32 64 128 256 512 1024; do
     sips -s format png -z $sz $sz <skill>/templates/green-emoji.svg \
       --out /tmp/green.iconset/icon_${sz}x${sz}.png
   done
   for sz in 16 32 128 256 512; do
     dbl=$((sz * 2))
     cp /tmp/green.iconset/icon_${dbl}x${dbl}.png \
        /tmp/green.iconset/icon_${sz}x${sz}@2x.png
   done
   iconutil -c icns /tmp/green.iconset -o /tmp/green-emoji.icns
   ```

10. **Swap the .app's icon:**
    ```
    cp /tmp/green-emoji.icns "<project>/<launcher>.app/Contents/Resources/applet.icns"
    touch "<project>/<launcher>.app"
    ```
    The `touch` nudges Finder to drop the cached generic-applet icon.

11. **Report.** Path to the `.app`, port assumption, whether vite auto-open was detected, and a note that Finder may need a moment (or `Get Info → drag icon onto itself`) to refresh.

## Templates

- `templates/start.applescript.tmpl` — AppleScript launcher source.
- `templates/green-emoji.svg` — 1024×1024 green radial gradient + highlight that mimics 🟢.

## Caveats

- **macOS only.** AppleScript, Terminal, `sips`, `iconutil` are macOS built-ins.
- **Unsigned `.app`.** Gatekeeper warns on first open if the file came from another machine; the user must right-click → Open once.
- **Stale dev servers.** If another instance is bound to the chosen port, Vite fails or picks a new port — verify the port is free before celebrating.
- **Finder icon cache.** If the launcher shows the generic AppleScript applet icon after creation, wait a few seconds or `Get Info` → drag the icon onto itself.
