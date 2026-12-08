# Ultrapaint's Homebrew tap

[Ultrapaint](https://github.com/ultrapaint/ultrapaint)'s desktop app for macOS (Apple silicon), and
the `ultrapaint` command that agents outside the app start (`ultrapaint mcp`), linked from inside
the app. `brew uninstall --cask ultrapaint` removes both.

```bash
brew install --cask ultrapaint/tap/ultrapaint
```

Update it with `brew upgrade --cask ultrapaint`. The cask follows Ultrapaint's latest release
within the hour (`.github/workflows/follow.yml`).
