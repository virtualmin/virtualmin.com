---
title: "Podman"
author: "Ilia Ross"
date: "2026-08-31"
weight: 2511100
edition: "pro"
---

Podman is a Virtualmin plugin for deploying and managing containerized
applications, containers, and pods per virtual server. It combines Podman's
daemonless container runtime with Virtualmin's domain ownership, permissions,
reverse proxy configuration, audit logging, and command-line API.

Use an **Application Recipe** to deploy a complete supported application with
minimal configuration, or create standalone containers and multi-container
pods manually. The same operations are available through the `virtualmin`
command and authenticated remote API.

## What the plugin manages

The plugin adds domain-aware management for:

- **Application Recipes** — deploy one of many curated applications with its
  containers, private database or cache services, persistent storage,
  generated secrets, and web, loopback, or direct-service connectivity
- **Containers** — create, edit, reinstall, start, stop, restart, delete,
  inspect, view logs, and open an interactive terminal when supported
- **Pods** — create, clone, start, stop, delete, inspect, add member containers,
  and view combined logs when supported by Podman
- **Docker Compose** — import a project once or adopt its existing Podman containers
- **Image updates** — check for new versions and update running containers
  individually or in bulk
- **Images** — search registries, inspect image metadata, pull images, list
  downloaded images, and remove images or individual tags
- **Networks** — list, create, and remove Podman networks in a selected runtime
  context
- **Reverse proxies** — publish a container or pod below a virtual server's
  website without configuring the web server manually
- **Automation** — use the `virtualmin` CLI locally or the authorized command
  subset through `remote.cgi`

Virtualmin stores the configuration of module-managed containers and pods.
Runtime discovery enriches those records with current state, IDs, health,
uptime, networks, and resource usage. Recipe deployments use the same editable
container and pod records as manually created resources.

## Installation

The plugin is distributed through the standard Virtualmin Pro repositories.
Repository access is configured automatically on licensed Virtualmin Pro
systems.

### Debian and derivatives

```text
apt update
apt install webmin-virtualmin-podman podman skopeo
```

### Enterprise Linux systems

```text
dnf install webmin-virtualmin-podman podman skopeo
```

`podman` is required. Install `skopeo` for image update checks, remote image
inspection, architecture checks, and image-derived defaults. Compose imports
also require the Perl module `YAML::PP` 0.026 or later, available as
`libyaml-pp-perl` on Debian and Ubuntu or `perl-YAML-PP` on Enterprise Linux.

{{< alert primary exclamation-triangle "" "The Virtualmin Podman plugin is only available to [Virtualmin Pro](https://www.virtualmin.com/shop/) subscribers." >}}

### Enable the plugin

Installing the package does not automatically enable containers for every
virtual server:

1. Open **System Settings ⇾ Features and Plugins**.
2. Enable the **Podman containers** plugin globally.
3. Edit each virtual server that should use containers.
4. Enable the **Podman containers** feature for that virtual server.

The feature can also be selected when creating a new virtual server after the
plugin has been enabled globally.

## Accessing the plugin

After installation and global enablement:

- **Container Apps Manager** appears in the main Virtualmin navigation for
  cross-domain administration.
- **Manage Container Apps** appears inside each virtual server where the feature
  is enabled.
- The per-domain page shows **Available Recipes** when no recipe is installed,
  or **Installed Recipe** when one is deployed, alongside **Containers** and
  **Pods**. The Containers and Pods tabs appear only when their respective
  direct-access policies permit them. Recipes remain available independently
  and can create their required containers and pods without exposing those
  lower-level management interfaces.
- **Manage Downloaded Images** is available to the master administrator from
  the global area.

Domain owners and resellers see the plugin only when access is enabled in
module configuration and their Virtualmin ACL permits the target domain.
Direct container and pod management have separate policies; each can be
master-only, available to all permitted users, or disabled.

## Runtime modes

Every managed container and pod belongs to one of two Podman runtime contexts.
The mode affects runtime ownership, image and network visibility, cgroup
capabilities, and which advanced options are available.

| Display name | CLI value | Host-side Podman process | Container user model |
|---|---|---|---|
| Image user | `rootless` | Runs as the virtual server's Unix owner | Keeps the image's configured user model |
| Domain user | `rootful` | Runs through the host-global rootful runtime | Runs as the virtual server UID and GID |

**Image user (`rootless`)** is the default and recommended mode for most
applications. It keeps Podman's storage and runtime operations in the virtual
server owner's Unix account.

**Domain user (`rootful`)** uses the host-global runtime but constrains the
container process to the virtual server UID and GID. It is useful when an
application must write files using the same host identity as the domain or
needs host features unavailable to the rootless runtime.

{{< alert primary note "Runtime stores" "Rootful images and networks are host-global. Rootless images and networks belong to a Unix user, not directly to a Virtualmin domain, so several subservers using the same Unix owner can share the same rootless store." >}}

The master administrator controls whether the runtime mode is:

- Selectable on create forms
- Shown as a fixed informational value
- Hidden while the configured default is applied

Existing objects keep their saved runtime mode even if the module default
later changes. A container cannot be moved into or out of a pod by editing it;
create a replacement in the required runtime context.

### Moving a virtual server to another Unix owner

Virtualmin warns you before moving a virtual server with containers or pods.
It cannot transfer them automatically to the new Unix owner. The application
may lose access to its containers or data after the move. Back up the data
and plan how to recreate the deployment under the new owner before proceeding.

### Rootless preparation

Before running rootless Podman, the plugin prepares the virtual server owner by
ensuring:

- A persistent systemd user manager is enabled on systemd hosts
- The user's runtime directory exists with the correct ownership
- Subordinate UID and GID ranges exist in `/etc/subuid` and `/etc/subgid`
- `podman system migrate` runs when newly allocated subordinate IDs require it

If this setup fails, the operation stops and reports the preparation error. It
does not fall back to running the requested rootless operation as root.

## Getting started

For a supported application, the simplest deployment path is:

1. Confirm that the virtual server has the **Podman containers** feature.
2. Open **Manage Container Apps** for that virtual server.
3. Select an application on the **Available Recipes** tab.
4. Review its deployment name, database choice, initial login, and application
   details.
5. Deploy the recipe and use the application URL or connection address shown
   on completion.

The recipe selects a known-compatible runtime mode and creates the necessary
Podman networking and, for public web applications, reverse proxy configuration
automatically.

For an application that is not in the catalog, open **Containers** and choose
**Install New Container**, or create a pod first when several containers need
shared networking and lifecycle. Review the suggested ports, mounts,
environment, health check, runtime mode, and proxy settings before creating
the resource.

