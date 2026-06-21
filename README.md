# green-launcher

A Claude Code skill that builds a double-clickable **macOS launcher `.app`** for any local dev project, with a green-emoji-style icon.

Drop the `.app` into the project root. Double-click it → Terminal opens, the dev server starts, the browser loads.

![green emoji icon](templates/green-emoji.svg)

## Triggers

Say any of these to Claude Code in a session:

- `🟢 launcher for <project>`
- `make a launcher for X`
- `give me a quick starter button / double-click starter`
- `make a green emoji launcher`
- `/green-launcher`

## What it does

1. Confirms the project has a `package.json` and a `dev` script.
2. Detects your package manager (pnpm / yarn / npm) from the lockfile.
3. Checks `vite.config.*` for `server.open: true` so the launcher doesn't open a second browser tab.
4. Writes an AppleScript that `cd`s into the project, runs `<pm> install` if `node_modules/` is missing, and runs the dev command on the detected port.
5. Compiles the AppleScript to `Start <project>.app` with `osacompile`.
6. Renders the bundled green-emoji SVG into a multi-resolution `.icns` (sizes 16 → 1024) using `sips` + `iconutil`.
7. Swaps the applet's default icon for the green one.

Result: a single `.app` sitting in your project root, ready to double-click.

## Requirements

- macOS (uses `osascript`, `osacompile`, `sips`, `iconutil` — all built-ins).
- A project with a `package.json` and a `dev` script.

## Manual usage (without Claude)

If you want to build a launcher without Claude in the loop:

```bash
PROJECT="/absolute/path/to/your/project"
NAME="$(basename "$PROJECT")"

# 1. Write the AppleScript
sed -e "s|{{PROJECT_PATH}}|$PROJECT|" \
    -e "s|{{INSTALL_CMD}}|pnpm install|" \
    -e "s|{{LAUNCH_LINE}}|pnpm dev --port 5173|" \
    templates/start.applescript.tmpl > /tmp/start.applescript

# 2. Compile the .app
osacompile -o "$PROJECT/Start $NAME.app" /tmp/start.applescript

# 3. Build the icon
mkdir -p /tmp/green.iconset
for sz in 16 32 64 128 256 512 1024; do
  sips -s format png -z $sz $sz templates/green-emoji.svg \
    --out /tmp/green.iconset/icon_${sz}x${sz}.png > /dev/null
done
for sz in 16 32 128 256 512; do
  dbl=$((sz * 2))
  cp /tmp/green.iconset/icon_${dbl}x${dbl}.png \
     /tmp/green.iconset/icon_${sz}x${sz}@2x.png
done
iconutil -c icns /tmp/green.iconset -o /tmp/green-emoji.icns

# 4. Swap the icon + nudge Finder
cp /tmp/green-emoji.icns "$PROJECT/Start $NAME.app/Contents/Resources/applet.icns"
touch "$PROJECT/Start $NAME.app"
```

## Caveats

- **Unsigned `.app`.** Gatekeeper warns on first open if the file came from another machine — right-click → Open the first time.
- **Finder icon cache.** If the launcher shows the generic AppleScript applet icon after creation, wait a few seconds or `Get Info` → drag the icon onto itself to refresh.
- **Stale dev server on the same port.** If another process owns the port, Vite either fails or picks a new port. Kill old dev servers before launching.

## Files

```
green-launcher/
├── SKILL.md                     # skill definition Claude Code reads
├── README.md                    # this file
├── LICENSE                      # MIT
└── templates/
    ├── start.applescript.tmpl   # AppleScript launcher template
    └── green-emoji.svg          # 1024×1024 green-circle gradient
```

## License

MIT — see [LICENSE](LICENSE).
