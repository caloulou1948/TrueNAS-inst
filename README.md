# TrueNAS-inst

[![ShellCheck Lint](https://github.com)](https://github.com)
[![License: MIT](https://shields.io)](LICENSE)

Interactive and automated OS-detection, verification, USB flashing, and deployment script for TrueNAS and home NAS environments.

## Quick Start (One-Line Installer)

    bash <(curl -fsSL https://githubusercontent.com)

## Manual Installation

    git clone https://github.com/caloulou1948/TrueNAS-inst.git
    cd TrueNAS-inst
    ./install

## Non-Interactive CLI Flags
* `--auto` — Auto-detect hardware and run default setup path
* `--os <linux|pi>` — Force target platform (`linux` or `pi`)
* `--download-only` — Download and SHA256-verify the latest TrueNAS ISO
* `--flash` — Download ISO and launch interactive USB `dd` flasher
* `--vm` — Install KVM/QEMU and spin up a TrueNAS VM
* `--help` — Show CLI usage options
