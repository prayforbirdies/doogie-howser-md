# Doogie Howser, M.D. theme

A VS Code color theme inspired by Doogie's blue-and-white diary screen. Deep
blues and bright text keep the retro feel, with soft cyan, green, and amber
accents for a little extra color.

## Contents

- [Prerequisites](#prerequisites)
- [Quick try (no install)](#quick-try-no-install)
- [Build and install the extension](#build-and-install-the-extension)
- [Publish to the VS Code Marketplace](#publish-to-the-vs-code-marketplace)
- [Project layout](#project-layout)

## Prerequisites

- [VS Code](https://code.visualstudio.com/) 1.75 or newer
- [Node.js](https://nodejs.org/) (LTS) with `npm`/`npx`
- Git (to clone this repo)

## Quick try (no install)

Use this to preview the theme while editing it.

1. Clone the repo and open the folder in VS Code:
   ```bash
   git clone https://github.com/prayforbirdies/doogie-howser-md.git
   code doogie-howser-md
   ```
2. Press `F5`. A new **Extension Development Host** window opens.
3. In that window press `Ctrl+K Ctrl+T` (`Cmd+K Cmd+T` on macOS), or open the
   Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run
   **Preferences: Color Theme**.
4. Select **Doogie Howser, M.D.**

Closing that window removes the theme; nothing is installed.

## Build and install the extension

### 1. Package the extension into a `.vsix` file

From the repo root, in a terminal (VS Code: **Terminal > New Terminal**):

```bash
npx @vscode/vsce package
```

- Answer `y` if `npx` asks to install `@vscode/vsce`.
- This creates `doogie-howser-md-<version>.vsix` (for example
  `doogie-howser-md-0.1.1.vsix`) in the repo root. VSIX files are ignored
  by Git; attach one to a GitHub Release if you want to share a direct download.
- See [Before you publish](#before-you-publish) for the pre-release checklist.

### 2. Install the `.vsix` in VS Code

**Option A: from the UI**

1. Open the Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`).
2. Click the `...` (**Views and More Actions**) menu at the top of the panel.
3. Choose **Install from VSIX...**.
4. Select the `.vsix` file you just built.

**Option B: from the command line**

```bash
code --install-extension doogie-howser-md-0.1.1.vsix
```

### 3. Activate the theme

1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`).
2. Run **Preferences: Color Theme**.
3. Pick **Doogie Howser, M.D.**

If it doesn't appear, run **Developer: Reload Window**.

### Uninstall

Extensions view > **Doogie Howser, M.D.** > **Uninstall**, or:

```bash
code --uninstall-extension prayforbirdies.doogie-howser-md
```

## Publish to the VS Code Marketplace

### Before you publish

- `LICENSE` (MIT) and `icon.png` (128x128) are already included and referenced
  in `package.json`.
- Optionally add screenshots to this README (use absolute `https://` image
  URLs).
- Confirm `publisher` in `package.json` matches your Marketplace publisher ID
  (currently `prayforbirdies`). Change it if your publisher ID differs.
- Bump `version` in `package.json` for every release (Marketplace rejects
  duplicate versions).

### One-time setup

1. **Create a Microsoft/Azure DevOps account** at
   <https://dev.azure.com> (sign in with a Microsoft account).
2. **Create a Personal Access Token (PAT)**:
   1. In Azure DevOps, click **User settings > Personal access tokens >
      New Token**.
   2. **Organization:** *All accessible organizations*.
   3. **Scopes:** choose **Custom defined**, then **Show all scopes**, and
      under **Marketplace** tick **Manage**.
   4. Create the token and copy it; it is shown only once.
3. **Create a publisher** at <https://marketplace.visualstudio.com/manage>
   (**Create publisher**). The publisher **ID** must match `publisher` in
   `package.json`.

### Publish

```bash
npx @vscode/vsce login <your-publisher-id>   # paste the PAT when prompted
npx @vscode/vsce publish                     # publishes the current version
```

You can bump and publish in one step:

```bash
npx @vscode/vsce publish patch   # or minor / major
```

Alternatively, upload the `.vsix` manually: open
<https://marketplace.visualstudio.com/manage>, choose your publisher, then
**New extension > Visual Studio Code** and select the file.

After verification (usually a few minutes) the theme appears at
`https://marketplace.visualstudio.com/items?itemName=<publisher>.doogie-howser-md`
and can be installed from the Extensions view.

### Optional: Open VSX

VS Code forks (VSCodium, etc.) use [Open VSX](https://open-vsx.org/). Publish
there with `npx ovsx publish <file>.vsix -p <token>`.

More detail: [Publishing Extensions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension).

## Project layout

| Path | Purpose |
| --- | --- |
| `package.json` | Extension manifest (name, publisher, version, theme contribution) |
| `themes/doogie-howser-color-theme.json` | The color theme definition |
| `icon.png` | Marketplace icon (original artwork) |
| `LICENSE` | MIT license |
| `*.vsix` | Local package output (ignored by Git) |

## License

[MIT](LICENSE). Free to use, modify, and redistribute.
