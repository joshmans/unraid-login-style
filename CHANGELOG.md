# Login Style

## 2026.12.28

- The Plugins page now shows the plugin as Login Style instead of unraid-login-style.

## 2026.12.19

- **The package no longer touches system folders.** Earlier releases also stored entries for `/usr`, `/usr/local`, `/usr/local/emhttp` and `/usr/local/emhttp/plugins`, owned by the build machine's user, so installing one changed who owns those folders on the server. The package now holds only the plugin's own folder, owned by root, and the build refuses to produce one that holds anything else. If an earlier version changed them on your server they stay that way until the next reboot, or run `chown root:root /usr /usr/local /usr/local/emhttp /usr/local/emhttp/plugins` once.
- The note about image problems moved from `/tmp/unraid-login-style.notes` to `/var/run/unraid-login-style.notes`, so a local user can no longer plant a link there and have a root save follow it.

## 2026.10.21b

First version.

- Restyles the Unraid login page dark, in **Settings > User Preferences > Login Style**: pick Midnight, Graphite or Ember, or set your own four colours.
- Optional background image (an https address, or a file on the server) and your own logo in place of the Unraid wordmark.
- "Always dark" or "follow Unraid's theme" (light when Unraid is on a light theme). A switch turns the style off at once without uninstalling.
- Unraid has no setting for the login page, so the plugin adds one include line to the page file at install and at every boot, checks that the page still parses, and takes the line out again when you uninstall or switch the plugin off. It never replaces the page from a backup, so an Unraid update is not overwritten.
- If the style fails for any reason, the stock login page is shown.
- Works on Unraid 7.2 and newer.
