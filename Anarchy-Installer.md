# Problems / Fixes

## v1.3.0

### WiFi doesn't work
1. Exit the installer
2. Run `sudo systemctl start NetworkManager`
3. Follow the [Arch Documentation for nmcli](https://wiki.archlinux.org/index.php/NetworkManager#nmcli_examples)
4. Run `anarchy`