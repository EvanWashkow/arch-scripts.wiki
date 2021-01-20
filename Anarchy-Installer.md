# Problems / Fixes

## General

1. Exit the installer
2. Run `sudo pacman -Sy`
3. Run `sudo pacman -S pacman-mirrorlist`

## v1.3.0

### WiFi doesn't work
1. Exit the installer
2. Run `systemctl start NetworkManager`
3. Run `nmtui`
4. Connect to WiFi
5. Run `anarchy`