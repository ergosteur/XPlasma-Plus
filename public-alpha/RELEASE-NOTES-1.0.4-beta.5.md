An unofficial fork of [andymenard/XPlasma-Plus](https://github.com/andymenard/XPlasma-Plus) 1.0.3. It adds Plasma 6.8 support, a set of optional customizations, and fixes. Report problems with this build on [this fork's issues](https://github.com/ergosteur/XPlasma-Plus/issues), not upstream.

## Changed since Beta 4

- **Fedora 45's `plasmalogin` no longer breaks the login screen.** Fedora 45's KDE spin defaults to Plasma's own `plasmalogin` instead of SDDM. XP's Welcome login screen is an SDDM theme, and the installer used to try the SDDM switch anyway, leaving the install in a broken, half-rolled-back state when it failed. The "XP login screen" feature is now cleanly disabled (with an explanation, same as the existing no-systemd/no-package-manager disables) whenever the system's display manager is `plasmalogin`; the desktop theme, taskbar and boot splash are unaffected.
- **Dolphin's Folder Color picker now actually changes the folder's color.** Every swatch used to apply the same plain yellow folder. The theme now generates real red/orange/green/cyan/blue/violet/brown/grey folder variants, hue-matched to Breeze's own folder-color palette so they fit the rest of the desktop, boosted at 16/24px where the pack's own small-size art reads flatter.
- **Fixed Dolphin's "Network" sidebar icon on older Plasma.** On Debian 13 (Plasma 6.3) the Places sidebar's built-in "Network" entry showed the wrong icon (a shared-folder picture instead of the "My Network Places" one), because that Plasma/Frameworks version doesn't honour the bookmark's own icon override for this entry and falls back to a different icon name. Fixed by making that fallback name show the right picture too, so the sidebar looks correct regardless of which name a given Frameworks version resolves.

## Tested

The underlying fixes, before packaging:

- **Fedora 45:** the `plasmalogin` fix, confirmed the feature is disabled with an explanation rather than failing partway through install; unit tests added for the detection logic.
- **Debian 13 and Kubuntu 26.04:** the folder-color and Network-icon fixes, applied live and confirmed by screenshotting the actual running Dolphin sidebar (not just comparing file hashes) before and after.

This release's packaged archive:

- **Fedora 45, Kubuntu 26.04 and Debian 13:** freshly built from this commit, installed end-to-end in clean VMs (theme Royale, every supported feature for that Plasma version); the fork's checks pass on all three (14 OK, 0 FAIL each). Dolphin's "Network" sidebar icon and Folder Color picker were also checked visually (screenshots of the live, running desktop, not just the installed files) on Kubuntu and Debian, and a color was actually applied and confirmed on Kubuntu. Debian 13's KDE Gear (25.04) predates the Folder Color picker itself, so that specific UI isn't present there regardless of this fork — the underlying fix still applies wherever the picker is available.

## New and fixed in the 1.0.4 betas

See the [Beta 4 notes](https://github.com/ergosteur/XPlasma-Plus/releases/tag/v1.0.4-beta.4) for everything else this fork changes from 1.0.3: Plasma 6.8 support, optional customizations, notification routing, and the fixes for Fedora, Debian and older Plasma versions.

## Downloads

There is one installer, `generic`. It compiles the XP taskbar and other native parts on your machine, which took about 8 minutes in testing, and installs the build tools it needs through your package manager (APT, DNF, pacman or Zypper). Upstream's prebuilt binaries don't match this fork's native code, so a distribution-specific download wouldn't be any faster.

## Verify your download

```sh
sha256sum -c SHA256SUMS
```

This build is **not signed** with upstream's release key. Its checksum is published here only.

Original XP artwork, the renamed Tahoma fonts and the wallpaper photographs keep their owners' copyrights, as in upstream's releases (see ASSET-DISTRIBUTION.md). The code is GPL-3.0-or-later. No OTA update feed is included. New versions will appear on this fork's Releases page.
