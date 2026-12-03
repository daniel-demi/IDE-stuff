# Cursor / VS Code themes

Local color themes. They are folders, not marketplace installs.

| Folder | Theme name in the picker | What it is |
|---|---|---|
| `defron.my-dark-plus-black-1.0.0` | **Dark+ OLED** | Dark+ Tweaked, pitch-black walls, Dark+ status bar (darker), AdaLabs splits |
| `defron.my-dark-2026-1.0.0` | **Dark 2026 OLED** | Dark 2026 Green syntax and green accents, same black walls, same status bar and cursor as Dark+ OLED |
| `defron.my-one-dark-2026-1.0.0` | **One Dark 2026 OLED** | One Dark 2026 Pro syntax, same black walls, same status bar and cursor as Dark+ OLED |
| `defron.my-dark-monokai-1.0.0` | **Dark Monokai OLED** | Dark 2026 Monokai syntax, same black walls, same status bar and cursor as Dark+ OLED |
| `defron.my-dark-cursor-theme-1.0.0` | **Cursor Dark Legacy OLED** | Legacy Cursor Dark syntax and accents, pitch-black walls, caret `#9fcb80` |
| `defron.cursor-dark-oled-1.0.0` | **Cursor Dark OLED** | Current Cursor Dark syntax and colors with pitch-black OLED backgrounds |
| `defron.cursor-dark-classic-oled-1.0.0` | **Cursor Dark Classic OLED** | Cursor Dark Classic syntax and colors with pitch-black OLED backgrounds |
| `defron.cursor-light-quiet-1.0.0` | **Cursor Light Quiet** | Grok Build Light syntax with Quiet Light backgrounds |
| `defron.my-dark-pirokai-1.0.0` | **Dark Pirokai OLED** | Monokai Pirokai Beach Sunset syntax, buttons, and accents, Cursor Dark walls and Dark+ borders |
| `defron.my-pirokai-1.0.0` | **Pirokai OLED** | Monokai Pirokai Beach Sunset syntax, pitch-black walls, green caret, and Dark+ borders |
| `defron.my-light-pirokai-1.0.0` | **My Light Pirokai** | Same Beach Sunset hues, darkened for a light page. Quiet Light walls, My Light+ status bar |
| `defron.my-atom-one-light-1.0.0` | **My Atom One Light** | Atom One Light syntax, Quiet Light walls, My Light+ status bar |
| `defron.my-light-2026-dimmed-1.0.0` | **My Light 2026 Dimmed** | Dimmed Light 2026 syntax, Quiet Light walls, My Light+ status bar |
| `defron.my-light-plus-1.0.0` | **My Light+** | Light+ syntax, Quiet Light walls, My Light+ status bar |
| `defron.my-light-2026-1.0.0` | **My Light 2026** | Dimmed Light 2026 syntax, Light+ chrome |

A theme is a slot in the Color Theme list. Cursor and VS Code only see it if the folder sits in their **extensions** directory.

## Install (this machine or another)

Copy **each theme folder** into the extensions directory. Keep the folder name as-is (`publisher.name-version`).

**Cursor**

```bash
# Windows (Git Bash)
cp -R defron.my-dark-plus-black-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-dark-2026-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-one-dark-2026-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-dark-monokai-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-dark-cursor-theme-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.cursor-dark-oled-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.cursor-dark-classic-oled-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.cursor-light-quiet-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-dark-pirokai-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-pirokai-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-light-pirokai-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-atom-one-light-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-light-2026-dimmed-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-light-plus-1.0.0 "$HOME/.cursor/extensions/"
cp -R defron.my-light-2026-1.0.0 "$HOME/.cursor/extensions/"

# macOS / Linux
cp -R defron.my-dark-plus-black-1.0.0 ~/.cursor/extensions/
cp -R defron.my-dark-2026-1.0.0 ~/.cursor/extensions/
cp -R defron.my-one-dark-2026-1.0.0 ~/.cursor/extensions/
cp -R defron.my-dark-monokai-1.0.0 ~/.cursor/extensions/
cp -R defron.my-dark-cursor-theme-1.0.0 ~/.cursor/extensions/
cp -R defron.cursor-dark-oled-1.0.0 ~/.cursor/extensions/
cp -R defron.cursor-dark-classic-oled-1.0.0 ~/.cursor/extensions/
cp -R defron.cursor-light-quiet-1.0.0 ~/.cursor/extensions/
cp -R defron.my-dark-pirokai-1.0.0 ~/.cursor/extensions/
cp -R defron.my-pirokai-1.0.0 ~/.cursor/extensions/
cp -R defron.my-light-pirokai-1.0.0 ~/.cursor/extensions/
cp -R defron.my-atom-one-light-1.0.0 ~/.cursor/extensions/
cp -R defron.my-light-2026-dimmed-1.0.0 ~/.cursor/extensions/
cp -R defron.my-light-plus-1.0.0 ~/.cursor/extensions/
cp -R defron.my-light-2026-1.0.0 ~/.cursor/extensions/
```

