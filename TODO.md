# TODO:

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
- [ ] add my .zshrc config to repo
- [X] fix waybar blurred background when changing wallpaper
- [X] analyze install.sh script
    - script is safe
- [X] find out how to read the log -> in ~/.cache/hyde
    - [ ] do an install and resolve errors and warnings
    - [ ] fix packages (coolercontrol, renoise)
- [X] add pulseaudio slider to waybar
- [ ] clean up config files, env variables, structure etc
    - [X] put ```install_scripts/*.lst``` files in their own directory ("lists" or sth)
- [X] change waybar volume module to slider instead of just percentage

- [X] update README.md to reflect my repo, not the ProjectHyDE one
    - [ ] populate it

- [ ] clean up and make logs uniform (printing format)

## realtime_audio.sh

- [X] add service for pipewire quantum and fs settings similar to max-user-watches

## theme files 

- [ ] add the themes as archives
- [ ] repackage the themes after chmod -x'ing all the files (as they dont need to be executable)

## sddm

- [ ] install script: handle error Failed to enable unit systemctl enable

## maintenance script

- [ ] add maintenance script to lib/hyde/
- [ ] add logging to it

