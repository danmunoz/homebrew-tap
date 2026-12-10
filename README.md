# homebrew-tap

Homebrew casks and formulae for Daniel Munoz software.

```sh
brew install --cask danmunoz/tap/cruftless
brew install danmunoz/tap/simflock
```

| | Kind | CI |
|---|---|---|
| [Cruftless](https://github.com/danmunoz/cruftless) | cask | `cask.yml` |
| [simflock](https://github.com/danmunoz/simflock) | formula, arm64 and macOS 27 | `formula.yml` builds the bottle on a pull request; `publish.yml` (`brew pr-pull`, run by hand) publishes it |

The formula's source and its workflows live in simflock's `Packaging/homebrew/`.