**VS Code**

```bash
# Windows (Git Bash)
cp -R defron.my-dark-plus-black-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-dark-2026-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-one-dark-2026-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-dark-monokai-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-dark-cursor-theme-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.cursor-dark-oled-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.cursor-dark-classic-oled-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.cursor-light-quiet-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-dark-pirokai-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-pirokai-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-light-pirokai-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-atom-one-light-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-light-2026-dimmed-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-light-plus-1.0.0 "$HOME/.vscode/extensions/"
cp -R defron.my-light-2026-1.0.0 "$HOME/.vscode/extensions/"

# macOS / Linux
cp -R defron.my-dark-plus-black-1.0.0 ~/.vscode/extensions/
cp -R defron.my-dark-2026-1.0.0 ~/.vscode/extensions/
cp -R defron.my-one-dark-2026-1.0.0 ~/.vscode/extensions/
cp -R defron.my-dark-monokai-1.0.0 ~/.vscode/extensions/
cp -R defron.my-dark-cursor-theme-1.0.0 ~/.vscode/extensions/
cp -R defron.cursor-dark-oled-1.0.0 ~/.vscode/extensions/
cp -R defron.cursor-dark-classic-oled-1.0.0 ~/.vscode/extensions/
cp -R defron.cursor-light-quiet-1.0.0 ~/.vscode/extensions/
cp -R defron.my-dark-pirokai-1.0.0 ~/.vscode/extensions/
cp -R defron.my-pirokai-1.0.0 ~/.vscode/extensions/
cp -R defron.my-light-pirokai-1.0.0 ~/.vscode/extensions/
cp -R defron.my-atom-one-light-1.0.0 ~/.vscode/extensions/
cp -R defron.my-light-2026-dimmed-1.0.0 ~/.vscode/extensions/
cp -R defron.my-light-plus-1.0.0 ~/.vscode/extensions/
cp -R defron.my-light-2026-1.0.0 ~/.vscode/extensions/
```

Windows Explorer paths if you prefer not to use a shell:

| App | Folder |
|---|---|
| Cursor | `%USERPROFILE%\.cursor\extensions` |
| VS Code | `%USERPROFILE%\.vscode\extensions` |

If a folder with the same name is already there, replace it. Do not nest one copy inside the other (the theme file must sit at `.../themes/*.json` one level under the extension folder, not two).

Then:

1. Reload the window: **Ctrl+Shift+P** (macOS **Cmd+Shift+P**) → **Developer: Reload Window**
2. **Ctrl+K Ctrl+T** (macOS **Cmd+K Cmd+T**) → pick **Dark+ OLED**, **Dark 2026 OLED**, **One Dark 2026 OLED**, **Dark Monokai OLED**, **Cursor Dark Legacy OLED**, **Cursor Dark OLED**, **Cursor Dark Classic OLED**, **Dark Pirokai OLED**, **Pirokai OLED**, **Cursor Light Quiet**, **My Light Pirokai**, **My Atom One Light**, **My Light 2026 Dimmed**, **My Light+**, or **My Light 2026**

To make it the dark theme when the OS is in dark mode, set **Preferences: Color Theme** preferred dark, or in `settings.json`:

```json
"workbench.preferredDarkColorTheme": "Dark 2026 OLED"
```

Use `"Dark+ OLED"` if that is the one you want.

For the light theme when the OS is in light mode:

```json
"workbench.preferredLightColorTheme": "My Atom One Light"
```

## After a git pull on a new machine

From this `cursor-themes` directory, run the same `cp -R` commands as above, then reload.

