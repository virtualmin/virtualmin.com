---
title: "Package Repositories"
aliases:
  - /docs/installation/troubleshooting-repositories/
date: 2026-01-21
author: "Ilia Ross"
weight: 2021000
---
If updates stop arriving for Virtualmin, Webmin, or Usermin, check that the Virtualmin repository is enabled and that your package manager can reach it.

### Restoring updates after an OS upgrade

An OS upgrade can disable the repository. Re-enable it if it supports your new OS release. Running repository setup for the stable branch switches from the legacy Virtualmin 7 repository at `software.virtualmin.com` to `download.virtualmin.com`.

On Debian and Ubuntu, the Virtualmin 7 repository is configured in `/etc/apt/sources.list.d/virtualmin.list`. If the `deb` line for `software.virtualmin.com` starts with `#`, remove the leading `#` and run `sudo apt-get update`.

### Reconfiguring repositories

On Debian and Ubuntu, run `sudo apt update`, then `sudo apt upgrade`. On Enterprise Linux, run `sudo dnf upgrade`.

{{< alert warning exclamation-triangle "" "**Install all available updates from your existing repositories before switching!**" >}}

On an existing installation, run the following command. It keeps your configured branch and defaults to `stable` if none is set.

```text
sudo virtualmin configure-repos
```

If the `virtualmin` command is unavailable, use the setup script to configure the [stable repository](https://download.virtualmin.com).

```text
curl -fsSL https://download.virtualmin.com/repository | sudo sh -s -- -s -B stable
```

Both methods work on all Grade A and some Grade B [operating systems](/docs/os-support/). The setup script uses the existing Pro license if one is configured. Otherwise, the command above sets up GPL access.

### What’s in the new repository {#changes-in-virtualmin-8}

GPL and Pro installations keep their current repository during the upgrade. If you still use `software.virtualmin.com`, [switch to `download.virtualmin.com`](#reconfiguring-repositories) to keep receiving updates. We plan to stop updating the legacy repository when its [signing key](https://software.virtualmin.com/lib/RPM-GPG-KEY-virtualmin-7) expires on January 6, 2029.

The package changes below take effect after you switch.

#### Webmin module packages

The legacy Virtualmin 7 repository bundled all standard Webmin modules in the `webmin` package. The new package includes the core modules for tasks such as managing users, Apache, and MySQL or MariaDB. Optional modules have their own packages. For example, install `webmin-squid` to manage a Squid proxy.

On Enterprise Linux, Webmin module packages [now use the `webmin-` prefix in place of `wbm-`](https://forum.virtualmin.com/t/postgre-settings-missing/136418/4), matching Debian and Ubuntu. For example, DNF replaces `wbm-virtualmin-awstats` with `webmin-virtualmin-awstats` on upgrade. Use the new names in scripts and install commands.

When setup detects the legacy repository, it checks which optional modules Webmin recognizes as installed and automatically installs their packages from the new repository. On a new installation, add optional modules as you need them.

To install all Webmin cluster modules, run the command for your operating system.

```text
# Debian and Ubuntu
sudo apt install 'webmin-cluster-*'

# Enterprise Linux
sudo dnf install 'webmin-cluster-*'
```

The [Webmin development repository](https://download.webmin.dev) provides test builds of the modular packages. The [standard Webmin repository](https://download.webmin.com/download) and the [legacy Virtualmin 7 repository](https://software.virtualmin.com/vm/7/gpl/) provide the full Webmin package with all standard modules.

#### Hosting packages

Ruby and PHP PEAR are now optional. The default installation uses GoAccess for web traffic reports. The AWStats plugin is still available for sites that use it.

After switching, APT may offer to remove packages the old stack installed automatically. On Debian and Ubuntu, preview removals with `sudo apt-get -s autoremove`. If a site or service still needs a listed package, mark it as manually installed. For example, `sudo apt-mark manual ruby` keeps the `ruby` package.

#### Legacy plugins

Before switching, check whether any of your domains use a plugin listed below. If a backup depends on one, you may need to install it before restoring that domain. Some features are now built in, including password reset emails and scheduled domain suspension.

The Pro plugins for Podman, Support, and WP Workbench are still packaged. So is `webmin-virtualmin-git`, which hosts Git repositories for individual domains. You can use Git over SSH without the plugin. For new projects that need a central Git server, [use a Git hosting service such as Forgejo or GitHub](https://forum.virtualmin.com/t/the-plugin-domain-names-cannot-be-disabled-as-it-is-used-by-the-following-virtual-servers-2/132978/2).

{{< details-start "" "Packages omitted from the new repository" >}}

The table links to each module's source on GitHub. In the Virtualmin 7 GPL and Pro repositories, module package names started with `webmin-` on Debian and Ubuntu and `wbm-` on Enterprise Linux.

| Module | What it did and what to use today |
| --- | --- |
| [`ruby-gems`](https://github.com/virtualmin/ruby-gems) | Managed Ruby gems from Webmin. Ruby applications can still use the `gem` command. |
| [`virtualmin-dav`](https://github.com/virtualmin/virtualmin-dav) | Gave domain owners WebDAV access to files. For shared hosting, [use SFTP or Virtualmin's File Manager](https://forum.virtualmin.com/t/how-to-disable-dav-in-virutal-server-restored-to-virtualmin-7-2-1/117281/3). |
| [`virtualmin-disable`](https://github.com/virtualmin/virtualmin-disable) | Scheduled domain suspension. The built-in `virtualmin disable-domain` command accepts `--schedule` followed by the number of days. |
| [`virtualmin-google-analytics`](https://github.com/virtualmin/virtualmin-google-analytics) | Inserted tracking code into pages through Apache's `mod_perl`. Add the tracking code to the site or its templates. |
| [`virtualmin-iframe`](https://github.com/virtualmin/virtualmin-iframe) | Embedded a custom web page in the control panel. |
| [`virtualmin-init`](https://github.com/virtualmin/virtualmin-init) | Let domain owners manage startup services. In Virtualmin 8.2 and later, you can grant access to Webmin's [Systemd Services and Units module](https://webmin.com/docs/modules/systemd-services-and-units/#user-units-and-linger) in the domain owner's limits. Access is off by default and limited to that owner's systemd user units, such as services and timers. |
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

If you still need a legacy plugin, check that it works with your version of Virtualmin. This example builds a Webmin module archive from the Virtualmin Admin Notes release tag.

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

Enable Admin Notes with `sudo virtualmin set-global-feature --enable-feature virtualmin-notes`. Use the corresponding name and tag for other Virtualmin plugins. Install future updates manually.

`install-module.pl` sets the Perl path in the plugin's `.cgi` and `.pl` files automatically. If you run a script directly from a Git checkout and its first line points to a missing `/usr/local/bin/perl`, replace that path with the one shown by `command -v perl`, usually `/usr/bin/perl`.
