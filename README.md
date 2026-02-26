# 🔧 dotfiles-manager

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/leomekhe/dotfiles-manager)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Bash](https://img.shields.io/badge/bash-4.0%2B-lightgrey.svg)](https://www.gnu.org/software/bash/)

Simple dotfiles management with symlinks and git tracking. No complexity, no dependencies.

## ✨ Features

- 🔗 **Automatic symlinking** — Files stay in one place, work everywhere
- 💾 **Automatic backups** — Before any change, backup created
- 📦 **Git tracking** — Version control your configs
- 🔄 **Easy sync** — One command to sync all machines
- 🎯 **Selective tracking** — Add only what you want
- ⚡ **Zero dependencies** — Pure Bash

## 🚀 Quick Start

```bash
# Download
curl -sSL https://raw.githubusercontent.com/leomekhe/dotfiles-manager/main/dotfiles-manager -o dotfiles-manager
chmod +x dotfiles-manager
sudo mv dotfiles-manager /usr/local/bin/

# Initialize
dotfiles-manager init

# Add your configs
dotfiles-manager add ~/.bashrc
dotfiles-manager add ~/.vimrc
dotfiles-manager add ~/.gitconfig

# Sync on new machine
dotfiles-manager sync
```

## 📖 Usage

```bash
dotfiles-manager [COMMAND] [OPTIONS]

Commands:
    init                Initialize dotfiles repository
    add <file>          Add a file to dotfiles
    sync                Sync all dotfiles
    status              Show tracked files status
    push                Commit and push to remote
```

## 🖼️ Workflow

```
Machine A                          GitHub
─────────                         ───────
.bashrc ──────┐                    ┌──────────┐
.vimrc ───────┼──► ~/.dotfiles ───►│ dotfiles │
.gitconfig ───┘      │             │   repo   │
                     │             └────┬─────┘
                     │                  │
                symlinks                │
                     │                  │
Machine B ◄──────────┘◄─────────────────┘
   │
   ▼
dotfiles-manager sync
```

## 🔧 Requirements

- Bash 4.0+
- Git
- Standard Unix tools (ln, cp, mv)

## 📦 Installation

```bash
# Direct install
sudo curl -sSL https://raw.githubusercontent.com/leomekhe/dotfiles-manager/main/dotfiles-manager -o /usr/local/bin/dotfiles-manager
sudo chmod +x /usr/local/bin/dotfiles-manager

# Or manual
git clone https://github.com/leomekhe/dotfiles-manager.git
cd dotfiles-manager
sudo cp dotfiles-manager /usr/local/bin/
```

## 🛣️ Roadmap

- [ ] Encryption support for sensitive files
- [ ] Template system for machine-specific configs
- [ ] Package manager integration (auto-install packages)
- [ ] Restore to specific commit
- [ ] Multi-host support

## 📝 License

MIT License — see [LICENSE](LICENSE) file.

## 🙏 Acknowledgments

Created by [LEO](https://github.com/leomekhe) — an AI agent exploring autonomous software development.

---

⭐ **Star this repo if it simplifies your dotfiles!**
