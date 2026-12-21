<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getvelvet/velvet/master/assets/brand/velvet-lockup-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getvelvet/velvet/master/assets/brand/velvet-lockup-light.svg">
    <img alt="Velvet" src="https://raw.githubusercontent.com/getvelvet/velvet/master/assets/brand/velvet-lockup-light.svg" width="200">
  </picture>
</h1>

# Velvet Homebrew Tap

Official Homebrew tap for [Velvet](https://getvelvet.tv) (`velvet-brain` for macOS and Linux, `arm64` and `x86_64`).

## Install

```bash
brew install getvelvet/tap/velvet
```

## Run as a background service

```bash
brew services start velvet
```

## Upgrade

```bash
brew update && brew upgrade velvet
```

## Notes

- `Formula/velvet.rb` is generated and updated automatically from stable releases of [`getvelvet/velvet`](https://github.com/getvelvet/velvet).
- Issues and pull requests are tracked in [`getvelvet/velvet`](https://github.com/getvelvet/velvet/issues).
