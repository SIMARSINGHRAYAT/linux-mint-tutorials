# VS Code and Google Antigravity on Linux Mint

Two separate, copy-and-paste installation guides for Linux Mint.

---

# 1. Microsoft Visual Studio Code

## Step 1 — Download

Official download page:

https://code.visualstudio.com/download

Select:

**Linux → .deb → x64**

## Step 2 — Update Linux Mint

```bash
sudo apt update && sudo apt upgrade -y
```

## Step 3 — Install VS Code

```bash
sudo apt install -y ~/Downloads/code_*_amd64.deb
```

## Step 4 — Verify installation

```bash
code --version
```

## Step 5 — Launch VS Code

```bash
code
```

Open the current folder in VS Code:

```bash
code .
```

---

# 2. Google Antigravity IDE

## Step 1 — Download

Official website:

https://antigravity.google/

Download the **Linux x64 `.tar.gz`** package.

The archive used in this guide is named:

```text
Antigravity.tar.gz
```

## Step 2 — Update Linux Mint

```bash
sudo apt update && sudo apt upgrade -y
```

## Step 3 — Install required utilities and desktop libraries

```bash
sudo apt install -y tar gzip curl wget gpg ca-certificates build-essential
```

```bash
sudo apt install -y libfuse2t64 libnss3 libatk1.0-0t64 libatk-bridge2.0-0t64 libx11-xcb1 libxcb-dri3-0 libdrm2 libgbm1 libasound2t64 libxss1 libgtk-3-0t64 libxshmfence1
```

## Step 4 — Create the installation directory

```bash
mkdir -p ~/Applications/Antigravity
```

## Step 5 — Extract Antigravity

```bash
tar -xzf ~/Downloads/Antigravity.tar.gz -C ~/Applications/Antigravity
```

## Step 6 — Set executable permission

```bash
chmod +x ~/Applications/Antigravity/Antigravity-x64/antigravity
```

## Step 7 — Check missing libraries

```bash
ldd ~/Applications/Antigravity/Antigravity-x64/antigravity | grep "not found"
```

No output means `ldd` did not report missing shared libraries for the main executable.

## Step 8 — Launch Antigravity

```bash
~/Applications/Antigravity/Antigravity-x64/antigravity
```

## Step 9 — Create the application-menu launcher

```bash
mkdir -p ~/.local/share/applications
```

```bash
cat > ~/.local/share/applications/antigravity.desktop <<EOF
[Desktop Entry]
Name=Google Antigravity
Comment=AI-powered development environment
Exec=$HOME/Applications/Antigravity/Antigravity-x64/antigravity
Icon=applications-development
Terminal=false
Type=Application
Categories=Development;IDE;
StartupNotify=true
EOF
```

## Step 10 — Refresh the application menu

```bash
update-desktop-database ~/.local/share/applications
```

Search for **Google Antigravity** in the Linux Mint application menu.

---

## Optional — Chromium sandbox fix

Only use these commands if Antigravity displays an error saying its SUID `chrome-sandbox` helper is incorrectly configured:

```bash
sudo chown root:root ~/Applications/Antigravity/Antigravity-x64/chrome-sandbox
```

```bash
sudo chmod 4755 ~/Applications/Antigravity/Antigravity-x64/chrome-sandbox
```

Do not change sandbox permissions unless that specific error occurs.

---

## Official download links

| Application | Official website |
|---|---|
| Visual Studio Code | https://code.visualstudio.com/download |
| Google Antigravity | https://antigravity.google/ |
