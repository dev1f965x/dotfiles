# dotfiles

Personal configuration for WSL (Ubuntu), managed with [GNU Stow](https://www.gnu.org/software/stow/). Themed with [Catppuccin](https://catppuccin.com/) Mocha.

## Packages

| Package        | Target                                                        |
| -------------- | ------------------------------------------------------------- |
| `zsh`          | `~/.zshrc`, `~/.zsh/`                                         |
| `starship`     | `~/.config/starship.toml`                                     |
| `git`          | `~/.gitconfig`, `~/.config/git/`                              |
| `editorconfig` | `~/.editorconfig`                                             |
| `psql`         | `~/.psqlrc`                                                   |
| `cph`          | `~/.config/cph/`                                              |
| `bat`          | `~/.config/bat/`                                              |
| `eza`          | `~/.config/eza/`                                              |
| `btop`         | `~/.config/btop/themes/`                                      |
| `lazygit`      | `~/.config/lazygit/config.yml`                                |
| `fastfetch`    | `~/.config/fastfetch/config.jsonc`                            |
| `tmux`         | `~/.config/tmux/tmux.conf`                                    |

## Requirements

```sh
sudo apt install zsh stow fzf zoxide bat eza git-delta btop lazygit fastfetch tmux
```

Also: [Oh My Zsh](https://ohmyz.sh/) with `zsh-autosuggestions` and `zsh-syntax-highlighting`, [Starship](https://starship.rs/), and a [Nerd Font](https://www.nerdfonts.com/) in the terminal.

## Install

```sh
git clone https://github.com/dev1f965x/dotfiles.git ~/dotfiles
cd ~/dotfiles
stow zsh starship git editorconfig psql cph bat eza fastfetch
stow --no-folding btop lazygit tmux
git clone -b v2.3.2 https://github.com/catppuccin/tmux.git ~/.config/tmux/plugins/catppuccin/tmux
git clone https://github.com/tmux-plugins/tmux-cpu ~/.config/tmux/plugins/tmux-plugins/tmux-cpu
git clone https://github.com/tmux-plugins/tmux-battery ~/.config/tmux/plugins/tmux-plugins/tmux-battery
batcat cache --build
```

`btop`, `lazygit`, and `tmux` keep their own state or plugins in these directories, so they are stowed without folding.

## Windows

Git for Windows does not read these files. Keep its global config in sync manually:

```powershell
git config --global user.name "Cocos Nucifera"
git config --global user.email "315394198+dev1f965x@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.autocrlf false
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```
