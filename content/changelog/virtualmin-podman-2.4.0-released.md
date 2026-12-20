---
title: "Virtualmin Podman 2.4.0 released"
date: 2026-12-20T02:20:13+01:00
tags: ["changelog", "virtualmin-podman-changelog"]
author: "Ilia Ross"
---

* Add a Habitat recipe for local community social networks
* Add Rave webmail recipe
* Add bulk image upgrades for releases the recipe allows, with minor and patch updates first
* Add an explicit image tag requirement for known major upgrades of standalone containers and recipe databases
* Add PostgreSQL data migration when you select a new major version in a supported recipe
* Fix to hide the pod logs option when Podman does not support it
* Fix to show the correct installed app version after a recipe update
* Fix to show when a newer app version is available in the recipe catalog
* Fix Karakeep installation by using the project's own Chrome image
* Update the container images used by recipes
