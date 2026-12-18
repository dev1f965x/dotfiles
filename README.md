# dotfiles

Personal configuration for WSL (Ubuntu), managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Packages

| Package        | Target                                  |
| -------------- | --------------------------------------- |
| `zsh`          | `~/.zshrc`                              |
| `starship`     | `~/.config/starship.toml`               |
| `git`          | `~/.gitconfig`, `~/.config/git/ignore`  |
| `editorconfig` | `~/.editorconfig`                       |
| `psql`         | `~/.psqlrc`                             |
| `cph`          | `~/.config/cph/`                        |

## Install

```sh
git clone https://github.com/dev1f965x/dotfiles.git ~/dotfiles
cd ~/dotfiles
stow zsh starship git editorconfig psql cph
```

## Windows

Git for Windows does not read these files. Keep its global config in sync manually:

```powershell
git config --global user.name "Cocos Nucifera"
git config --global user.email "315394198+dev1f965x@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.autocrlf false
```
