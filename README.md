# VS Code and Google Antigravity on Linux Mint

A practical installation guide for setting up **Microsoft Visual Studio Code** and **Google Antigravity IDE** on Linux Mint, including terminal commands, dependencies, extraction, launching, and application-menu integration.

> **Scope:** This README documents the installation workflow discussed in this setup. Commands are written for a typical 64-bit Intel/AMD Linux Mint installation. Package availability can vary with the Linux Mint/Ubuntu base version.

---

## Table of contents

- [System update](#1-system-update)
- [Install Microsoft Visual Studio Code](#2-install-microsoft-visual-studio-code)
- [Prepare Linux Mint for Antigravity](#3-prepare-linux-mint-for-antigravity)
- [Extract Antigravity](#4-extract-antigravity)
- [Inspect and verify Antigravity](#5-inspect-and-verify-antigravity)
- [Launch Antigravity](#6-launch-antigravity)
- [Create an application-menu launcher](#7-create-an-application-menu-launcher)
- [Useful maintenance commands](#8-useful-maintenance-commands)
- [Troubleshooting](#9-troubleshooting)
- [Official resources](#10-official-resources)

---

## 1. System update

Open Terminal with `Ctrl + Alt + T`.

Refresh package lists and install available upgrades:

```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Install Microsoft Visual Studio Code

### Option A — Recommended graphical installation

For users who prefer not to use the terminal:

1. Open the official [Visual Studio Code download page](https://code.visualstudio.com/download).
2. Under Linux, download the **`.deb` x64** package for a standard Intel/AMD 64-bit computer.
3. Open the Downloads folder.
4. Double-click the downloaded `.deb` file.
5. Install it using Linux Mint's package installer.

The official `.deb` installer can configure Microsoft's package repository so future updates can be delivered through the system package manager.

### Option B — Install using Microsoft's official APT repository

Install the tools needed to configure the repository:

```bash
sudo apt install -y wget gpg
```

Download and register Microsoft's signing key:

```bash
wget -qO- https://packages.microsoft.com/keys/microsoft.asc \
  | sudo gpg --dearmor --yes -o /usr/share/keyrings/microsoft.gpg
```

Add the VS Code repository:

```bash
echo "Types: deb
URIs: https://packages.microsoft.com/repos/code
Suites: stable
Components: main
Architectures: amd64,arm64
Signed-By: /usr/share/keyrings/microsoft.gpg" \
| sudo tee /etc/apt/sources.list.d/vscode.sources > /dev/null
```

Update package lists and install VS Code:

```bash
sudo apt update
sudo apt install -y code
```

### Verify VS Code

```bash
code --version
```

Open VS Code:

```bash
code
```

Open the current directory as a project:

```bash
code .
```

---

## 3. Prepare Linux Mint for Antigravity

The Antigravity download used in this walkthrough was a `.tar.gz` archive. The archive contains the application executable and bundled Electron/Chromium runtime files.

First, install archive and diagnostic utilities:

```bash
sudo apt update
sudo apt install -y tar gzip curl wget gpg ca-certificates build-essential
```

Install commonly required desktop runtime libraries:

```bash
sudo apt install -y \
  libfuse2t64 \
  libnss3 \
  libatk1.0-0t64 \
  libatk-bridge2.0-0t64 \
  libx11-xcb1 \
  libxcb-dri3-0 \
  libdrm2 \
  libgbm1 \
  libasound2t64 \
  libxss1 \
  libgtk-3-0t64 \
  libxshmfence1
```

**Important compatibility note:** The `t64` package names above apply to Ubuntu bases where those package transitions are present. On another Linux Mint/Ubuntu release, package names may differ. If APT says a package cannot be located, do not blindly substitute packages; check the package name available for that release.

Some of these libraries may already be installed. This is a general runtime preparation list, not a claim that every package is mandatory for every Antigravity build.

---

## 4. Extract Antigravity

Download Antigravity from the official [Google Antigravity website](https://antigravity.google/). Select the Linux x64 archive for a standard AMD/Intel 64-bit system.

The downloaded file in this walkthrough was named:

```text
Antigravity.tar.gz
```

Create an application directory:

```bash
mkdir -p ~/Applications/Antigravity
```

Extract the archive:

```bash
tar -xzf ~/Downloads/Antigravity.tar.gz \
  -C ~/Applications/Antigravity
```

The extracted directory observed in this walkthrough was:

```text
~/Applications/Antigravity/Antigravity-x64
```

List its contents:

```bash
ls -lah ~/Applications/Antigravity
```

```bash
ls -lah ~/Applications/Antigravity/Antigravity-x64
```

The inspected archive contained files including:

- `antigravity` — main executable
- `chrome-sandbox` — Chromium sandbox helper
- `chrome_crashpad_handler`
- `libffmpeg.so`
- `libvulkan.so.1`
- `resources/app.asar` — packaged application resources
- `locales/` — locale files

The actual extracted structure may change between Antigravity releases.

---

## 5. Inspect and verify Antigravity

### Find executable files

```bash
find ~/Applications/Antigravity/Antigravity-x64 \
  -maxdepth 3 -type f -executable
```

### Find icons and sandbox helper

```bash
find ~/Applications/Antigravity/Antigravity-x64 \
  -type f \( -iname "*.png" -o -iname "*.svg" \
  -o -iname "*.icns" -o -name "chrome-sandbox" \)
```

### Inspect application resources

```bash
ls -lah ~/Applications/Antigravity/Antigravity-x64/resources
```

### Check for missing shared libraries

```bash
ldd ~/Applications/Antigravity/Antigravity-x64/antigravity \
  | grep "not found"
```

If this command prints nothing, no missing shared libraries were reported by `ldd` for the main executable. It does not guarantee that every runtime feature or dynamically loaded component is available.

### Check system library compatibility

```bash
ldd --version
```

Check whether the system C++ library exports the required GLIBCXX symbol:

```bash
strings /usr/lib/x86_64-linux-gnu/libstdc++.so.6 \
  | grep GLIBCXX_3.4.25
```

If the symbol is printed, that version is available in that library.

---

## 6. Launch Antigravity

The executable found in this walkthrough was:

```text
~/Applications/Antigravity/Antigravity-x64/antigravity
```

Launch it:

```bash
~/Applications/Antigravity/Antigravity-x64/antigravity
```

If the executable permission is missing, set it:

```bash
chmod +x ~/Applications/Antigravity/Antigravity-x64/antigravity
```

Then launch it again.

### Chromium sandbox note

The archive contains a `chrome-sandbox` helper. Do **not** change its ownership or permissions unless Antigravity actually reports a sandbox-helper configuration error and the vendor's instructions for that build require it.

If the application reports that the SUID sandbox helper is incorrectly configured, inspect the helper first:

```bash
ls -l ~/Applications/Antigravity/Antigravity-x64/chrome-sandbox
```

The conventional SUID helper configuration on Linux is root ownership and mode `4755`. Only if this is confirmed as the required fix for the downloaded build, run:

```bash
sudo chown root:root \
  ~/Applications/Antigravity/Antigravity-x64/chrome-sandbox

sudo chmod 4755 \
  ~/Applications/Antigravity/Antigravity-x64/chrome-sandbox
```

Do not apply these permissions to the whole application directory. Do not use `--no-sandbox` as a permanent workaround; disabling the sandbox weakens application security.

---

## 7. Create an application-menu launcher

After confirming that Antigravity launches correctly, create a desktop entry so it appears in the Linux Mint application menu.

Create the applications directory:

```bash
mkdir -p ~/.local/share/applications
```

Create the launcher file:

```bash
nano ~/.local/share/applications/antigravity.desktop
```

Paste:

```ini
[Desktop Entry]
Name=Google Antigravity
Comment=AI-powered development environment
Exec=/home/kilzsnippet/Applications/Antigravity/Antigravity-x64/antigravity
Icon=applications-development
Terminal=false
Type=Application
Categories=Development;IDE;
StartupNotify=true
```

Save in Nano:

- `Ctrl + O`, then press `Enter` to save.
- `Ctrl + X` to exit.

> **Important:** The `Exec` path above uses the username `kilzsnippet` observed in this walkthrough. If your Linux username or installation location is different, edit the path accordingly. The `Icon` value is a generic system icon; replace it with the path to a suitable bundled icon if one is available.

Refresh the desktop-entry database:

```bash
update-desktop-database ~/.local/share/applications
```

You can now search for **Google Antigravity** in the Linux Mint application menu. If it does not appear immediately, log out and back in or refresh the menu.

---

## 8. Useful maintenance commands

### Open Antigravity from the terminal

```bash
~/Applications/Antigravity/Antigravity-x64/antigravity
```

### Open VS Code

```bash
code
```

### Open a project in VS Code

```bash
code /path/to/project
```

### Open the current folder in VS Code

```bash
code .
```

### List installed VS Code package

```bash
apt policy code
```

### Remove the Antigravity menu launcher

```bash
rm ~/.local/share/applications/antigravity.desktop
update-desktop-database ~/.local/share/applications
```

### Remove the manually extracted Antigravity application

Only run this if you intend to uninstall it:

```bash
rm -rf ~/Applications/Antigravity
```

This deletes the extracted application directory. It does not necessarily remove user settings or data stored elsewhere in your home directory.

---

## 9. Troubleshooting

### APT cannot locate a package

Package names vary across Linux Mint releases because Mint is based on different Ubuntu versions. Check the available package:

```bash
apt search PACKAGE_NAME
```

Check the Linux Mint and Ubuntu base information:

```bash
cat /etc/os-release
```

### Antigravity does not launch

Run it from Terminal to see diagnostic output:

```bash
~/Applications/Antigravity/Antigravity-x64/antigravity
```

Check missing linked libraries:

```bash
ldd ~/Applications/Antigravity/Antigravity-x64/antigravity \
  | grep "not found"
```

Install only the specific missing library after identifying its corresponding package for your Linux Mint release.

### Launcher does not appear

Check that the desktop entry exists:

```bash
ls -l ~/.local/share/applications/antigravity.desktop
```

Refresh the database:

```bash
update-desktop-database ~/.local/share/applications
```

### Antigravity archive has a different filename

List downloaded TAR.GZ archives:

```bash
ls -lh ~/Downloads/*.tar.gz
```

Use the exact filename in the `tar -xzf` command.

---

## 10. Official resources

- [Visual Studio Code — Official download](https://code.visualstudio.com/download)
- [Visual Studio Code — Linux installation](https://code.visualstudio.com/docs/setup/linux)
- [Google Antigravity — Official website](https://antigravity.google/)
- [Google Antigravity — Documentation](https://antigravity.google/docs/)

---

## Installation summary

| Application | Installation method | Update method |
|---|---|---|
| Visual Studio Code | Official `.deb` package or Microsoft APT repository | APT / Linux Mint Update Manager when repository is configured |
| Google Antigravity | Official Linux `.tar.gz` archive | Follow Google's instructions for the downloaded release; replace/update the extracted build as directed |

**Note:** The Antigravity extraction, executable path, and observed folder structure in this README reflect the archive used in this walkthrough. Always verify the contents of a newly downloaded release before reusing the commands.
