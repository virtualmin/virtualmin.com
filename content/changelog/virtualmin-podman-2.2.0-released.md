---
title: "Virtualmin Podman 2.2.0 released"
date: 2026-11-07T01:17:50+01:00
tags: ["changelog", "virtualmin-podman-changelog"]
author: "Ilia Ross"
---

* Add a NetBox recipe with a private PostgreSQL database, Valkey services and a background worker
* Add an optional container user for rootless recipes, container forms and CLI commands
* Add per-service image pull policies to Compose imports
* Fix existing file bind mounts failing during Compose imports and container or pod creation
* Fix recipe image updates reporting completion before the web application is ready

{{< link "dark|outline|small" "forum" "https://forum.virtualmin.com/t/virtualmin-podman-module-2-2-0-released/138292" "View on the forum" >}}
