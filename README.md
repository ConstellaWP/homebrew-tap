# ConstellaWP Homebrew tap

The [ConstellaWP](https://constellawp.com) command-line client for Homebrew.

```sh
brew install constellawp/tap/constellawp
```

It installs two commands that do the same thing: `constellawp` and its short name `cswp`. Then log in:

```sh
cswp auth login
```

The client is also on npm: `npm install -g constellawp`. Its source, documentation and release procedure live in [ConstellaWP/constellawp-cli](https://github.com/ConstellaWP/constellawp-cli).

## Updating the formula

`Formula/constellawp.rb` is copied from `packaging/homebrew/constellawp.rb` in the CLI repository, once a new version is live on npm and `scripts/update-formula.mjs` has written its URL and SHA-256 there.
