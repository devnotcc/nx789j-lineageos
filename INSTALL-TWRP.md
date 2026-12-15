# Updating from TWRP (flashable zip)

For phones that **already run LineageOS from this repo** and have
[TWRP for the NX789J](https://github.com/devnotcc/nx789j-twrp). This is a dirty flash:
**your apps and data stay**. For a first install, use the
[installer app](https://github.com/devnotcc/nx789j-installer) or the [manual EDL steps](MANUAL.md).

> **Stay on your variant.** Flash the GApps zip over GApps and the no-GApps (vanilla) zip over
> vanilla. Switching between them, or coming from stock RedMagicOS, Evolution X or anything else,
> needs a data format in TWRP first (Wipe → Format Data → `yes`), which erases everything on the
> phone. Without it the phone will boot loop.

## 1. Download and join

GitHub only takes files up to 2 GiB, so each zip comes in parts. From the release of your variant
([GApps](../../releases/tag/gapps-24.0-20261214) or [vanilla](../../releases/tag/vanilla-24.0-20261214)),
download every `LineageOS-…-nx789j-twrp.zip.00*` part and the `.sha256` file into one folder, then
join them.

**Windows (PowerShell)**, in that folder:

```powershell
$z = (Get-ChildItem *.zip.001).Name -replace '\.001$'
$parts = (Get-ChildItem "$z.0*" | Sort-Object Name | ForEach-Object Name) -join '+'
cmd /c copy /b $parts "$z"
(Get-FileHash $z).Hash; Get-Content "$z.sha256"
```

**Linux / macOS:**

```sh
z=$(ls LineageOS-*-nx789j-twrp.zip.001); z=${z%.001}
cat "$z".0* > "$z"
sha256sum "$z"; cat "$z.sha256"
```

The two hashes must match (letter case doesn't matter). If they don't, download the parts again.

## 2. Copy it to the phone

Start TWRP (from Android: `adb reboot recovery`, or the installer app's **Device tools → Recovery
and restart**), enter your PIN or password when it asks so it can read internal storage, then copy
the joined zip over USB (MTP) or:

```powershell
adb push LineageOS-24.0-20261214-gapps-nx789j-twrp.zip /sdcard/
```

No room or storage locked? Use sideload instead: in TWRP go to **Advanced → ADB Sideload**, swipe,
and run `adb sideload <zip>` on the PC.

## 3. Flash

1. **Don't switch slots in TWRP first.** The zip installs to the slot the phone started from.
2. **Install** → pick the zip → swipe to confirm. It takes about half a minute.
3. It should end with a list of `ok` lines and **Done. Data was not touched.**
4. **Reboot → System.** The first start can take a little longer.

If a line says **BAD**, or it stops with `!!`, **don't reboot**: flash the zip again. If that
doesn't help, reinstall with the installer app over EDL.

## What it writes

The same as an installer-app update, to the active slot only: `boot`, `init_boot`,
`vendor_boot`, `dtbo`, `vbmeta`, `vbmeta_system` and the system side of `super`. It checks that
the phone is an NX789J before writing anything, reads every write back and compares checksums.
Firmware (bootloaders, modem, TrustZone) and the bootloader unlock are never touched. Root
(KernelSU-Next is in the included kernel) and your modules stay, since they live on the data
partition. The scripts that build and run it are in the Evolution X repo's
[tools/twrp-zip](https://github.com/devnotcc/nx789j-evox/tree/main/tools/twrp-zip).
