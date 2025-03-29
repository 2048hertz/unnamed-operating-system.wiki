# Welcome to the unnamed Operating System wiki!

# Unnamed Operating System Wiki

Welcome to the official wiki for **Unnamed Operating System** — a no-nonsense, terminal-first GNU/Linux distribution designed to be portable, lean, and powerful. This guide covers all core commands, tools, and system architecture for users and contributors.
Keep in mind, that this project is maintained by one person meaning the wiki might not be always up-to-date.

---

## Overview

Unnamed Operating System boots into a clean TTY interface and provides Bash-powered utilities that replace heavy graphical tools. Users can connect to Wi-Fi, launch fullscreen graphical apps, inspect system status, sandbox applications, and wipe sensitive data — all from the terminal.

---

## Getting Started

### Installing Dependencies

Use the built-in `deps` command to install everything needed for Unnamed Operating System to function properly:

```sh
deps all        # Installs all system tools and GUI support
deps gui        # GUI stack + driver selector
deps network    # Wi-Fi CLI tool dependencies
deps status     # System status tools
deps privacy    # Sandbox + secure deletion tools
```

During `deps gui`, you will be prompted to select your video driver:

- `intel` – for Intel graphics
- `amd` – for AMD graphics
- `nvidia` – for NVIDIA (open source)
- `vesa` – generic fallback (safe default)

---

## Core Commands

### `network` — Wi-Fi Connection Tool

```sh
network help
network menu
network connect <SSID> <PASSWORD>
network status
network disconnect
network doctor
```

Examples:

```sh
network menu
network connect MyWiFi hunter2
```

---

### `gui-run` — Fullscreen GUI App Launcher

```sh
gui-run <app>
```

Examples:

```sh
gui-run firefox
gui-run flatpak run com.discordapp.Discord
gui-run sandbox firefox
```

---

### `status` — System Info Tool

```sh
status
status doctor
```

Displays:

- Hostname, kernel, uptime
- IP address and interface
- RAM usage, disk usage
- CPU info and USB devices

---

### `sandbox` — Isolated App Execution

```sh
sandbox <app>
sandbox --strict <app>
```

Examples:

```sh
sandbox firefox
sandbox --strict flatpak run com.discordapp.Discord
```

> `--strict` runs the app in a temporary fake home. Nothing is saved.

---

### `wipe` — Secure File Deletion

```sh
wipe <file-or-dir>
```

Examples:

```sh
wipe ~/.bash_history
wipe ~/Downloads/secrets.zip
```

> Uses the `wipe` utility with confirmation prompts and safe path checks.

---

### `update` — System Update Manager

The update command checks for new releases of Unnamed Operating System from the official GitHub repository and executes the associated update.sh script (if available).

```update```           # Check for and install updates
```update --check```   # Verify required dependencies only

---

## Philosophy

- **Terminal-first** — GUI only when explicitly requested
- **Minimalist** — No bloat, only what you install
- **Transparent** — All tools are Bash scripts
- **Portable** — Designed to run from a USB stick

---

## License

Unnamed Operating System is open source. Scripts are written by **Ayaan Eusufzai** and released under the **GNU General Public License, version 2** unless otherwise noted.

---

For bugs, suggestions, or contributions, open an issue or PR on the official GitHub repo.

— Ayaan Eusufzai