### Recipe, container, or pod?

- Use an **Application Recipe** when the application is in the catalog and its
  predefined web or service exposure fits the intended deployment.
- Use a **standalone container** when one image can operate independently with
  its own ports, mounts, restart policy, and proxy path.
- Use a **pod** when multiple containers should share a network namespace,
  published ports, bind mounts, or grouped lifecycle.

Published ports and proxy settings belong to the pod when a container is a pod
member. Member containers retain their own image, command, environment, and
container-specific mounts.

## Application Recipes

Application recipes are curated, tested definitions for deploying complete
self-hosted applications. A recipe can create a standalone container or a pod
containing the application, database, cache, worker, and scheduler services it
needs. Virtualmin also creates persistent storage, generates internal secrets,
and publishes the application using the connection mode declared by the
selected recipe variant.

Recipe connection modes are:

- **Public web access** — allocates a port on `127.0.0.1` and publishes the
  application through the virtual server's root reverse proxy, using HTTPS
  when its SSL website is enabled
- **Local host only** — allocates a port on `127.0.0.1` without creating a
  reverse proxy, for software that should be reached only from the host
- **Direct access** — publishes declared TCP or UDP service ports on the host
  and reports the virtual server's domain as the connection address; these
  master-only recipes may require host and upstream firewall changes

Public web recipes reserve `/` as the virtual server's reverse proxy path. The
completion URL can include an application-specific landing path such as
`/login`, but the proxy owns the complete domain root. Create a dedicated
virtual server or subdomain for each public web recipe. A public web recipe
cannot be deployed while `/` is already used by another reverse proxy.

{{< alert primary note "Recipe databases" "Recipe database choices use either application-managed storage or a database container; they do not depend on MariaDB or PostgreSQL being installed on the Virtualmin host. The phpMyAdmin recipe is the exception: it connects to a separately managed MySQL or MariaDB server and defaults to <tt>host.containers.internal</tt>." >}}

### Installing a recipe

1. Create or select the virtual server that will host the application.
2. Open **Manage Container Apps ⇾ Available Recipes**.
3. Select an application from **Available Recipes** and choose **Configure
   Selected Application**.
4. Review the deployment name. This name identifies its pod or containers and
   storage directory.
5. Select a database variant when the application supports more than one.
6. Set the initial username and password when the upstream image supports
   unattended account creation. A secure password is generated by default;
   some applications require a fixed username.
7. Expand **Application details** to review container images, persistent
   storage, connection mode, and the automatically selected runtime mode.
8. Deploy the application and wait for all readiness checks to complete.

Before changing runtime state, the plugin checks the domain, runtime and pod
requirements, connection-specific proxy or port availability, deployment-name
and storage collisions, and any disk, quota, or memory minimum declared by the
recipe. For public web access, it also checks website support and, by default,
prevents a recipe from replacing a Virtualmin web app already installed at the
website root. It then creates dependencies in order, waits for database and
cache services, starts the application, checks its published endpoint,
completes any one-time initialization, and starts deferred worker or scheduler
services before applying the reverse proxy when required.

The completion page displays the application URL or connection address,
initial credentials when available, runtime resource names, and persistent-data
path. Save generated credentials immediately. When File Manager is installed
and authorized, the storage path links directly to that directory.

If deployment fails, Virtualmin reports the failing step and rolls back the
new containers, pod, proxy configuration, and newly created storage.
Downloaded images remain cached for later use. Any incomplete rollback is
reported explicitly instead of being presented as a clean deployment.

### Included applications

The current catalog includes the recipes listed below. The recipe ID is the
stable value accepted by `--recipe` in the command-line and remote APIs.

{{< details-start "post-indent-details details-no-marker details-margin-bottom details-small-inner" "<i class='wm wm-script'></i>&nbsp;&nbsp;List of installable application recipes" open >}}
{{% include file="/data/docs/list-of-installable-podman-recipes.md" %}}
{{< details-end >}}

### Managing an installed recipe

