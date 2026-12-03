---
title: "Troubleshooting Repositories"
date: 2026-01-21
author: "Ilia Ross"
weight: 2021000
---
If updates stop arriving for Virtualmin, Webmin, or Usermin, check that the Virtualmin repository is enabled and that your package manager can reach it.

### Restoring updates after an OS upgrade

An OS upgrade can disable the repository. Re-enable it if it supports your new OS release. Running repository setup for the stable branch switches from the legacy Virtualmin 7 repository at `software.virtualmin.com` to `download.virtualmin.com`.

On Debian and Ubuntu, the Virtualmin 7 repository is configured in `/etc/apt/sources.list.d/virtualmin.list`. If the `deb` line for `software.virtualmin.com` starts with `#`, remove the leading `#` and run `sudo apt-get update`.

### Reconfiguring Virtualmin repositories

**Install all available updates from your existing repositories before switching.** On Debian and Ubuntu, run `sudo apt update`, then `sudo apt upgrade`. On Enterprise Linux, run `sudo dnf upgrade`.

Use the Virtualmin command on an existing installation.

```bash
sudo virtualmin configure-repos
```

If Virtualmin is not installed yet, or the `virtualmin` command is not available, use the repository setup script:

```bash
curl -fsSL https://download.virtualmin.com/repository | sudo sh -s -- -s -B stable
```

The script configures the [Virtualmin production repository](https://download.virtualmin.com). Both methods work with Virtualmin GPL and Pro on all Grade A and some Grade B [operating systems](/docs/os-support/).

Before removing unused packages on Debian or Ubuntu, run `sudo apt-get -s autoremove` to see what APT would remove. Keep any packages your server still uses.

### Webmin module packages

The legacy Virtualmin repository bundled all standard Webmin modules in one package. Starting with Virtualmin 8, the `webmin` package from the Virtualmin repository contains the core modules for common tasks such as managing user accounts, Apache, and MySQL/MariaDB.

On a new installation, add optional modules as you need them. For example, install `webmin-squid` to manage a Squid proxy through Webmin. When repository setup detects the legacy Virtualmin repository, it automatically installs the matching `webmin-*` packages for previously enabled optional modules.

To install all Webmin cluster modules, run the command for your operating system.

```bash
# Debian and derivatives
sudo apt install 'webmin-cluster-*'

# EL systems
sudo dnf install 'webmin-cluster-*'
```

The [Webmin development repository](https://download.webmin.dev) provides test builds of the modular packages. The [standard Webmin repository](https://download.webmin.com) and the [legacy Virtualmin repository](https://software.virtualmin.com) provide the full Webmin package with all standard modules.
