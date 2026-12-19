# ShredOS

| | |
|---|---|
| **Product** | ShredOS — bootable secure disk eraser (runs the nwipe wiping tool) |
| **Version** | [your exact version string — e.g. `v2025.11_28_x86-64_0.40` (nwipe 0.40)] |
| **Official website** | https://github.com/PartialVolume/shredos.x86_64 |
| **Downloaded from** | https://github.com/PartialVolume/shredos.x86_64/releases (official) |
| **Download date** | 19/12/2026 |
| **Licence** | Collection — predominantly GPL-2.0 (Linux kernel, nwipe, disk utilities); ShredOS's own build scripts MIT — full GPL-2.0 text in [`LICENCES`](LICENCES/) |
| **Stick type** | Bootable stick |
| **Security updates** | N/A — single-purpose live tool, not a persistent OS; ship the latest release |

> ⚠ **WARNING — THIS PERMANENTLY ERASES DRIVES.** ShredOS exists to wipe disks. When you run it, it irreversibly destroys all data on whichever drive you select — **there is no undo and no recovery.** Before using it, disconnect any drives you want to keep, and double‑check you have chosen the correct target drive. Use entirely at your own risk.

## What is on the stick

| File | SHA-256 checksum |
|---|---|
| shredos-2025.11_32_x86-64_v0.43.1_20261010.iso | D0FFB8D7B346289DB93094DBF1D2A64692B7F7CB179CC1CA76B74FDFFBAC1414 |

The image is exactly as published by the ShredOS project, without changes. Because this is a bootable image written directly to the stick, no extra files are added to it; the licence texts are included inside the image. ShredOS's release notes publish checksums you can verify against. To check your copy, see [Check your stick is genuine](../../README.md#check-your-stick-is-genuine).

## Source code

ShredOS and the tools it bundles are free/open-source software. The complete corresponding source code is published on GitHub:

- ShredOS (build system and image): https://github.com/PartialVolume/shredos.x86_64 (at the matching release tag)
- nwipe (the wiping engine, GPLv2): https://github.com/martijnvanbrummelen/nwipe

This version is also covered by our written offer: see [Source code](../../README.md#source-code) for how to request it.

## Trademark notice

"ShredOS" is the name of an open-source project by its developer (PartialVolume); "nwipe" is developed by Martijn van Brummelen. This is an unofficial copy, not made, endorsed or supported by those projects. We use the names only to identify the unmodified software supplied, and we use no logo.
