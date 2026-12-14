# LibreOffice (PDF editing with LibreOffice Draw)

LibreOffice is a free and open-source office suite. This stick is prepared by
**Software Packaging Limited** and supplies the official, unmodified LibreOffice
installer; LibreOffice Draw is used to open and edit PDF files.

This page records the licence LibreOffice is distributed under and where to get
the complete source code.

We supply the Windows and macOS versions.

## Version

- **Version supplied:** 2.5.6  (the stable release downloaded from libreoffice.org)
- **Official website:** https://www.libreoffice.org

## Licence

LibreOffice is distributed under the **Mozilla Public License, version 2.0
(MPL-2.0)**. A full copy of the MPL-2.0 is in the [LICENCES](LICENCES) folder
(`MPL-2.0.txt`).

LibreOffice is a large project that also includes third-party components under
other compatible open-source licences (for example LGPL and Apache). The
official installer ships a complete licence and credits file listing these;
it is installed alongside the program.

## Source code

LibreOffice is free/open-source software. The complete corresponding source for
each release is published by The Document Foundation at:

- https://www.libreoffice.org/download/download-libreoffice/ (choose "Download the Sourcecode" — e.g. `libreoffice-<version>.tar.xz`)

We will also supply the source code on request — see the insert card included
with the stick.

## Check your stick is genuine

Every file we supply has a SHA-256 "fingerprint". To confirm your copy is the
genuine, untampered file:

**On Windows** — open **PowerShell** and run (changing the path to the file on
your stick):

```
Get-FileHash "D:\LibreOffice\<installer file>" -Algorithm SHA256
```

**On a Mac** — open **Terminal** and run:

```
shasum -a 256 /Volumes/<stick>/LibreOffice/<installer file>
```

Compare the result to the matching row below. It should match exactly.

| File | SHA-256 |
| --- | --- |
| Windows installer 32 / 64 BIT - LibreOffice_26.8.3_Win_x86-64.msi | 0E6918C273EABBDBBD800EE0DACBBF130A14C13C2E4CEC861B06DD59E015BF94 |
| Windows installer ARM64 - LibreOffice_26.8.3_Win_aarch64.msi | E182F109FF760207BA5B975331916405DAAFA669F7109E1235CDC2EB25465C6C |
| macOS installer (.dmg) - LibreOffice_26.8.3_MacOS_x86-64.dmg | B9D0061AF6F447C2AA3A866A11A77D66E56FE1B7CBD7020442ADE7A92A3A6F6B |
| macOS installer (.dmg) - LibreOffice_26.8.3_MacOS_aarch64.dmg | 66524A2350123AB7DFD48C76BE86F3E8E371FB2E2ACB606CD0E734E9AA455454 |
---

This is an unofficial copy. It is not made, endorsed or supported by The
Document Foundation. "LibreOffice" and the LibreOffice logo are trademarks of
The Document Foundation; the name is used here only to identify the unmodified
software supplied, and we use no logo.
