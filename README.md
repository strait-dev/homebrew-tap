<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme-banner-dark.png">
    <img src=".github/readme-banner-light.png" alt="Strait: durable workflows for AI agents and humans" width="100%">
  </picture>
</h1>

# Homebrew tap for the Strait CLI

[Strait](https://github.com/strait-dev/strait) runs durable workflows for AI agents and humans. This repository holds the Homebrew recipe of its [command line tool](https://github.com/strait-dev/cli).

```bash
brew trust strait-dev/tap
brew install strait-dev/tap/strait
```

Update it with `brew upgrade strait`. Homebrew asks you to trust a tap once per machine.

Each release of the CLI writes `Casks/strait.rb`, so do not edit it by hand. Report problems in the [CLI repository](https://github.com/strait-dev/cli/issues). The full guide is at [docs.strait.dev/cli/overview](https://docs.strait.dev/cli/overview).
