---
title: "Configuring Multiple PHP Versions"
date: 2026-02-22
author: "Ilia Ross"
weight: 2332200
---

Virtualmin allows the selection of different PHP versions and execution modes for each domain. The recommended execution mode is FPM, but CGI/FCGId is also available, enabling per-directory PHP version settings.

### Installing additional PHP versions

#### On RHEL, Alma, Rocky, Oracle, CentOS Stream and Fedora Linux

1. **Install Remi repository**
   ```text
   . /etc/os-release && repo_dir=$([ "$ID" = "fedora" ] && echo "fedora" || echo "enterprise") && sudo dnf -y install "https://rpms.remirepo.net/$repo_dir/remi-release-$(rpm -E %$ID).rpm" && sudo dnf clean all
   ```
2. **Install PHP packages**
   ```text
   sudo dnf install php81-php-{cli,fpm,pdo,gd,mbstring,mysqlnd,opcache,curl,xml,zip}
   ```
   - Replace `php81` with the desired PHP version, e.g., `php83`.
   - Check available PHP versions and extensions in the [Remi Repository](https://rpms.remirepo.net/) or use `dnf search php`.

#### On Debian and Ubuntu

The [Sury PHP repository](https://sury.org/#php-packages) provides additional PHP versions for Debian and Ubuntu. Ubuntu support covers LTS releases during their standard support period. If your system already uses `packages.sury.org/php`, skip the repository setup. If it uses `ppa:ondrej/php`, follow the [migration instructions below](#migrating-from-the-ubuntu-php-ppa).

1. **Enable the Sury PHP repository**

   These commands follow the [upstream setup instructions](https://packages.sury.org/php/README.txt):

   ```sh
   sudo apt-get update
   sudo apt-get -y install lsb-release ca-certificates curl
   sudo curl -fsSLo /tmp/debsuryorg-archive-keyring.deb https://packages.sury.org/debsuryorg-archive-keyring.deb
   sudo dpkg -i /tmp/debsuryorg-archive-keyring.deb
   sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/debsuryorg-archive-keyring.gpg] https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list'
   sudo apt-get update
   ```

2. **Install PHP packages**

   ```sh
   sudo apt-get install php8.3-{cgi,cli,fpm,pdo,gd,mbstring,mysqlnd,opcache,curl,xml,zip}
   ```

   Replace `php8.3` with the desired version. Check available versions and extensions with `apt-cache search --names-only '^php'`.

#### Migrating from the Ubuntu PHP PPA

The [Ondrej PHP PPA](https://launchpad.net/~ondrej/+archive/ubuntu/php) is frozen and no longer receives updates, including security fixes. Existing users on Ubuntu 22.04 and 24.04 should migrate to `packages.sury.org/php`:

```sh
sudo apt update
sudo apt install debsuryorg-repository-php
sudo add-apt-repository --remove ppa:ondrej/php
sudo apt update
```

If the first update asks you to accept the PPA's label change to `PPA for PHP (deprecated)`, accept it. If APT instead stops with a label-change error, run `sudo apt update --allow-releaseinfo-change-label`, then continue.

Install `debsuryorg-repository-php` before removing the PPA. It enables the new repository. This migration does not remove or downgrade PHP packages or change Virtualmin's per-domain PHP selections. Future package updates come from the new repository.

Afterward, check `apt-cache policy php8.3-fpm`, replacing `8.3` with each installed PHP version, to confirm the new repository provides its updates. If you use APT pinning or custom unattended-upgrades rules, update any rules tied to the old PPA's origin. Those rules do not automatically follow the repository change.

Ubuntu 26.04 uses the new repository setup above. Debian systems already using `packages.sury.org/php` need no migration.

### Installing additional PHP extensions
In order to add additional PHP extensions, for all PHP versions installed on the system, use the following command:

#### Debian and derivatives

```text
for php in $(ls /etc/php); do sudo apt-get install -y "php$php-"{curl,intl}; done
```

#### EL systems

```text
for php in $(scl list-collections 2>/dev/null | grep 'php' | sed 's/$/-php/') php; do for ext in curl intl; do sudo dnf -y install "${php}-${ext}"; done; done
```

A command above will install the `curl` and `intl` extensions for all PHP versions installed on the system. You can replace the names of the extensions with the ones you need to have installed.

### Configuring default PHP version

After installing another PHP version:

1. **Verify in Virtualmin**: Log in, go to **System Settings ⇾ Re-Check Configuration**. Among other information, you should see available PHP versions and execution modes.
2. **Set default PHP version**: Configure the default version for new virtual servers in **System Settings ⇾ Server Templates ⇾ PHP Options** page. For specific virtual server, set the PHP version in **Web Configuration ⇾ PHP Options** page.

    [![](/images/docs/screenshots/light/php-options.png "PHP Options Screenshot")](/images/docs/screenshots/light/php-options.png)
