ghostty

https://ghostty.org/

# install on Void Linux
```bash
sudo xbps-install -S ghostty

# Define config
mkdir -p ~/.config/ghostty
cat <<'EOF' > ~/.config/ghostty/config
font-size = 11
theme = nightfox
EOF

```


# install on Debian Linux (using universal appimage)
```bash

# prerequisites
sudo apt update && sudo apt install -y libfuse2 curl

# download appimage
mkdir -p ~/.local/bin
GHOSTTY_URL=$(curl -s https://api.github.com/repos/pkgforge-dev/ghostty-appimage/releases/latest | grep -oE 'https://[^"]+\.AppImage' | grep 'x86_64' | head -n 1)
curl -fL -o ~/.local/bin/ghostty "$GHOSTTY_URL"
chmod a+x ~/.local/bin/ghostty

# set app icon (for Gnome Desktop)
mkdir -p ~/.local/share/applications
cat <<'EOF' > ~/.local/share/applications/ghostty.desktop
[Desktop Entry]
Type=Application
Name=Ghostty
Comment=Terminal emulator
Exec=/home/jdx/.local/bin/ghostty
Icon=utilities-terminal
Terminal=false
Categories=System;TerminalEmulator;
StartupNotify=true
EOF

# Define config
mkdir -p ~/.config/ghostty
cat <<'EOF' > ~/.config/ghostty/config.ghostty
font-size = 11
theme = Nightfox
EOF

```


# usefull commands
```bash

# show themes
ghostty +list-themes

```
