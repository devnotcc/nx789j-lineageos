# LineageOS 24.0 for the REDMAGIC 10 Pro / 10S Pro (NX789J)

Unofficial [LineageOS](https://lineageos.org) 24.0 (Android 17, `CP2A.260605.016`) build for the nubia REDMAGIC
10 Pro and 10S Pro (model **NX789J**), in two variants:

- **gapps**: with Google apps ([MindTheGapps](https://github.com/MindTheGapps))
- **vanilla**: no Google apps

Both come with the same GKI 6.6.92 + KernelSU-Next 3.4.2 + SUSFS v2.4.0 kernel and **RedMagic Tools** (interactive 3D phone UI + Classic List, cooling fan, side
slider, shoulder triggers, RGB lighting, performance modes, charge separation) as the
[Evolution X build](https://github.com/devnotcc/nx789j-evox).

> [!NOTE]
> **LineageOS 24.0 (`gapps`) has been booted and verified on NX789J** (`CP2A.260605.016 release-keys`, Android 17,
> SELinux `Enforcing`, GKI `6.6.92` + KernelSU-Next `3.4.2` + SUSFS `v2.4.0`). The **vanilla** variant is built from
> the exact same tree and kernel without Google apps. Have a backup and a way back (the installer app's backup, or
> a stock EDL package) before flashing, and please report any issues in [issues](../../issues).

**Download:** [Releases](../../releases) (latest: **24.0-20261216**, TWRP zip; full EDL images: **24.0-20261214**).

## What works

Everything listed as working for the [Evolution X build](https://github.com/devnotcc/nx789j-evox#what-works)
uses the same device tree, vendor blobs, and kernel — including shoulder triggers, RGB lighting, and the interactive 3D RedMagic Tools UI.

## Support & Community

- Telegram: [t.me/redmagic10pro](https://t.me/redmagic10pro) — not owned by me, but I will be active there for support and questions.

## Install

You need an **unlocked bootloader** first. The free unlock for the 10 Pro is the
**ZTE Family Toolbox** (中兴家族工具箱) **1.2.8-beta4**, from
[this XDA thread](https://xdaforums.com/t/red-magic-11-pro-guide-bootloader-unlock-free-also-support-rm10-pad3pro-z70u-z80u-unlock-zte-family-toolbox.4780930/).
Don't update the stock firmware to 11.0.13 or later before unlocking: the thread reports that it
blocks the unlock.

Made for stock firmware **RedMagicOS 11.0.4** (baseband `...1.82720.133`). Firmware isn't replaced
by this ROM.

### Recommended: the installer app

The [NX789J Installer](https://github.com/devnotcc/nx789j-installer) checks the phone and the
bootloader unlock, backs up what it replaces, writes the images over EDL, reads them back and
checks the phone after it starts.

1. Set up the installer: see its [Getting started](https://github.com/devnotcc/nx789j-installer#getting-started).
2. Pick **LineageOS**, choose with or without Google apps, and follow the steps.

### Update from TWRP: flashable zip

Already on LineageOS from this repo, with [TWRP](https://github.com/devnotcc/nx789j-twrp)
installed? Each release has a `LineageOS-…-nx789j-twrp.zip` you can flash like any custom ROM
zip. Your apps and data stay, as long as you flash the same variant (GApps over GApps, vanilla over
vanilla). Download, join and flash: **[INSTALL-TWRP.md](INSTALL-TWRP.md)**.

### Manual: EDL with the toolbox's tools

Step by step with `fh_loader`: **[MANUAL.md](MANUAL.md)**. Use the images of the variant you
want (`lineage-gapps-…` or `lineage-vanilla-…`).

## Source

- Device tree: [android_device_nubia_nx789j](https://github.com/devnotcc/android_device_nubia_nx789j) (`cnb` branch for Android 17).
  Every change to LineageOS source, with the pinned manifest and build steps, is in its
  [`patches/lineage`](https://github.com/devnotcc/android_device_nubia_nx789j/tree/cnb/patches/lineage).
- Vendor blobs (from RedMagicOS 11.0.4): [android_vendor_nubia_nx789j](https://github.com/devnotcc/android_vendor_nubia_nx789j)
- Kernel (GKI 6.6.92 + KernelSU-Next + SUSFS): [android_kernel_nubia_nx789j](https://github.com/devnotcc/android_kernel_nubia_nx789j)

## Credits

The [LineageOS](https://github.com/LineageOS) team, [MindTheGapps](https://github.com/MindTheGapps),
[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) and SUSFS, and @SYXZ (某贼) for
the ZTE Family Toolbox and the bootloader unlock.