An installed recipe shows the application address, status, deployment name,
database or application stack, initial username when available, storage path,
[disk usage](#disk-usage), runtime mode, pod, containers, and creation time.

When Virtualmin can identify the installed app version, it shows that
version alongside any newer version in the recipe catalog. An arrow points
to the newer version. Updating the catalog leaves installed containers
unchanged. Check [image updates](#updating-container-images) to see which
upgrades you can install.

You can stop and restart the whole deployment without losing its settings
or data. Deleting a recipe removes its pod or containers and any reverse
proxy. By default, deletion also removes persistent application data.
Clear the data deletion checkbox to keep the files and databases.

Downloaded images are retained after deletion because the runtime cache can be
shared with other deployments. Use **Manage Downloaded Images** separately if
an unused image should also be removed.

Recipe-created pods and containers remain visible on the normal **Pods** and
**Containers** tabs. They can be inspected, edited, reinstalled, cloned, and
troubleshot like manually created resources, except that terminal actions are
hidden when a recipe image does not provide an interactive shell. Use **Delete
Installed Recipe** for complete application removal. Deleting resources
manually can intentionally leave persistent data behind; deleting a recipe pod
offers a separate application-data checkbox, selected by default.

Retained data reserves its deployment name. When redeploying that name,
Virtualmin requires explicit confirmation before permanently deleting the old
data and creating a clean application. It does not silently attach a new set
of generated secrets to an old data directory.

### Local recipes and overrides

See [Creating Application Recipes](/docs/development/creating-application-recipes/)
for a small example, an option reference, and steps to install, test, and remove
your own recipe.

Packaged definitions are individual JSON files in the module's `recipes/`
directory. A system administrator can add new recipes or replace a packaged
definition by placing a file in:

```text
/etc/webmin/virtualmin-podman/recipes/
```

The filename must match the recipe ID, such as `my-application.json`. A local
file with an existing ID replaces the packaged definition; a new ID appends a
catalog entry.

Recipe definitions are trusted administrative configuration and can declare
container commands, environment, images, ports, mounts, connection mode,
terminal availability, initialization steps, and generated secrets. The plugin
therefore accepts only real JSON files in a real directory owned by the Webmin
process user, rejects symbolic links and group- or world-writable paths, limits
each file to 1 MiB, and validates the supported schema before loading it.
Invalid entries are ignored and reported in the Webmin error log without
preventing valid recipes from loading.

## Importing a Docker Compose project

Import a Compose project to manage its services as individual containers in
Virtualmin. This is a one-time import. Later edits to the Compose file have
no effect on the imported containers.

1. Upload the Compose YAML file and, if needed, the project's `.env` file.
   Set the base directory for relative host paths.
2. To adopt existing Podman containers, use the original project name and
   enable adoption. Virtualmin matches the project and service labels and
   registers matching containers without restarting them.
3. Review the preview before importing. Check the images, published ports,
   host paths, named volumes, networks, and startup order. Virtualmin reuses
   existing named volumes and networks, so check which data each service
   will use.

Each service's `pull_policy` overrides the import default. With `always`,
Virtualmin pulls the image before creating the container. With `never`, the
image must already exist in the selected runtime. With `missing` or
`if_not_present`, Virtualmin pulls missing images and refreshes `latest` and
untagged images unless pinned by digest.

When a service declares a `service_healthy` dependency, Virtualmin waits up
to 120 seconds for that dependency to pass its health check before starting
the new service. A missing or failed check stops the import. Virtualmin
removes newly created containers and leaves adopted containers running as
they were.

## Managing containers

### Creating a container

The create form begins with the required image and name, then exposes optional
panels selected by the administrator.

#### Image and identity

- Search the configured registry or enter a complete reference such as
  `docker.io/library/wordpress:latest`.
- Give the container a unique, stable name and optional description.
- Choose an existing pod only when the pod and new container use the same
  runtime mode.
- Decide whether the image should be pulled before each installation.

The module checks the host architecture and can display registry metadata such
as description, publisher, stars, pull count, update time, size, digest, and
supported platforms.

#### Ports and reverse proxy

Port mappings support TCP and UDP in `[host:]container[/protocol]` form. When
the host port is omitted, the plugin allocates an available port beginning at
the configured base port.

Reverse proxying requires:

- A website-enabled virtual server
- At least one published TCP port
- A proxy path that does not conflict with another module-managed or
  Virtualmin proxy path

When several TCP ports are published, select the container port or mapping
index that should receive proxied traffic. The module can preserve or replace
the original HTTP `Host` header according to its global configuration.

{{< alert primary note "Pod ports" "For a container created inside a pod, configure published ports and the reverse proxy on the pod. Pod member containers do not publish their own host ports." >}}

#### Volumes and environment

Bind mounts map a host source path to a container destination with `rw` or `ro`
mode. Environment variables use `KEY=VALUE` form.

For delegated users, host mount sources are restricted to the virtual server's
home directory. Sensitive system paths remain blocked unless the master
administrator explicitly enables the corresponding advanced override.

Environment values are saved so a container can be recreated. List and audit
output masks environment values by default; disclose them only when required
and authorized.

#### Lifecycle and health checks

Container lifecycle controls include:

- Restart policy and maximum retries for `on-failure`
- Stop timeout and stop signal
- Pull-before-install policy
- Command and entrypoint overrides for master administrators

Virtualmin preserves the selected restart policy even when the installed
Podman release needs a compatible runtime fallback for reliable startup after
reboot. If Podman cannot update a restart policy in place, saving that change
recreates the container from its saved configuration.

Health checks can define:

- Command
- Interval
- Timeout
- Start period
- Retry count
- Action when the container becomes unhealthy

#### Resource limits

Where supported by the selected mode and host, containers can use:

- Memory limit, swap, and reservation
- CPU shares, CPU count, and CPU or NUMA node pinning
- PID and shared-memory limits
- Block I/O weight
- Per-device bandwidth and IOPS throttling
- Ulimits
- The virtual server owner's systemd user slice as the cgroup parent

The form reports the capabilities available for the selected runtime mode.
Rootless controls depend on cgroup controllers delegated to the domain owner's
user service. Unsupported limits are rejected rather than silently ignored.

Explicit standalone-container limits do not apply to a container created as a
pod member; configure shared limits on the pod instead.

#### Security and host access

Advanced controls include extra Linux capabilities, privileged mode,
`no-new-privileges`, read-only root filesystem, and host network, PID, or IPC
namespace access.

The master administrator can also allow mounts outside the domain home or
otherwise sensitive mount paths. Extra `podman run` flags are validated so
they cannot replace flags managed by the module.

These host-level and passthrough controls are not available to delegated
domain owners through the remote API.

### Editing and reinstalling

The edit page combines saved configuration with current runtime information.
Depending on the change, saving either updates metadata or recreates the
runtime container so its effective configuration remains synchronized with
Virtualmin.

Use **Reinstall** to force recreation from the saved settings. Reinstallation
can retain the saved image-pull policy or explicitly pull or skip pulling the
image.

The CLI `modify-container` command overlays only the supplied scalar settings.
Repeatable collections—including ports, volumes, environment variables,
capabilities, device limits, ulimits, and extra flags—are replaced as complete
collections when supplied. Re-specify every entry to retain, or use the
matching `--clear-*` option to remove the collection.

### Status, logs, console, and inspection

Container pages can show:

- Saved name, description, image, runtime mode, and proxy URL
- Runtime name and ID, status, health, creation time, and uptime
- Published ports, mounts, networks, and restart policy
- CPU, memory, and [disk usage](#disk-usage)
- Inspect summary, labels, command, environment, and raw inspect JSON

The **Version** column shows the installed container version, or the version
series if the exact release is unknown. An arrow points to an available
update. If you have permission to update images, the version links to the
update details. Pod names link to their details when you have pod access.

Logs can be read from the list or detail page. The configured default tail can
be overridden from the CLI up to 10,000 lines.

The browser terminal requires Webmin's `xterm` module, a running container, and
an image that provides an interactive shell. A recipe can mark terminal access
as unsupported; its container list then shows **Not supported** instead of a
console action. CLI `exec-container` can execute one command for automation or
open an interactive `/bin/sh` session when attached to a terminal.

### Disk usage

Disk usage combines persistent data and files written inside containers.
The bar for an installed recipe shows how much space each uses.

- **Data** includes writable local volumes and writable files and directories
  mounted from the virtual server's home directory.
- **Containers** shows the space used by files written directly to each
  container's filesystem outside mounted storage.

Shared data is counted only once per recipe, so the recipe total can be
lower than the sum of the container totals. Images are excluded because
several containers can share them. The question mark beside a list total
shows the breakdown and the image size when available. A dash means no
measurement is available.

### Bulk operations

The web interface supports bulk start, stop, delete, and
[image updates](#updating-container-images). CLI
lifecycle commands accept repeated `--container` options or `--all` for the
selected domain. `reinstall-container` also supports repeated selectors and
`--all`.

Deletion removes the runtime container, saved module record, and associated
reverse proxy mapping. Downloaded images and data in mounted host directories
are kept.

## Managing pods

Pods group containers around shared networking and lifecycle. A pod can own
published ports, a reverse proxy path, common bind mounts, namespace sharing,
and pod-level limits.

### Creating a pod

The basic pod definition includes:

- Name and description
- Runtime mode
- Shared port mappings
- Optional reverse proxy path and target port
- Shared host bind mounts

Advanced options include:

- Infra container and user namespace mode
- Shared network, IPC, UTS, PID, and cgroup namespaces
- Restart policy, exit policy, stop timeout, and replace behavior
- CPU, memory, and shared-memory limits
- User-slice cgroup-parent policy
- SELinux relabel mode and ownership shifting for pod bind mounts
- Validated extra `podman pod create` flags for master administrators

### Pod networking

Supported network modes are:

- **Bridge/default** — use the runtime's default network
- **Custom** — attach to a named Podman network
- **Host** — share the host network namespace; master-only
- **None** — create the pod without network connectivity

Depending on the selected network and host support, a pod can also specify:

- Static IPv4 or IPv6 address
- MAC address
- Network aliases
- DNS servers, search domains, and resolver options
- Extra hostname-to-address entries
- `no-hosts` and `no-resolv` behavior

Networks can be created and removed from the pod form without leaving the
workflow. Built-in networks such as `podman`, `bridge`, `host`, and `none`
cannot be deleted.

### Adding member containers

Create a container normally and select the target pod. The runtime modes must
match. The member container uses the pod's networking, published ports, and
proxy configuration, while retaining container-specific image, environment,
command, and mounts.

The pod details page lists each member container and its current status. Open
the linked container or use the **Containers** tab for its logs and terminal.
If your Podman version lacks `podman pod logs`, read each container's logs
separately.

### Lifecycle and cloning

Pods can be started, stopped, and deleted individually or in bulk. Deleting a
pod also removes its runtime member containers and reverse proxy mapping. When
a pod belongs to an application recipe, the confirmation page also offers to
delete its persistent application data. This option is selected by default;
clear it only when retaining the data for manual recovery.

If Podman removes the containers but leaves an empty pod after a cleanup
error, Virtualmin tries to remove that same pod again without forcing it.
If the retry succeeds, Virtualmin removes the saved record and completes
the requested cleanup. It still reports the original error.

Podman does not update an existing pod definition in place, so the plugin does
not provide an edit-in-place workflow. **Clone Pod** creates a new pre-filled
definition. You can change its name, ports, proxy path, mounts, networking,
namespaces, or limits before creation.

CLI `clone-pod` also accepts create-pod options as overrides. It generates a
new name when one is not supplied and reallocates published host ports to
avoid collisions with the source pod.

## Images and registries

### Registry search and metadata

The create form searches the configured registry after enough characters have
been entered. Search results are bounded by the module-configured limit and
cached briefly to avoid repeated registry requests.

Defaults can be assembled from:

- Local `podman image inspect`
- Remote `skopeo inspect --config`
- Bundled `presets.json`
- Optional custom presets

These sources can suggest ports, bind-mount targets, environment variables,
health checks, proxy settings, and image-specific notes. Suggestions remain
editable and are validated like manually entered values.

Custom presets are stored in:

```text
/etc/webmin/virtualmin-podman/presets.json
```

When custom preset mode is enabled, custom rules override matching bundled
rules. An empty or invalid custom file falls back to bundled presets.

### Downloaded images and runtime stores

Virtualmin lists downloaded images by repository, tag, and local image ID.
It also shows the digest, creation time, size, and how many containers use
each image.

The host shares one `rootful` store across domains. Each Unix user has a
separate `rootless` store. With `--domain`, the master administrator can use
`list-container-images` to list images in both stores. Use `--runtime-mode`
to limit the results to one store.

The `pull-container-image` and `delete-container-image` commands each use
one store. With `--domain`, they use the default runtime mode unless you
specify `--runtime-mode`. Without a domain, specify `--runtime-mode rootful`.

### Deleting images and tags

When you select an image for deletion in the web interface, Virtualmin
checks every visible store. For a tagged image, both the `repository:tag`
and the local image ID must match. If two stores have different versions
of `mariadb:11`, deleting one leaves the other intact.

Virtualmin deletes an untagged image only from stores where that image ID
has no tags. If deletion succeeds in one store and fails in another,
Virtualmin reports both outcomes.

To delete from just one store, use `delete-container-image`. Pass the
`repository:tag` or local image ID with `--image`. For an untagged image,
use its local image ID.

Removing one of several tags keeps the image and its containers, even with
`--force`. To delete an image in use, specify its ID or last tag with
`--force`. Podman first removes all containers in that store that use the
image, including those owned by other domains. Virtualmin removes the
matching saved container records.

## Updating container images

Virtualmin checks for updates every 12 hours by default. Checks use Skopeo
to read registry metadata without downloading image layers or installing
anything. You can change the interval or disable scheduled checks. Manual
checks remain available and may reuse results from the last minute.

Users with direct container access can update their images. By default,
users with access only to recipes can also update their own recipe containers
while the recipe remains in the catalog. The administrator can disable this
permission separately.

### Choosing an update

Check up to 100 containers at a time in the web interface. Virtualmin offers
minor and patch updates first. For apps with date-based releases, such as
BookStack, a patch for the current month takes priority over a new month.

You can install a major upgrade or a new dated release in bulk when the
current recipe allows the new tag and the databases in the pod meet its
requirements. Virtualmin checks again before installation. If a maintenance
update has appeared or Virtualmin cannot verify compatibility with the
recipe, it skips that upgrade.

For a recipe database, Virtualmin suggests a newer major version only when
it matches the database series specified by the recipe. A recipe that uses
MariaDB 11 continues to receive 11.x updates without prompting you to
upgrade to MariaDB 12.

For a known major upgrade of a standalone container or a recipe database,
update that container separately and specify the target image tag. Check
the publisher's upgrade instructions first. If Virtualmin cannot identify
either version, a moving tag such as `latest` can still cross a major version
boundary.

The Odoo, Pocket ID, Ruby, and Wiki.js recipes mark major upgrades for
manual migration. Virtualmin skips these upgrades when you update one
container with the default settings or several containers together.
Maintenance updates remain available. Follow the publisher's migration
instructions before selecting a specific tag. Changing the tag alone does
not migrate the application.

Back up persistent files and databases before updating. The container must
be running with image pulls enabled. Virtualmin updates one container at a
time. If an update fails, earlier updates remain in place. Restoring a
container cannot undo changes its new image made to mounted files or a
database. Apps installed in mounted storage may need their own updates.

### Switching language versions

When you switch language versions, apps installed from starter recipes in
Virtualmin Podman 2.5.0 or later prepare compatible dependencies at startup.

- **Django, FastAPI, and Flask** keep a separate environment for each Python
  minor version under `venv`.
- **Ruby** installs gems for the selected Ruby version under `bundle`.
- **Node.js** rebuilds native modules when the new runtime requires it.

Ordinary restarts reuse installed dependencies. Apps deployed before 2.5.0
keep their original startup commands when you update the plugin.

### Upgrading PostgreSQL to a new major version

Select the database container alone and specify a tag for the newer major
version. Virtualmin can migrate rootless recipe databases using Docker Hub's
`postgres` or `pgvector/pgvector` images with one writable bind mount at the
image's default data path. Custom data paths and database directories on a
separate mount inside the recipe's storage require manual migration.

1. **Prepare for downtime.** Back up the database and pause writes from
   external clients. Allow at least twice the size of the data directory in
   free space for the temporary copy and SQL export. A large export may
   need more.
2. **Run the upgrade.** Virtualmin stops the running workers, schedulers,
   and application in the same recipe pod, then stops PostgreSQL. It leaves
   caches, queues, and already stopped or paused containers alone. External
   tablespaces, replication slots, or subscriptions require manual migration.
3. **Verify the result.** Virtualmin exports the data from a copy and restores
   it into a new directory. The new database keeps the original host path.
   For example, after an upgrade from PostgreSQL 16 to 17, `database` holds
   version 17 and `database-16-tlpqlZfX` holds the old data. Verify the app
   and backup, and confirm that no container still uses the old directory
   before removing it.

Virtualmin preserves `pg_hba.conf` and `pg_ident.conf`. Reapply any required
settings from `postgresql.conf` or `ALTER SYSTEM`.

If migration fails after shutdown, Virtualmin tries to restore the original
directory and restart the old database. If it attempted to start the new
database, it also reports the retained new directory. Check it for writes
that the old database may lack.

Virtualmin verifies the configured login before saving the upgrade. Once
the upgraded or restored database is ready, Virtualmin restarts only the
containers it stopped. It waits for the app
to become ready before restarting workers and schedulers. Kanboard runs
its scheduled job immediately on restart. If a restart fails, the remaining
containers stay stopped and a successful database upgrade stays in place.

## Podman networks

Networks belong to a runtime context just like images:

- With a domain and no mode, network commands use the module's configured
  runtime mode.
- `--runtime-mode rootless` requires a domain.
- `--runtime-mode rootful` selects the host-global network store and is the
  only mode allowed without a domain.

Network creation supports an optional subnet, gateway, IPv6, internal-only
mode, and built-in DNS enable or disable setting. Network deletion refuses
built-in runtime networks and reports when a network is still in use.

Image-store and network-store commands are intentionally master-only through
the remote API because a store can be shared by multiple domains.

## Global views

**Container Apps Manager** provides cross-domain **Recipes**, **Containers**,
and, when enabled, **Pods** views for the master administrator. It helps
identify application and resource ownership, last-known state, runtime mode,
published ports, proxy paths, and the associated virtual server. Bulk actions
are available without opening each virtual server separately.

Across virtual servers, Virtualmin shows saved status and resource usage.
Use **Refresh Runtime Status** to update container and pod status, health,
CPU, memory, and [disk usage](#disk-usage). After upgrading, the first
refresh collects disk usage for existing deployments.

For a single virtual server, Virtualmin measures usage when you open the
list. Checking CPU, memory, and disk usage can take longer on servers with
many containers.

## Module configuration

### General settings

- Podman runtime command path
- Default runtime mode
- Runtime-mode selector display policy
- Original HTTP hostname forwarding for reverse proxies
- Domain-owner access
- Reseller access
- Default number of log lines

### User interface settings

- Container list columns
- Pod list columns
- Visible container create and edit panels
- Visible pod create panels

Column settings apply to both individual and combined lists. Container and
pod names always appear. Both lists show descriptions in a separate column
by default. You can hide descriptions without hiding names.

New installations also show **Version** and **Disk usage** in container
lists by default. If you kept an older column selection, enable **Disk
usage** to show container sizes. Installed recipes show their totals
independently.

Hiding a panel removes it from normal forms but does not weaken backend
validation or grant delegated access to master-only options.

### Registry and discovery

- Default image registry or custom registry prefix
- Maximum search result count
- Bundled-only or merged custom preset mode

Docker Hub provides the richest search and metadata integration. Other
registries work best with explicit full image references when they do not
provide an equivalent search API.

### Recipe defaults

- Check for a Virtualmin web app installed at the website root before recipe
  deployment

This safety check is enabled by default. Disable it only when intentionally
replacing the root website route with a container application.

### Container defaults

- Container access policy
- Image update check interval and permission for recipe-only users to update images
- Restart policy
- Base port for automatic host-port allocation
- User-slice cgroup-parent policy
- Extra capabilities
- Hardening options
- Host-access options
- Extra Podman run flags

### Pod defaults

- Pod access policy
- Infra container and user namespace mode
- Shared namespaces and network mode
- Restart, exit, and stop-timeout policy
- User-slice, CPU, memory, and shared-memory settings
- SELinux relabel and ownership-shift behavior
- Extra Podman create flags

### Compose import

By default, only master administrators can import projects. You can allow
all users with direct container access to import projects or disable imports
entirely. Direct container access is always required for the target server.

Default settings apply to newly created objects. Existing saved objects are
not silently rewritten when a module default changes.

## Command-line API

The plugin exposes application recipe, container, pod, image, and network
operations through commands discovered by Virtualmin's `virtualmin` wrapper.
Local `virtualmin` subcommands run as `root`; domain owners and resellers use
the authenticated remote API instead of local shell access.

Display a command's detailed help with:

```text
virtualmin create-container --help
```

Inspect its machine-readable command metadata with:

```text
virtualmin get-command --command create-container
```

### Output and exit behavior

Listing commands support:

- Default human-readable table output
- `--multiline` detailed records
- `--json` or `--xml` Virtualmin API envelopes
- `--name-only` stable object names

`list-containers` can disclose saved environment values only when explicitly
requested with `--show-env-values`; values are masked otherwise.

Log and exec commands return their natural text streams. JSON and XML wrappers
place unstructured text in an `output` field. Registry search also uses the
Virtualmin response envelope; consumers should accept its result text from the
`output` field rather than assuming a list-style `data` array.

Successful commands exit with status 0. Validation, authorization, runtime,
and required post-action failures return a non-zero status. Mutating commands
run deferred Virtualmin post-actions before reporting success, so a failed web
server or service reload also makes the command fail.

`delete-pod` and `delete-application-recipe` exit with status 1 if Podman
reports a cleanup error, even when the pod is gone. Check the reported
error and the remaining resources before retrying. The recipe deletion log
records whether Virtualmin deleted or retained the data.

### Application Recipe commands

| Command | Purpose | Owner/reseller remote API |
|---|---|---|
| `list-application-recipes` | List available or installed recipes and live deployment details | Yes |
| `deploy-application-recipe` | Deploy a recipe using its declared connection mode | Yes |
| `delete-application-recipe` | Delete an installed recipe and its persistent data | Yes |

`list-application-recipes` supports `--installed`, `--available`, and
`--recipe id` filters. Its detailed and structured output includes catalog
availability, variants, images, connection mode, runtime mode, and installed
resource details.

`deploy-application-recipe` requires `--recipe id`. It also accepts an
optional deployment `--name`, `--variant`, supported initial-login overrides,
and the MySQL host and port for recipes such as phpMyAdmin. Omitted supported
passwords are generated securely and included in the deployment result.
Use `--delete-existing-storage` only to permanently clear retained data for
the requested deployment name before installation.

`delete-application-recipe` accepts `--recipe`, `--name`, or both. When one
selector could match more than one deployment, use both to identify the exact
installation. By default, deletion removes persistent application data.
Add `--keep-data` to preserve it. Downloaded images are always retained.

### Container commands

| Command | Purpose | Owner/reseller remote API |
|---|---|---|
| `create-container` | Create and deploy a container | Yes |
| `modify-container` | Apply selected changes and recreate when required | Yes |
| `delete-container` | Delete selected containers or all domain containers | Yes |
| `start-container` | Start selected containers or all domain containers | Yes |
| `stop-container` | Stop selected containers or all domain containers | Yes |
| `restart-container` | Restart selected containers or all domain containers | Yes |
| `reinstall-container` | Force recreation from saved settings | Yes |
| `list-containers` | List and inspect domain containers | Yes |
| `get-container-logs` | Print recent container logs | Yes |
| `exec-container` | Execute a command or open an interactive shell | Yes |

### Pod commands

| Command | Purpose | Owner/reseller remote API |
|---|---|---|
| `create-pod` | Create a pod | Yes, when pod access is enabled |
| `clone-pod` | Clone a pod with optional overrides | Yes, when pod access is enabled |
| `delete-pod` | Delete selected pods or all domain pods | Yes, when pod access is enabled |
| `start-pod` | Start selected pods or all domain pods | Yes, when pod access is enabled |
| `stop-pod` | Stop selected pods or all domain pods | Yes, when pod access is enabled |
| `list-pods` | List and inspect domain pods | Yes, when pod access is enabled |
| `get-pod-logs` | Print recent pod logs | Yes, when pod access is enabled |

### Image and network commands

| Command | Purpose | Owner/reseller remote API |
|---|---|---|
| `search-container-images` | Search the configured registry | Yes |
| `container-image-updates` | Read cached status, check for updates, list tags, or update running containers | Yes, subject to image update permissions |
| `list-container-images` | List images in visible runtime stores | No; master-only |
| `pull-container-image` | Download an image without creating a container | No; master-only |
| `delete-container-image` | Delete images from one runtime store | No; master-only |
| `list-container-networks` | List networks in one runtime store | No; master-only |
| `create-container-network` | Create a Podman network | No; master-only |
| `delete-container-network` | Delete a Podman network | No; master-only |

Domain owners and resellers can download images as part of managing their
containers. `create-container` downloads its configured image by default, and
`reinstall-container --pull` downloads it again when recreating that managed
container. The master-only commands above inspect or change Podman images and
networks directly, without creating or reinstalling a managed container.

### Image update example

Use `container-image-updates` for one domain at a time. Select containers
with repeated `--container` options or use `--all`. The default action,
`status`, reads the last check. These commands check all images and list
available tags for the web container in a deployment named `wordpress`.

```sh
virtualmin container-image-updates --domain blog.example.com --all --action check
virtualmin container-image-updates --domain blog.example.com --container wordpress-web --action tags
```

After backing up the files and database, run the following command to
install an available maintenance update.

```sh
virtualmin container-image-updates --domain blog.example.com \
  --container wordpress-web --action update --backup-confirmed
```

The CLI and remote API require `--backup-confirmed` for updates. For known
major upgrades and new dated releases, select one container and supply
`--tag` with a tag from the same repository. Preview it with `--action check`
before using the same tag with `--action update`.

### Application recipe example

List recipe IDs that are currently available for a domain:

```text
virtualmin list-application-recipes \
  --domain blog.example.com \
  --available \
  --name-only
```

Deploy WordPress with MariaDB. Virtualmin generates the database passwords.

```text
virtualmin deploy-application-recipe \
  --domain blog.example.com \
  --recipe wordpress \
  --name wordpress
```

Open the application URL to finish the WordPress setup and create the
administrator account. You can inspect the installed deployment in JSON.

```text
virtualmin list-application-recipes \
  --domain blog.example.com \
  --recipe wordpress \
  --installed \
  --json
```

To remove the complete deployment and its persistent data while keeping its
downloaded images:

```text
virtualmin delete-application-recipe \
  --domain blog.example.com \
  --recipe wordpress
```

Add `--keep-data` to the deletion command to keep the WordPress files and
database for recovery.

### Manual WordPress application example

The recipe above is the recommended WordPress workflow. The following manual
example shows how the same architecture can be assembled with lower-level pod
and container commands. It deploys WordPress and MariaDB as two containers in
one pod for a dedicated HTTPS-enabled `blog.example.com` virtual server. The
pod publishes WordPress and proxies the domain root to it; MariaDB remains
reachable only through the pod's shared network namespace.

Run these commands as `root` and replace both example passwords with strong,
independently generated values. The host paths assume the virtual server's
home is `/home/blog`; adjust them when the domain uses a different home
directory.

The commands explicitly select rootful mode because the MariaDB image changes
ownership of its persistent bind-mounted data directory during initialization.
On hosts where rootless containers cannot change ownership of bind mounts,
using rootless mode here causes MariaDB to enter a restart loop.

Create the pod and let Virtualmin allocate the host-side port automatically:

```text
virtualmin create-pod \
  --domain blog.example.com \
  --name wordpress \
  --runtime-mode rootful \
  --port :80/tcp \
  --proxy \
  --proxy-path /
```

Add MariaDB with persistent database storage:

```text
virtualmin create-container \
  --domain blog.example.com \
  --name wordpress-db \
  --pod wordpress \
  --runtime-mode rootful \
  --image docker.io/library/mariadb:11 \
  --volume /home/blog/containers/wordpress/database:/var/lib/mysql:rw \
  --env MARIADB_DATABASE=wordpress \
  --env MARIADB_USER=wordpress \
  --env MARIADB_PASSWORD=CHANGE_ME_DB_PASSWORD \
  --env MARIADB_ROOT_PASSWORD=CHANGE_ME_ROOT_PASSWORD
```

Add the WordPress frontend. Because both containers share the pod's network
namespace, WordPress reaches MariaDB on `127.0.0.1:3306`:

```text
virtualmin create-container \
  --domain blog.example.com \
  --name wordpress-web \
  --pod wordpress \
  --runtime-mode rootful \
  --image docker.io/library/wordpress:latest \
  --volume /home/blog/containers/wordpress/files:/var/www/html:rw \
  --env WORDPRESS_DB_HOST=127.0.0.1:3306 \
  --env WORDPRESS_DB_USER=wordpress \
  --env WORDPRESS_DB_PASSWORD=CHANGE_ME_DB_PASSWORD \
  --env WORDPRESS_DB_NAME=wordpress \
  --env 'WORDPRESS_CONFIG_EXTRA=$_SERVER["HTTPS"] = "on"; define("WP_HOME", "https://blog.example.com"); define("WP_SITEURL", "https://blog.example.com");'
```

Open `https://blog.example.com/` to complete the WordPress installer. The
`WORDPRESS_CONFIG_EXTRA` value keeps WordPress on HTTPS when the container is
behind Virtualmin's root reverse proxy and sets the canonical URL to the
domain root.

The database and WordPress files live below the virtual server home rather
than only in the containers' writable layers. Back up both directories as one
application and protect the database passwords like any other production
credential.

### Operating the WordPress example

Inspect the pod and its containers, read logs, and verify PHP inside the
frontend:

```text
virtualmin list-pods --domain blog.example.com --json
virtualmin list-containers --domain blog.example.com --json

virtualmin get-container-logs \
  --domain blog.example.com \
  --container wordpress-db \
  --tail 100

virtualmin get-container-logs \
  --domain blog.example.com \
  --container wordpress-web \
  --tail 100

virtualmin exec-container \
  --domain blog.example.com \
  --container wordpress-web \
  --command "php -v"
```

Stop and start the application as one unit, or pull an updated WordPress image
and recreate only the frontend from its saved configuration:

```text
virtualmin stop-pod --domain blog.example.com --pod wordpress
virtualmin start-pod --domain blog.example.com --pod wordpress

virtualmin reinstall-container \
  --domain blog.example.com \
  --container wordpress-web \
  --pull
```

### Image and network examples

Search for an image in a domain's configured registry:

```text
virtualmin search-container-images \
  --domain blog.example.com \
  --query wordpress \
  --limit 10
```

Work with the host-global rootful image store:

```text
virtualmin pull-container-image \
  --runtime-mode rootful \
  --image docker.io/library/wordpress:latest

virtualmin list-container-images --runtime-mode rootful --json
```

Create and remove a network in a domain owner's rootless store:

```text
virtualmin create-container-network \
  --domain example.com \
  --runtime-mode rootless \
  --name app-private \
  --internal

virtualmin delete-container-network \
  --domain example.com \
  --runtime-mode rootless \
  --name app-private
```

Explicit `--runtime-mode` selection is master-only. For rootful image and
network commands, the domain can be omitted because the target is the
host-global runtime store. Rootless mode always requires a domain.

## Remote API

Virtualmin's authenticated remote API exposes commands at:

```text
https://host.example:10000/virtual-server/remote.cgi
```

Pass the command as `program`, command options as request parameters, and
`json=1` or `xml=1` for the desired response format.

```text
curl --silent --show-error \
  --user 'domain-owner:password' \
  --get 'https://host.example:10000/virtual-server/remote.cgi' \
  --data-urlencode 'program=list-containers' \
  --data-urlencode 'domain=example.com' \
  --data-urlencode 'json=1'
```

Deploy an application recipe through the same endpoint. Omitting the initial
password lets Virtualmin generate it and return it in the command result:

```text
curl --silent --show-error \
  --user 'domain-owner:password' \
  --get 'https://host.example:10000/virtual-server/remote.cgi' \
  --data-urlencode 'program=deploy-application-recipe' \
  --data-urlencode 'domain=blog.example.com' \
  --data-urlencode 'recipe=wordpress' \
  --data-urlencode 'login-username=admin' \
  --data-urlencode 'json=1'
```

Use HTTPS and provide credentials through the caller's secret-management
facility rather than embedding passwords in scripts. Treat the response as
sensitive when it contains generated credentials. Repeat a request parameter
when the corresponding CLI option can be repeated.

### Remote authorization

The master administrator can call every plugin command through `remote.cgi`.
Authenticated domain owners and resellers can call only the commands marked
**Yes** in the tables above, and only when all of these checks pass:

- Owner or reseller module access is enabled
- Container access is enabled for direct container, image, and network commands
- Pod access is enabled for direct pod commands
- The caller can edit the selected Virtualmin domain
- The domain is within the module's allowed-domain ACL
- The command's own object and runtime checks pass

Delegated calls cannot explicitly select `--runtime-mode` or request
master-only privilege, host namespace, host mount, command override, or raw
Podman flag settings. Pod host networking, host user namespaces, and replace
behavior are also master-only.

Cross-domain selectors are rejected even when an object with the requested
name exists elsewhere.

{{< alert primary note "HTTP and API status" "A remote API request can return HTTP 200 while the command itself reports <tt>status: failure</tt>. Treat curl's exit status as the transport result and always inspect the Virtualmin response status and error fields." >}}

### Audit logging

Mutating CLI and remote operations, plus `exec-container` attempts, are written
to Virtualmin's command audit log. Environment values, initial-login
passwords, and command-like arguments—including exec commands, entrypoints,
health commands, and extra runtime flags—are redacted before logging.

Rootless exec and streaming operations switch to and verify the complete Unix
identity, including supplementary groups, before starting Podman. A failed
identity switch terminates the operation rather than continuing as root.

## Permissions and safety model

The plugin enforces permissions at the UI, CLI, remote authorization, saved
object, and runtime-context layers.

- A caller must be authorized for the selected virtual server before object
  lookup or runtime access.
- Rootless runtime commands execute as the resolved virtual server Unix owner.
- Runtime identity changes are checked before Podman is executed.
- Delegated users cannot select host-global runtime stores.
- Domain-owner mounts are confined to the domain home directory.
- Sensitive host paths are blocked unless explicitly allowed by the master.
- Privileged mode, host namespaces, extra capabilities, command overrides, and
  raw runtime flags are master-only controls.
- Reverse proxy paths are normalized and checked for collisions.
- Recipe storage and deletion paths are constrained below the selected
  virtual server's home directory.
- Local recipe definitions are treated as trusted configuration and loaded
  only from process-owned, non-writable, non-symlinked paths after schema
  validation.
- Failed runtime queries are reported as errors rather than presented as empty
  lists.
- Required Virtualmin post-actions must complete before a mutation is reported
  as fully successful.

These controls reduce accidental cross-domain access, but container images and
applications still require normal security review. Do not treat an untrusted
image as safe merely because it runs inside a container.

## Troubleshooting

### The plugin does not appear for a domain

Check that:

1. The plugin package is installed.
2. **Podman containers** is enabled globally under **Features and Plugins**.
3. The feature is enabled on the target virtual server.
4. Owner or reseller access is enabled when using a delegated account.
5. The account's Virtualmin and module ACL includes the domain.

### Podman command not found

Confirm that Podman is installed and that **Podman runtime command** in module
configuration points to the executable. Run the configured command as root to
verify that the binary starts.

### Rootless initialization fails

Read the complete error shown by the plugin. Common causes include failure to
enable systemd linger, an unwritable `/run/user/UID` directory, subordinate ID
file permissions, or a failed `podman system migrate` operation.

The plugin reports the failed preparation step. Correct the host issue and
retry; do not work around it by making a delegated command run as root.

### A resource option is unavailable

Resource controls depend on the runtime mode, cgroup version, and controllers
delegated to the virtual server owner's user service. Select another supported
limit, configure user-slice delegation, or use the rootful domain-user mode
when appropriate.

### An application recipe is unavailable

Read the reason shown below the recipe. Common causes include missing website
support for public web access, an incompatible runtime policy, insufficient
free quota, disk space, memory or swap, a required fixed port already being in
use, and an existing reverse proxy at `/`.

Public web recipes use the domain root and cannot share it with another recipe
or proxy. Create a dedicated virtual server or subdomain instead of attempting
to assign the recipe a subdirectory. Local-host and direct-service recipes do
not create a root reverse proxy, although direct services may reserve fixed
host ports and therefore allow only one deployment per physical server.

For public web recipes, deployment also stops by default when a Virtualmin web
app is already installed at the website root. Uninstall that web app or create
a dedicated virtual server. The master administrator can disable this check
under **Recipe defaults**, but the container application's root proxy will then
take precedence over the existing root website.

### A recipe deployment failed

Read the final deployment output. It identifies the failed container,
readiness command, public port, HTTP check, or initialization step and states
whether rollback completed. Downloaded images are intentionally retained and
do not indicate that an application is still installed.

If rollback was incomplete, inspect the remaining pod or containers from the
normal tabs and review their logs before deleting them. Do not assume that an
empty recipe list means the runtime query succeeded when the page or command
also reports a Podman error.

### A recipe deployment name is still in use

Persistent data can remain after manually deleting a recipe's pod or
containers. Select that deployment name on the recipe form and explicitly
choose to delete its retained data before installing a clean application, or
use another name. Use **Delete Installed Recipe** for complete removal when
the deployment is still listed.

### A proxy cannot be enabled

Confirm that the virtual server has website support, the container or pod has
a published TCP port, and the requested path does not conflict with another
proxy. For a pod member, configure proxying on the pod rather than the member
container.

### An image or network appears to be missing

Confirm the runtime context. Rootless and rootful Podman stores are separate,
and rootless stores are selected through the domain's Unix owner. Use an
explicit runtime mode as the master administrator when diagnosing store
visibility.

### A container cannot reach the internet

If the host can reach the internet but a **Domain user** (rootful)
container on a Podman bridge cannot, check the host firewall. For example,
Gitea may load normally but fail to migrate or mirror a remote repository.

**nftables.** Older Virtualmin hosting profiles blocked forwarded traffic,
including connections from the Podman bridge. As root, run the following
command to check the active chain.

```sh
nft list chain inet webmin_profile_hosting forward
```

If the chain is absent, this fix does not apply. Removing the chain lifts
this profile's restriction on **all** forwarded traffic. Keep it if it
contains custom rules or the server relies on it to restrict routing
between networks.

On Ubuntu and Debian, check the `table inet webmin_profile_hosting` section
of `/etc/nftables.conf`. If both the active and saved chains contain only
the original drop policy, remove just the following block from the file.

```nft
chain forward {
    type filter hook forward priority 0; policy drop;
}
```

Run this command to apply the change immediately without reloading the
entire firewall.

```sh
nft delete chain inet webmin_profile_hosting forward
```

The updated Virtualmin hosting profile leaves forwarding to Podman and
other network services. Other firewall rules still apply.

**firewalld.** If containers lost connectivity after a firewall reload,
restore [Podman's networking rules](https://docs.podman.io/en/latest/markdown/podman-network-reload.1.html)
by running the following as root.

```sh
podman network reload --all
```

### A remote request has HTTP 200 but did not run

Inspect the JSON or XML `status`, `error`, and `full_error` fields. HTTP status
describes the CGI request; the response body describes command authorization,
validation, and runtime success.

## Requirements and operational notes

- Virtualmin Pro with the Podman plugin installed and enabled
- Podman installed and reachable through the configured command path
- `skopeo` for image update checks, remote metadata, and architecture discovery
- `YAML::PP` 0.026 or later for Docker Compose imports
- Webmin's `xterm` module for supported browser terminal access
- Website support for virtual servers using reverse proxy paths
- Enough disk, quota, memory, and swap for the selected application recipe
- Host support for the selected rootless, networking, namespace, and cgroup
  features

Runtime behavior can vary with Podman, kernel, systemd, cgroup, and network
backend versions. The plugin validates known capability boundaries and reports
runtime failures, but the host must still provide the feature requested by the
container or pod.
