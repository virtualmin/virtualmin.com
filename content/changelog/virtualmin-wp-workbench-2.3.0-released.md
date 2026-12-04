---
title: "Virtualmin WP Workbench 2.3.0 released"
date: 2026-12-04T23:44:02+01:00
tags: ["changelog", "virtualmin-wp-workbench-changelog"]
author: "Ilia Ross"
---

* Add an option to email a password reset link to the selected administrator
* Add a phpMyAdmin link to the database details on the site dashboard
* Add the database host to the database details on the site dashboard
* Add an option to disable authenticated XML-RPC requests
* Add a link to the PHP settings on the site dashboard
* Fix the saved administrator login still being shown after the account is deleted or loses the administrator role
* Fix the saved administrator login not being updated after a password change from the command line
* Fix the site dashboard opening slowly for domain owners because site information was never cached
* Fix the original site's entry pointing to the clone after cloning with a new administrator password
* Fix the new password being written to the WP-CLI log when creating a new administrator fails
* Fix the saved administrator login still being shown after its password is changed externally
* Fix the saved administrator login being replaced when creating a new administrator fails
* Fix outdated plugin and theme update counts after refreshes
* Fix passwords with special characters being set incorrectly

{{< link "dark|outline|small" "forum" "https://forum.virtualmin.com/t/virtualmin-wp-workbench-module-version-2-3-0-released/138455" "View on the forum" >}}
