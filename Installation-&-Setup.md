# Installation 
Currently working as of right now is Arch, Fedora, Nobara, and KDE



## Arch

<Details>
<Summary>Arch Linux, CachyOS, EndevourOS, Manjaro, Garuda Linux etc.</Summary>

```sh
# These are terminal commands!
# AUR - downloads prebuilt binaries so you don't have to compile a ton of Rust.
# If you want to compile a ton of rust, simply drop the -bin on the two packages
yay -S skwd-wall-v2-bin skwd-lens-bin

# Required only if you use KDE Plasma
yay -S skwd-paper-plasma

# Enable the wallpaper daemon
systemctl --user daemon-reload
systemctl --user enable --now skwd-walld.service

# Run using:
skwd-wall-v2
```

> **Note:** `yay` is an AUR helper. If you don't have it, install it or use another helper like `paru`.

</Details>

## Fedora & Nobara

<Details>
<Summary>Fedora, Nobara etc.</Summary>

```sh
# These are terminal commands!
# COPR
sudo dnf install dnf-plugins-core
sudo dnf copr enable piixini/skwd-wall-v2
sudo dnf install skwd-wall-v2 skwd-lens

# Required only if you use KDE Plasma
sudo dnf install skwd-paper-plasma

# Enable the wallpaper daemon
systemctl --user daemon-reload
systemctl --user enable --now skwd-walld.service

# Run using:
skwd-wall-v2
```

</Details>


## KDE

<Details>
<Summary>KDE Plasma fixes and tweaks</Summary>

If you are using KDE Plasma you need the skwd-paper-plasma plugin.
Why do you ask? Because KDE Plasma controls the background layer, so we need to also be KDE Plasma hence the plugin.
You can find the plugin [here](https://github.com/liixini/skwd-paper-plasma) or you can install it through COPR or AUR.

</Details>





# First-Time Setup

1. Put any wallpapers in ~/Pictures/Wallpapers ( image or video)

```sh
mv path/to/image_or_video ~/Picutres/Wallpapers/
```

2. Set up Key binds
```
# Niri
Mod+T hotkey-overlay-title="Skwd-wall" { spawn "skwd-wall-v2"; }

# Hyprland
hl.bind("SUPER + W", hl.dsp.exec_cmd("skwd-wall-v2"))

# KDE Plasma - Use the shortcut app or launch through your launcher
skwd-wall-v2
```

Research how to do this in your specific compositor.

3. And then launch with those keybinds or directly from cli
```sh
skwd-wall-v2                        
```