---
title: "Virtualmin Podman 2.5.1 released"
date: 2026-12-22T01:57:26+01:00
tags: ["changelog", "virtualmin-podman-changelog"]
author: "Ilia Ross"
---

* Fix deletion of untagged images
* Fix to keep images in other stores when the same tag points to a different image
* Fix to prevent forced image deletion from removing unrelated containers or their saved records
* Fix `list-container-images` reporting tag `0` as `latest`
