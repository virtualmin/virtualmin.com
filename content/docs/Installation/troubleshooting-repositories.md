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

```text
sudo virtualmin configure-repos
```

If Virtualmin is not installed yet, or the `virtualmin` command is not available, use the repository setup script:

```text
curl -fsSL https://download.virtualmin.com/repository | sudo sh -s -- -s -B stable
```

The script configures the [Virtualmin production repository](https://download.virtualmin.com). Both methods work with Virtualmin GPL and Pro on all Grade A and some Grade B [operating systems](/docs/os-support/).

### Changes in Virtualmin 8

Updating to Virtualmin 8 keeps your current repository. For both GPL and Pro, the package changes below take effect when you switch to the Virtualmin 8 repository at `download.virtualmin.com`.

#### Webmin module packages

The legacy Virtualmin 7 repository bundled all standard Webmin modules in the `webmin` package. The new package includes the core modules for tasks such as managing users, Apache, and MySQL or MariaDB. Optional modules have their own packages. For example, install `webmin-squid` to manage a Squid proxy.

On Enterprise Linux, the Virtualmin 8 repository [changed the Webmin module package prefix from `wbm-` to `webmin-`](https://forum.virtualmin.com/t/postgre-settings-missing/136418/4) to match Debian and Ubuntu. For example, DNF replaces `wbm-virtualmin-awstats` with `webmin-virtualmin-awstats` on upgrade. Use the new names in scripts and install commands.

When `virtualmin configure-repos` detects the legacy repository, it automatically installs the available packages for optional Webmin modules that were enabled before the switch. On a new installation, add optional modules as you need them.

To install all Webmin cluster modules, run the command for your operating system.

```text
# Debian and derivatives
sudo apt install 'webmin-cluster-*'

# EL systems
sudo dnf install 'webmin-cluster-*'
```

The [Webmin development repository](https://download.webmin.dev) provides test builds of the modular packages. The [standard Webmin repository](https://download.webmin.com/download) and the [legacy Virtualmin repository](https://software.virtualmin.com) provide the full Webmin package with all standard modules.

#### Hosting packages

Ruby and PHP PEAR are now optional. New installations use GoAccess for web traffic reports. The AWStats plugin is still packaged for sites that use it.

After switching, APT may offer to remove packages that the old stack installed. Preview the list with `sudo apt-get -s autoremove`. If a site still uses a listed package, mark it as manually installed to keep it. For example, run `sudo apt-mark manual ruby` if the site needs `ruby`.

#### Legacy plugins

Before switching, check whether any of your domains use a plugin in the list below. If a backup depends on one, you may need to install it manually before restoring that domain. Some plugins have built-in replacements. Webmin and Usermin can email password reset links, and Virtualmin can schedule a domain to be disabled.

The Pro plugins for Podman, Support, and WP Workbench are still packaged. So is `webmin-virtualmin-git`, which hosts Git repositories for individual domains. You can use Git over SSH without the plugin. For new projects that need a central Git server, [use a Git hosting service such as Forgejo or GitHub](https://forum.virtualmin.com/t/the-plugin-domain-names-cannot-be-disabled-as-it-is-used-by-the-following-virtual-servers-2/132978/2).

{{< details-start "" "Packages omitted from the Virtualmin 8 repository" >}}

These module names link to their source on GitHub. In the legacy GPL and Pro repositories, Debian and Ubuntu packages had a `webmin-` prefix and Enterprise Linux packages had a `wbm-` prefix.

| Module | What it did and what to use today |
| --- | --- |
| [`ruby-gems`](https://github.com/virtualmin/ruby-gems) | Managed Ruby gems from Webmin. Ruby applications can still use the `gem` command. |
| [`virtualmin-dav`](https://github.com/virtualmin/virtualmin-dav) | Gave domain owners WebDAV access to files. For shared hosting, [use SFTP or Virtualmin's File Manager](https://forum.virtualmin.com/t/how-to-disable-dav-in-virutal-server-restored-to-virtualmin-7-2-1/117281/3). |
| [`virtualmin-disable`](https://github.com/virtualmin/virtualmin-disable) | Scheduled domain suspension. The built-in `virtualmin disable-domain` command accepts `--schedule` followed by the number of days. |
| [`virtualmin-google-analytics`](https://github.com/virtualmin/virtualmin-google-analytics) | Inserted tracking code into pages through Apache's `mod_perl`. Add the tracking code to the site or its templates. |
| [`virtualmin-iframe`](https://github.com/virtualmin/virtualmin-iframe) | Embedded a custom web page in the control panel. |
| [`virtualmin-init`](https://github.com/virtualmin/virtualmin-init) | Let domain owners manage startup services. Since Virtualmin 8.2, you can grant access to Webmin's [Systemd Services and Units module](https://webmin.com/docs/modules/systemd-services-and-units/#user-units-and-linger) in the domain owner's limits. Access is off by default and covers only the owner's user units, such as services and timers. |
| [`virtualmin-messageoftheday`](https://github.com/virtualmin/virtualmin-messageoftheday) | Displayed an administrator's message to users. |
| [`virtualmin-notes`](https://github.com/virtualmin/virtualmin-notes) | Let administrators leave notes on the dashboard. |
| [`virtualmin-oracle`](https://github.com/virtualmin/virtualmin-oracle) | Managed Oracle databases and users for domains. [Development ended with the plugin's sponsorship](https://forum.virtualmin.com/t/webmin-development-with-webmin-utilities/133139/9). |
| [`virtualmin-password-recovery`](https://github.com/virtualmin/virtualmin-password-recovery) | Sent password reset links. Webmin and Usermin can [send reset links directly](https://forum.virtualmin.com/t/webmin-virtualmin-password-recovery-replacement-fallout/137075) when password recovery is enabled and the account has a recovery email address. |
| [`virtualmin-signup`](https://github.com/virtualmin/virtualmin-signup) | Let visitors create their own mailboxes. Public signup can [let spammers create accounts on your mail server](https://forum.virtualmin.com/t/roundcube-register-plugin/45180/4). |
| [`virtualmin-slavedns`](https://github.com/virtualmin/virtualmin-slavedns) | Hosted secondary zones for domains whose primary DNS was elsewhere. For secondary copies of zones hosted by Virtualmin, see [secondary DNS setup](/docs/server-components/how-to-configure-secondary-dns/). |
| [`virtualmin-sqlite`](https://github.com/virtualmin/virtualmin-sqlite) | Managed SQLite databases for individual domains. To browse and edit SQLite files in Webmin, install `webmin-sqlite`. |
| [`virtualmin-vsftpd`](https://github.com/virtualmin/virtualmin-vsftpd) | Managed the vsftpd FTP server. Virtualmin uses ProFTPD for FTP by default. |

The legacy Enterprise Linux repository also shipped [`virtualmin-svn`](https://github.com/virtualmin/virtualmin-svn) for Subversion hosting. The plugin [receives only bug fixes](https://forum.virtualmin.com/t/subversion-plugin-missing-from-repository-on-ubuntu-20-04-or-higher/128314). Use Git for new repositories.

The website template collections `wbm-virtualmin-styles-openwebdesign` and `wbm-virtualmin-styles-oswd` are still in the [legacy RPM archive](https://software.virtualmin.com/vm/7/gpl/rpm/noarch/). The old [Virtualmin Framed Theme](https://github.com/virtualmin/virtual-server-theme) shipped as `wbt-virtual-server-theme`. Authentic Theme is the current default.

The new repository also drops the old copies of `libterm-spinner-color-perl` on Debian and Ubuntu, and `perl-Term-Spinner-Color` and `perl-Authen-OATH` on Enterprise Linux. The Jailkit module is still available as `webmin-jailkit`.

{{< details-end >}}

#### Installing a legacy plugin from GitHub

If you still need a legacy plugin, check that it works with your version of Virtualmin. To install Virtualmin Admin Notes, for example, download its source and create a Webmin module archive.

```text
git clone --depth 1 --branch v1.7 https://github.com/virtualmin/virtualmin-notes.git
git -C virtualmin-notes archive --format=tar.gz --prefix=virtualmin-notes/ HEAD > virtualmin-notes.wbm.gz
```

Install the archive using the command for your operating system.

```text
# Debian and Ubuntu
sudo /usr/share/webmin/install-module.pl virtualmin-notes.wbm.gz

# Enterprise Linux
sudo /usr/libexec/webmin/install-module.pl virtualmin-notes.wbm.gz
```

`install-module.pl` automatically sets the Perl path in the plugin's `.cgi` and `.pl` files. If you run a script directly from a Git checkout and its first line points to a missing `/usr/local/bin/perl`, use `command -v perl` to find Perl. On most Linux systems, the first line should be `#!/usr/bin/perl`.

Enable the plugin with `sudo virtualmin set-global-feature --enable-feature virtualmin-notes`. For another Virtualmin plugin, use its name and release tag. Install future updates manually.
