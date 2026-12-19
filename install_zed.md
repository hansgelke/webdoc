# Installing Zed on macOS

## Option 1: Homebrew (recommended)

```bash
brew install --cask zed
```

Preview channel (new features earlier):

```bash
brew install --cask zed@preview
```

Update later with:

```bash
brew upgrade --cask zed
```

## Option 2: Direct download

1. Download the macOS build from <https://zed.dev/download> (universal binary, works on Apple Silicon and Intel).
2. Open the `.dmg` and drag **Zed** into **Applications**.
3. Launch Zed from Applications or Spotlight. It updates itself from then on.

## After installation

### Command-line tool

Open the command palette (`Cmd+Shift+P`) and run:

```
cli: install
```

Then open any folder from the terminal:

```bash
zed .
```

### Settings

- Open settings: `Cmd+,`
- Settings file: `~/.config/zed/settings.json`

### Sign in (optional)

Only needed for collaboration and AI features.

### Extensions

Open with `Cmd+Shift+X`. Useful for embedded/Zephyr work:

| Language | Language server |
|----------|-----------------|
| C/C++    | clangd          |
| Rust     | rust-analyzer   |
| Python   | Pyright / ruff  |

Some language support installs automatically the first time you open a matching file.

## Uninstall

```bash
brew uninstall --cask zed
```

Or delete `Zed.app` from Applications. To remove settings too:

```bash
rm -rf ~/.config/zed ~/Library/Application\ Support/Zed
```
