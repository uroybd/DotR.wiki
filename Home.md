# DotR Wiki

[![PR Check](https://github.com/uroybd/DotR/actions/workflows/pr-check.yml/badge.svg)](https://github.com/uroybd/DotR/actions/workflows/pr-check.yml)
[![codecov](https://codecov.io/gh/uroybd/DotR/branch/main/graph/badge.svg)](https://codecov.io/gh/uroybd/DotR)
[![License](https://img.shields.io/github/license/uroybd/DotR)](https://github.com/uroybd/DotR/blob/main/LICENSE)

Welcome to the DotR wiki! DotR is a dotfiles manager written in Rust that helps you manage your configuration files with ease.

> **⚠️ WARNING:** This is still pre-alpha. The schema is evolving, performance is sub-par. Use it with caution.

## Quick Links

- [Installation Guide](#installation)
- [Usage Guide](#usage)
- [Configuration](Configuration)
- [Templating](Templating)
- [Actions](Actions)
- [Profiles](Profiles)
- [Diff Command](Diff)
- [Dry Run Mode](Diff#dry-run-mode)
- [Project Repository](https://github.com/uroybd/DotR)

## Installation

### Homebrew (macOS and Linux)
```bash
brew tap uroybd/tap
brew install dotr
```

### Cargo
```bash
cargo install dotr-dear
```

### From Source
```bash
cargo install --git https://github.com/uroybd/DotR
```

### Pre-built Binaries
Download the latest release for your platform from the [releases page](https://github.com/uroybd/DotR/releases):
- **Apple Silicon (M1/M2/M3)**: `dotr-aarch64-apple-darwin.tar.gz`
- **Linux (x86_64)**: `dotr-x86_64-unknown-linux-gnu.tar.gz`

Extract and move the binary to your PATH:
```bash
tar xzf dotr-*.tar.gz
sudo mv dotr /usr/local/bin/
```

## Usage

```
Usage: dotr [OPTIONS] [COMMAND]

Commands:
  init        Intialize dotfiles repository.
  import      Import dotfile and update configuration.
  deploy      Deploy dotfiles from repository.
  update      Update dotfiles from deployed versions.
  diff        Show differences between dotfiles.
  print-vars  Print all user variables.
  help        Print this message or the help of the given subcommand(s)

Options:
  -w, --working-dir <WORKING_DIR>  
  -h, --help                       Print help
  -V, --version                    Print version
```

### Quick Examples

```bash
# Initialize a new dotfiles repository
dotr init

# Import a dotfile
dotr import ~/.bashrc

# Import with a custom package name
dotr import ~/.config/my-app --name myapp

# Ignore patterns can be added in config.toml to exclude files
# Example: ignore = ["*.log", "cache/", "node_modules/"]

# Deploy all dotfiles
dotr deploy

# Deploy with clean mode (removes untracked files)
dotr deploy --clean

# Deploy with dry run (preview without making changes)
dotr deploy --dry-run

# Deploy and continue on errors
dotr deploy --ignore-errors

# Check differences before deploying
dotr diff

# Update dotfiles
dotr update

# Update with dry run (preview without making changes)
dotr update --dry-run

# View all variables (including environment variables)
dotr print-vars

# Deploy specific packages
dotr deploy -p f_bashrc d_nvim

# Deploy with a profile
dotr deploy --profile work

# Check differences with profile
dotr diff --profile work

# Or set a default profile via environment variable
export DOTR_PROFILE=work
dotr deploy
```

## Features & Roadmap

- [x] Import configs
- [x] Copy configs
- [x] Update configs
- [x] Templating and variables
- [x] Actions (pre/post hooks)
- [x] Profiles (environment-specific configurations)
- [x] Diff command (preview changes)
- [x] Granular copying and backups
- [x] Interactive prompts (config/package/profile level)
- [x] Dry run mode (preview deploy/update without changes)
- [ ] Symlinking config

## About

DotR is a dotfiles manager that is "as dear as a daughter" - making configuration management simple and reliable.
