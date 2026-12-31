# lazygit

[lazygit](https://github.com/jesseduffield/lazygit) is a terminal interface for Git. Run `lazygit` inside a Git repository to review diffs, stage changes, and manage commits and branches.

## Installation

- macOS — `brew install lazygit` using [Homebrew](https://formulae.brew.sh/formula/lazygit)

## Custom Config

The [config.yml](./config.yml) sets `gui.separateStagedAndUnstagedFiles` to `false` so staged and unstaged files appear together in the Files panel.

Run `lazygit --print-config-dir` to find your config directory, then place `config.yml` there. If you already have a config file, add the setting under your existing `gui` section.
