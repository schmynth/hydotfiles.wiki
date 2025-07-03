# TODO:


- [X] update README.md to reflect my repo, not the ProjectHyDE one
    - [ ] populate it

## config files


## Mounting drives

- [ ] add fstab

## realtime_audio.sh

- [X] add service for pipewire quantum and fs settings similar to max-user-watches

## theme files 

- [X] add the themes as archives
- [X] repackage the themes after chmod -x'ing all the files (as they dont need to be executable)
- [X] add theme files for newsboat
- [X] add theme files for nwg-dock

## sddm

- [ ] install script: handle error Failed to enable unit systemctl enable


## waybar modules

- [ ] add waybar module for video conversion as suggested by this youtube video

## wiki

- [ ] update index with vscode

# Done:

- [X] clean up and make logs uniform (printing format)
- [X] add power menu to rofi (power mode)
    - [X] get the actions from Configs/.config/wlogout
    - [X] get power menu to show with keybind
    - [X] add to all styles
- [X] remove waybar blur, make it fully transparent
    problem: in .config/hypr/themes/theme.conf blur is always reset with new theme
    temporary fix: unset layerrule in ~/.config/hypr/windowrules.conf
- [X] Choose packages (not) to install
    - [X] add package list from own dotfiles
- [X] replace wlogout in waybar power menu with rofi power mode
- [X] remove any grub related interference
- [X] fix alt gr not working (?)
- [X] show language in waybar
- [X] Style lockscreen
- [X] back and forward with mouse buttons in dolphin, works on baremetal...
- [X] add my .zshrc config to repo (Did not do that since it is probably a bad idea)
- [X] fix waybar blurred background when changing wallpaper
- [X] analyze install.sh script
    - script is safe
- [X] find out how to read the log -> in ~/.cache/hyde
- [X] add pulseaudio slider to waybar
- [ ] clean up config files, env variables, structure etc
    - [X] put ```install_scripts/*.lst``` files in their own directory ("lists" or sth)
- [X] change waybar volume module to slider instead of just percentage

## maintenance script

- [X] add maintenance script to lib/hyde/
- [X] add logging to it

## config files

- [X] add virtual surround sink configuration
