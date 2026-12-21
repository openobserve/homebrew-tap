# homebrew-tap

Homebrew tap for OpenObserve tools.

## o2 (OpenObserve CLI)

```sh
brew install --cask openobserve/tap/o2
```

`o2` is a cask from v2 on. It is updated by the [o2-cli](https://github.com/openobserve/o2-cli) release workflow.

### Moving from the old `o2` formula (v1.x)

The v1.x CLI was a formula, which this tap no longer carries. Remove it, then install the cask:

```sh
brew uninstall o2
brew install --cask openobserve/tap/o2
```

## Other formulae

- `zinc` and `zincsearch`: `brew install openobserve/tap/zincsearch`
