# general-configs

macOS window-management and keyboard configs:

| Directory     | Tool                                                         | Symlink target                        |
| ------------- | ------------------------------------------------------------ | ------------------------------------- |
| `aerospace/`  | [AeroSpace](https://github.com/nikitabobko/AeroSpace) (tiling WM) | `~/.aerospace.toml` (file)            |
| `sketchybar/` | [SketchyBar](https://github.com/FelixKratz/SketchyBar) (status bar) | `~/.config/sketchybar` (folder)       |
| `borders/`    | [JankyBorders](https://github.com/FelixKratz/JankyBorders) (window borders) | `~/.config/borders` (folder)          |
| `karabiner/`  | [Karabiner-Elements](https://karabiner-elements.pqrs.org/) (key remapping) | `~/.config/karabiner` (folder)        |

AeroSpace starts SketchyBar and JankyBorders on login (`after-startup-command`), so install all three together.

AeroSpace is the one file link. It reads `~/.aerospace.toml` from your home directory, and linking a folder there isn't possible.

## Install

### 1. Clone the repo

```sh
git clone <repo-url> ~/code/general-configs
cd ~/code/general-configs
export CONFIGS="$PWD"
```

The commands below use `$CONFIGS`, so run them from the same shell.

### 2. Install the tools

```sh
brew install --cask nikitabobko/tap/aerospace
brew tap FelixKratz/formulae
brew install sketchybar borders
brew install --cask karabiner-elements
```

### 3. Back up any existing configs

If a real folder already exists where a link should go, `ln` puts the link inside that folder instead of replacing it. Move existing configs out of the way first. Each line does nothing if the path isn't there.

```sh
[ -e ~/.aerospace.toml ] && mv ~/.aerospace.toml ~/.aerospace.toml.bak
[ -e ~/.config/sketchybar ] && mv ~/.config/sketchybar ~/.config/sketchybar.bak
[ -e ~/.config/borders ] && mv ~/.config/borders ~/.config/borders.bak
[ -e ~/.config/karabiner ] && mv ~/.config/karabiner ~/.config/karabiner.bak
```

If you had Karabiner set up before, check `~/.config/karabiner.bak/assets/` for any custom rules you want to keep and copy them into `$CONFIGS/karabiner/assets/`.

### 4. Create the symlinks

```sh
mkdir -p ~/.config

# AeroSpace (file)
ln -sf "$CONFIGS/aerospace/.aerospace.toml" ~/.aerospace.toml

# SketchyBar, JankyBorders, Karabiner-Elements (folders)
ln -sfn "$CONFIGS/sketchybar" ~/.config/sketchybar
ln -sfn "$CONFIGS/borders"    ~/.config/borders
ln -sfn "$CONFIGS/karabiner"  ~/.config/karabiner
```

`-n` makes the command safe to re-run: it replaces an existing folder link instead of creating a new link inside it.

### 5. Make the scripts executable

Git normally preserves this, but check if you copied the files another way:

```sh
chmod +x "$CONFIGS/sketchybar/sketchybarrc" "$CONFIGS"/sketchybar/plugins/*.sh "$CONFIGS/borders/bordersrc"
```

### 6. Verify the links

```sh
ls -ld ~/.aerospace.toml ~/.config/sketchybar ~/.config/borders ~/.config/karabiner
```

Each entry should show `-> .../general-configs/...`.

### 7. Start everything

```sh
open -a AeroSpace           # also launches sketchybar and borders
open -a Karabiner-Elements  # grant the permissions it asks for in System Settings
```

AeroSpace needs Accessibility permission (System Settings → Privacy & Security → Accessibility).

If Karabiner-Elements was already running when you created the link, restart its user server so it watches the linked folder:

```sh
launchctl kickstart -k gui/$(id -u)/org.pqrs.service.agent.karabiner_console_user_server
```

## Reloading after edits

Because the configs are symlinked, edit them in this repo and reload:

```sh
aerospace reload-config
sketchybar --reload
brew services restart borders   # or: pkill borders && borders &
```

Karabiner-Elements picks up changes to `karabiner.json` automatically.

Karabiner writes its own `automatic_backups/` folder into `karabiner/`. The repo's `.gitignore` excludes it.
