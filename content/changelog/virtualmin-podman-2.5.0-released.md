---
title: "Virtualmin Podman 2.5.0 released"
date: 2026-12-20T23:52:19+01:00
tags: ["changelog", "virtualmin-podman-changelog"]
author: "Ilia Ross"
---

* Add disk usage for containers and installed recipes, with a breakdown of persistent data and files written inside containers
* Add a version column with installed versions, available updates and links to image update details
* Add an optional description column for containers and pods, enabled by default
* Add links to pod details in container lists
* Add a recipe option to skip major upgrades that require manual migration
* Add initial administrator setup and persistent storage for content and repositories to the Wiki.js 3 recipe
* Add persistent cache directories for Immich and Pocket ID
* Fix suggestions for major database upgrades outside the recipe's version series
* Fix false reports of unexpected servers on ports published by pods
* Fix empty pods and saved records left behind after Podman cleanup errors
* Fix newly deployed Python, Ruby and Node.js apps failing to start after a language version upgrade
* Update image versions for 29 recipes
