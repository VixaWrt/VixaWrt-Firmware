# VixaWrt Firmware

**H660GM-A** · Experimental build 0.2 · Hardware testing pending

> Do not install this firmware on a working internet connection. The firmware has not been tested on a physical unit. Direct fiber access, voice service and recovery have not been verified.

## 1. Check the model before downloading

| Check | Required match |
| --- | --- |
| Model number | H660GM-A |
| Hardware profile | Airtel board, identified as `dasan,h660gm-a-airtel` |
| Platform | EN7528 |
| Excluded devices | Generic board revision and all other models |

Check the underside label and the device information screen. The model number alone cannot distinguish both layouts. If the board profile is unclear, stop. Keep your serial number, passwords, optical credentials and MAC address private.

## 2. Verify the download

Use only a firmware asset listed under [Releases](https://github.com/anneykaran-create/VixaWrt-Firmware/releases). If no firmware asset is listed, there is no release to install. GitHub's automatic **Source code** archives contain the guide and are not firmware.

1. Extract the release ZIP to a new folder. Do not upload the ZIP to a router.
2. Open PowerShell in the extracted folder. Run `Get-FileHash -Algorithm SHA256 -Path *.bin,*.trx` and compare the full hash of each image with its entry in `SHA256SUMS`. Stop if a hash differs or is missing.
3. Check the supported board in the image metadata. A matching checksum confirms file integrity only. It does not establish compatibility or a working recovery path.

## 3. Understand the files

| File | Purpose |
| --- | --- |
| `*sysupgrade.bin` | Upgrade image for an already-compatible installation. Never force an upgrade or use it as a stock factory image. |
| `*tclinux.trx` | Board-specific image for lab evaluation. Stock web interface acceptance is unverified. |
| `SHA256SUMS` | File integrity checks for the published images. |

**First installation from stock firmware is unverified.** Do not guess a recovery IP, flash offset or file name. Before testing, obtain a matching stock image, a verified restore procedure and a backup of the original configuration. A settings export alone cannot restore a damaged boot partition.

## 4. Test on an isolated bench

After a separately verified boot, use a wired PC with automatic addressing. Keep the device disconnected from your home network and fiber line. The intended LAN address is **192.168.77.1**. Check your PC's default gateway before opening the admin page. Set a unique admin password and secure the wireless networks before connecting other devices.

Check LAN access, both Wi-Fi bands, DHCP and settings persistence after a restart. The build requests WireGuard, SQM, policy routing and ad blocking. These services still require configuration. The standalone dashboard preview is a simulation and is not bundled as a live management interface.

A successful boot does not establish GPON service. Confirm that the provider supports your ONT and can register it. Keep your original working ONT available until service has been verified.
