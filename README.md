# Supergraphics '74

A VS Code color theme extension inspired by bold **1970s architectural supergraphics** — sweeping stripes of tangerine, mustard gold, warm tomato, and avocado green paired with warm walnut wood and off-white plaster walls.

## Included Themes

- **Supergraphics '74 Dark** — Warm espresso walnut surfaces with luminous 70s ribbon accents.
- **Supergraphics '74 Light** — Warm off-white plaster walls with crisp, high-contrast supergraphic stripes.

Both variants feature warm UI chrome accents (tangerine primary highlights, mustard gold secondary accents, soft translucent borders, and 6-color supergraphic bracket pairs) and tuned syntax + semantic highlighting.

---

## Using Locally

### Option A: Live Preview (Recommended while tweaking colors)
1. Open this folder in VS Code.
2. Press `F5` to launch an **Extension Development Host** window.
3. Open the Theme Picker (`Ctrl+K Ctrl+T`) and choose **Supergraphics '74 Dark** or **Supergraphics '74 Light**.
4. Any edits to `themes/*.json` update live in the preview window.

### Option B: Install Locally (Permanent without packaging)
Copy or symlink this folder into your VS Code extensions directory:
- **Windows:** `%USERPROFILE%\.vscode\extensions\supergraphics-74`
- **macOS / Linux:** `~/.vscode/extensions/supergraphics-74`

Restart VS Code and select the theme from `Ctrl+K Ctrl+T`.

---

## Packaging & Sharing Across Devices (`.vsix`)

1. Install the VS Code Extension Manager (or run via `npx`):
   ```bash
   npx @vscode/vsce package
   ```
2. This creates `supergraphics-74-0.1.0.vsix`.
3. Install on any machine via CLI:
   ```bash
   code --install-extension supergraphics-74-0.1.0.vsix
   ```
   Or in VS Code: **Extensions (`Ctrl+Shift+X`) → `...` menu → Install from VSIX...**

---

## Publishing to the Marketplace

1. Update `"publisher"` in `package.json` to your Marketplace publisher ID (and optionally add `"repository"`).
2. **VS Code Marketplace (Trusted Publishing / OIDC):**
   - Configure **Trusted Publishing** for your publisher at <https://marketplace.visualstudio.com/manage> pointing to this repo and `.github/workflows/publish.yml`.
   - Every push to `main` automatically bumps the patch version and runs `npx @vscode/vsce publish --oidc` via GitHub Actions.
   - Once published, VS Code's built-in **Settings Sync** automatically keeps it synced across all your devices.
3. **Open VSX Registry** *(optional, for VSCodium, Cursor, etc.)*:
   ```bash
   npx ovsx publish -p <your-ovsx-token>
   ```
