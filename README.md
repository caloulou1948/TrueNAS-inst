# TrueNAS-inst

Interactive OS-detection and setup script for TrueNAS environments.

## Quick Start (One-Line Installer)
Run the script directly without cloning:
```bash
bash <(curl -fsSL https://githubusercontent.com)
```

## Manual Installation
```bash
git clone https://github.com
cd TrueNAS-inst
./install
```

## Features
- **Automatic Hardware Detection:** Detects `x86_64` Linux/Ubuntu vs. `ARM64` Raspberry Pi systems automatically while allowing manual override.
- **Linux / Ubuntu (x86_64):** Downloads the latest TrueNAS Community Edition ISO or installs QEMU/KVM virtualization packages.
- **Raspberry Pi (ARM64):** Alerts users to x86_64 hardware requirements and offers an optional one-click OpenMediaVault setup.