**Dark 2026 OLED** includes a local copy of Dark 2026 Green’s syntax file (`themes/dark-2026-green-base.json`). **One Dark 2026 OLED** includes a local copy of One Dark 2026 Pro (`themes/one-dark-2026-pro-base.json`). **Dark Monokai OLED** includes a local copy of Dark 2026 Monokai (`themes/dark-2026-monokai-base.json`). **Cursor Dark Legacy OLED** preserves the older Cursor Dark snapshot (`themes/cursor-dark-base.json`). **Cursor Dark OLED** includes a local copy of Cursor Dark (`themes/cursor-dark-current-base.json`) and replaces its main surfaces with pitch black. **Cursor Dark Classic OLED** does the same for Cursor Dark Classic (`themes/cursor-dark-classic-current-base.json`). **Dark Pirokai OLED** is Beach Sunset syntax, terminal text, buttons, and yellow tags, with Cursor Dark editor/panel walls and Dark+ borders (`themes/beach-sunset-base.json`). **Pirokai OLED** keeps pitch-black window colors, uses Dark+ borders, and swaps in Monokai Pirokai Beach Sunset code colors (`themes/cursor-dark-colors.json`). **Cursor Light Quiet** uses a local snapshot of Grok Build Light syntax (`themes/grok-build-light-syntax.json`) with Quiet Light backgrounds. **My Light Pirokai** uses those same code roles with the bright colors darkened, Quiet Light walls, and the My Light+ status bar (`themes/pirokai-light-syntax.json`). **My Atom One Light** includes a local copy of Atom One Light’s code colors (`themes/one-light-base.json`) and paints the window with Quiet Light, keeping the My Light+ status bar. **My Light 2026 Dimmed** and **My Light+** use that same Quiet Light window and status bar, with their own code colors. **My Light 2026** is unchanged. **My Light 2026 Dimmed** and **My Light 2026** include Dimmed Light 2026 syntax. **My Light+** includes Light+ syntax. You do not need those marketplace extensions installed, as long as those base files are present.

## Layout

```
cursor-themes/
  README.md
  defron.my-dark-plus-black-1.0.0/
    package.json
    themes/Dark+ OLED-color-theme.json
  defron.my-dark-2026-1.0.0/
    package.json
    themes/Dark 2026 OLED-color-theme.json
    themes/dark-2026-green-base.json
  defron.my-one-dark-2026-1.0.0/
    package.json
    themes/One Dark 2026 OLED-color-theme.json
    themes/one-dark-2026-pro-base.json
  defron.my-dark-monokai-1.0.0/
    package.json
    themes/Dark Monokai OLED-color-theme.json
    themes/dark-2026-monokai-base.json
  defron.my-dark-cursor-theme-1.0.0/
    package.json
    themes/My Dark Cursor Theme-color-theme.json
    themes/cursor-dark-base.json
  defron.cursor-dark-oled-1.0.0/
    package.json
    themes/Cursor Dark OLED-color-theme.json
    themes/cursor-dark-current-base.json
  defron.cursor-dark-classic-oled-1.0.0/
    package.json
    themes/Cursor Dark Classic OLED-color-theme.json
    themes/cursor-dark-classic-current-base.json
  defron.cursor-light-quiet-1.0.0/
    package.json
    themes/Cursor Light Quiet-color-theme.json
    themes/grok-build-light-syntax.json
  defron.my-dark-pirokai-1.0.0/
    package.json
    themes/Dark Pirokai OLED-color-theme.json
    themes/beach-sunset-base.json
    themes/beach-sunset-syntax.json
  defron.my-pirokai-1.0.0/
    package.json
    themes/My Pirokai-color-theme.json
    themes/cursor-dark-colors.json
  defron.my-light-pirokai-1.0.0/
    package.json
    themes/My Light Pirokai-color-theme.json
    themes/pirokai-light-syntax.json
  defron.my-atom-one-light-1.0.0/
    package.json
    themes/My Atom One Light-color-theme.json
    themes/one-light-base.json
  defron.my-light-2026-dimmed-1.0.0/
    package.json
    themes/My Light 2026 Dimmed-color-theme.json
    themes/dimmed-light-2026-syntax.json
    themes/my-atom-one-light-chrome.json
  defron.my-light-plus-1.0.0/
    package.json
    themes/My Light+-color-theme.json
    themes/light-plus-syntax.json
    themes/my-atom-one-light-chrome.json
  defron.my-light-2026-1.0.0/
    package.json
    themes/My Light 2026-color-theme.json
    themes/dimmed-light-2026-syntax.json
```

`package.json` is the label the picker shows. The JSON under `themes/` is the paint (chrome colors and token colors).
