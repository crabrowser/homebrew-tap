# Homebrew tap

[Cra](https://crabrowser.app), the open-source browser that keeps Arc's spaces, pinned tabs
and shortcuts.

Cra is in Homebrew itself, so you don't need this tap:

```sh
brew install --cask cra
```

This tap holds the same cask and keeps working for anyone who installed from it, under
`crabrowser/tap/cra` or the older `victorkildahl/tap/cra`:

```sh
brew install --cask crabrowser/tap/cra
```

Cra updates itself, like Arc did, so `brew upgrade` leaves it alone unless you pass
`--greedy`. `brew uninstall --zap cra` also removes your spaces, tabs and settings.

The cask follows Cra's latest release within the hour: `.github/workflows/bump-cra.yml`
reads the release's `SHA256SUMS.txt` and commits the new version.
