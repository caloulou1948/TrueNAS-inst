# TrueNAS-inst

[![ShellCheck & Dry-Run CI](https://github.com/caloulou1948/TrueNAS-inst/actions/workflows/lint.yml/badge.svg)](https://github.com/caloulou1948/TrueNAS-inst/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Interactive and automated OS-detection, verification, USB flashing, and deployment script for TrueNAS and home NAS environments.

## Quick Start (One-Line Installer)

    bash <(curl -fsSL https://raw.githubusercontent.com/caloulou1948/TrueNAS-inst/main/install)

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
* `--ram <MB>` — Override VM memory in MB (default: `8192`)
* `--cpus <count>` — Override VM vCPU count (default: `2`)
* `--disk-size <size>` — Override VM storage pool disk size (default: `32G`)
* `--dry-run` — Simulate actions safely without downloading ISOs or modifying disks
* `--help` — Show CLI usage options
