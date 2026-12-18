# ClamAV 1.5.5

| | |
|---|---|
| **Product** | ClamAV (open-source antivirus engine) |
| **Version** | 1.5.5 (latest stable) |
| **Official website** | https://www.clamav.net |
| **Downloaded from** | https://www.clamav.net/downloads (official) |
| **Download date** | 18/12/2026 |
| **Licence** | GPL-2.0 — full text in [`LICENCES`](LICENCES/) |
| **Stick type** | Application stick |
| **Security updates** | Yes — current stable release. Virus signature updates download over the internet via `freshclam`. (The 1.5 line is non-LTS, so no fixed end-of-life date is published yet.) |

**About ClamAV:** ClamAV is an antivirus scanning *engine*. On Windows it is run from the command line (for example `clamscan` and `freshclam`); by default it does not provide a real-time background shield or a graphical interface, and it needs an internet connection to download up-to-date virus signatures. It is a scanning toolkit, not a "set-and-forget" antivirus suite.

## What is on the stick

| File | SHA-256 checksum |
|---|---|
| [ClamAV Windows installer —  clamav-1.5.5.win.win32.msi] 
   | 49CCDDE4B1FC313FE3EE0AC2F6C5EA3427ACD12AC459BACA6F1A51438897381D
 |

The files are exactly as published by the ClamAV project (Cisco), without changes. The project also publishes a signature file (`.sig`) for the source tarball, so the download can be GPG-verified as well. To check your copy, see [Check your stick is genuine](../../README.md#check-your-stick-is-genuine).

## Source code

ClamAV is free/open-source software. The complete corresponding source code for this version is published by the ClamAV project (Cisco Talos):

- On GitHub, at the `clamav-1.5.5` release tag: https://github.com/Cisco-Talos/clamav
- As a signed source tarball (`clamav-1.5.5.tar.gz` + `.sig`): https://www.clamav.net/downloads

This version is also covered by our written offer: see [Source code](../../README.md#source-code) for how to request it.

## Trademark notice

"ClamAV" and the ClamAV logo are registered trademarks of Cisco Systems, Inc. This is an unofficial copy, not made, endorsed or supported by Cisco or the ClamAV project. We use the name only to identify the unmodified software supplied, and we use no logo.
