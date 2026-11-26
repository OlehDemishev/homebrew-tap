# Homebrew tap for AI Hub Bar

[AI Hub Bar](https://github.com/OlehDemishev/AIHubBar) is a free, open-source menu bar app for macOS: the usage limits of Claude, Codex, Copilot, Gemini CLI and Cursor, every running agent session, and permission requests answered from a notification.

## Install

```bash
brew tap olehdemishev/tap
brew trust olehdemishev/tap      # newer Homebrew asks for this before a tap outside its own
brew install --cask ai-hub-bar
```

The app is signed with a Developer ID and notarized by Apple. After the install it updates itself (Settings → General → Updates), so `brew upgrade` is not needed.

## Remove

```bash
brew uninstall --cask ai-hub-bar
brew untap olehdemishev/tap
```

`brew uninstall --zap --cask ai-hub-bar` also removes the app's settings and data.

The cask is kept in step with the releases of the main repository. Questions and problems: [issues of AI Hub Bar](https://github.com/OlehDemishev/AIHubBar/issues).
