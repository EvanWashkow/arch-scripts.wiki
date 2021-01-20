# Problems / Fixes

## General

1. Exit the installer
2. Run other scripts (below)
3. `sudo pacman -Sy`
4. `sudo pacman -S pacman-mirrorlist`
5. `sudo mv /etc/pacman.d/mirrorlist.pacnew /etc/pacman.d/mirrorlist`
6. Run `anarchy`

## v1.3.0

### WiFi doesn't work
1. Run `systemctl start NetworkManager`
2. Run `nmtui`
3. Connect to WiFi