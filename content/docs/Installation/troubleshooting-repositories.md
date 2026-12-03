---
title: "Troubleshooting Repositories"
date: 2026-01-21
author: "Ilia Ross"
weight: 2021000
---
### Restoring updates after an OS upgrade

If an OS upgrade disabled the Virtualmin repository, re-enable it once you confirm it supports your new OS release. Running repository setup on a legacy server switches the stable repository from `software.virtualmin.com` to `download.virtualmin.com`.

On Debian and Ubuntu, the Virtualmin 7 installer saved the repository in `/etc/apt/sources.list.d/virtualmin.list`. If the `deb` line for `software.virtualmin.com` starts with `#`, remove the leading `#` and run `sudo apt-get update`.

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

Starting with Virtualmin 8, Webmin packages from the Virtualmin repositories are modular. A new Virtualmin system gets the Webmin core modules by default, and additional Webmin modules can be installed only when you need them.

{{< alert primary exclamation "" "For new manual and automated installs, treat [download.virtualmin.com](https://download.virtualmin.com) as the production repository. The development repository at [download.webmin.dev](https://download.webmin.dev) uses the same modular Webmin layout, but is for testing new builds before they reach production." >}}

If an older Virtualmin system is still using the [software.virtualmin.com](https://software.virtualmin.com) repository, running the repository setup command above, or `virtualmin configure-repos`, automatically switches it to [download.virtualmin.com](https://download.virtualmin.com). During that switch, Virtualmin keeps the Webmin modules the system was already using by installing the matching modular `webmin-*` packages for modules from the previous full Webmin install.

Older Webmin packages usually installed every standard Webmin module in one large package. That meant a Virtualmin server could have modules for services it would never run, such as Samba, Squid, LDAP, clustering tools, NFS, iSCSI, or other system-specific services.

New installs from the Virtualmin repositories install the Webmin core set instead. This includes the modules most Virtualmin systems need for normal hosting and server administration, such as users, groups, packages, cron, logs, filesystems, firewalls, SSH, Apache, Nginx, BIND, Postfix, Dovecot, ProFTPd, MySQL/MariaDB, quotas, Usermin, and the Webmin configuration modules.

Modules outside that core set are still available. They are just separate packages now, so they do not have to be present on every server. The module name is the Webmin module directory name, such as `samba`, `squid`, `ldap-server`, or `webalizer`. The package name is normally `webmin-` plus the module name, for example `webmin-squid`.

Package wildcards can be used to install a related group of modules. For example, to install all cluster modules, run the command for your operating system:

```bash
# Debian and derivatives
sudo apt install 'webmin-cluster-*'

# EL systems
sudo dnf install 'webmin-cluster-*'
```

Keeping optional modules separate means new installs are cleaner, with few, if any, unused modules in the Webmin menu. Servers install fewer files and fewer service-specific dependencies, updates can be smaller and more focused, and administrators can add only the modules that match the services they actually run.

{{< alert warning exclamation-triangle "" "If you intentionally want the older full Webmin package with all standard modules bundled together, the standard Webmin repository at [download.webmin.com](https://download.webmin.com) and the legacy Virtualmin repository at [software.virtualmin.com](https://software.virtualmin.com) still provide full Webmin builds. The production repository at [download.virtualmin.com](https://download.virtualmin.com) provides the modular core Webmin package instead." >}}
