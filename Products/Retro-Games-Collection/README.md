# Retro & Classic Games Collection

Ten free and open-source games for Windows, preloaded on a USB stick by
**Software Packaging Limited**. Each game is the official, unmodified release
from its own project.

This page records what is on the stick, the licence each game is under, and
where to get the complete source code.

## What's on the stick

| Game | Version | Licence | Official source |
| --- | --- | --- | --- |
| SuperTux | 0.7.0 | GNU GPL v3 | https://supertuxkart.net/Download |
| SuperTuxKart | 1.5 | GNU GPL v3 (assets CC-BY-SA) | https://www.supertux.org/download |
| Pingus | 0.7.6 | GNU GPL v3 | https://pingus.seul.org/download.html |
| Neverball (+ Neverputt) | 1.6.0 | GNU GPL v2 | https://neverball.org/download |
| Enigma | 1.30 | GNU GPL v2 | https://enigma.nongnu.org/download.html |
| Rocks'n'Diamonds | 4.4.0.6 | GNU GPL v2 | https://www.artsoft.org/rocksndiamonds/download/ |
| Stunt Rally | 3.1 | GNU GPL v3 | https://sourceforge.net/projects/stuntrally/ |
| Hedgewars | 1.0.0 | GNU GPL v2 | https://www.hedgewars.org/download.html |
| Teeworlds | 0.7.5 | zlib-style; content CC-BY-SA 3.0 | https://www.teeworlds.com/?page=downloads |
| Kiki the Nanobot | 1.0.3 | Public domain | https://sourceforge.net/projects/kiki/ |

## Licences

Full licence texts are in the [LICENCES](LICENCES) folder:

- `GPL-2.0.txt`, `GPL-3.0.txt` — the GNU General Public License, versions 2 and 3
- `zlib-licence.txt` — the zlib-style licence (Teeworlds program code)
- `Creative-Commons-and-content-licences.txt` — CC-BY-SA content notes (SuperTuxKart and Teeworlds artwork/music)
- `Kiki-public-domain.txt` — public-domain note for Kiki the Nanobot

## Source code

Every game is free and open-source software. The complete source code for each
is available at its "Official source" link above. We will also supply the
source code on request — see [Source code](../../README.md#source-code) on the
main page.

## Check your stick is genuine

Every file we supply has a SHA-256 "fingerprint". To confirm your copy is the
genuine, untampered file:

1. Open **PowerShell** on Windows.
2. Run this, changing the path to the file on your stick (your stick is usually
   drive `D:` or `E:`):

   ```
   Get-FileHash "D:\SuperTux\<file>" -Algorithm SHA256
   ```

3. Compare the result to the matching row below. It should match exactly.

| Game | File | SHA-256 |
| --- | --- | --- |
| SuperTux 32bit | SuperTux-v0.7.0.1-win32.msi | 759B66CB2669B550AE40722A64C47FDDB63C11F03BB79329614ABCE9A50E058C |
| SuperTux 64bit | SuperTux-v0.7.0.1-win64.msi | 4B3891E8A2071FBEEA2218AFA481A532999E3E4609DCCDDCB1687E6289E45690 |
| SuperTuxKart 32bit | SuperTuxKart-1.5-installer-i686.exe | 9270BB5C5E8E798FDD436567CA3626F88949C54F20EACFD2DFDE4DAF81D9E899 |
| SuperTuxKart 64bit | SuperTuxKart-1.5-installer-x86_64.exe | A1260EBB73DD9DA13EC3E37F526F29E494B3B66C00C05FD70767B30A4497D95E |
| Pingus | Pingus-0.7.6.exe | F08E45A96A95F293767E7C2DBA98AE3FEEFD3A1D13E5C6461BCC8A111AA9618D |
| Neverball | neverball.exe | B91B39BC29A531C5E85D2ED2ABF802C2977D6B866F2E501A2D377C19B2D0AF3E |
| Enigma | Enigma-1.30-windows7and10.exe | 45C8AF9E80E58ABC4A894B5C2E8F4662CD04F95D20DB371A52056DEBF69E85F0 |
| Rocks'n'Diamonds 32bit | rocksndiamonds-4.4.2.4-win32-setup.exe | 7FF9BF1FE155554458A65EFE1D95D82E6D3038D1C57B81C52463256FA5E84C32 |
| Rocks'n'Diamonds 64bit | rocksndiamonds-4.4.2.4-win64-setup.exe | 5AB183576E626D711765E923A377664E7BE0ECC09A31B2EBEA739C2809EAAD11 |
| Stunt Rally | Stunt Rally-3.3-installer.exe | B940C1C55CD3B7CFCF98383B0B77757E6F91E71E0B989DC329B2EE49F4730AED |
| Hedgewars | Hedgewars-1.0.0.exe | CBBDBFCC560313234D08C8D445A8E81137E958DC7B4A67802671AA6407B5BA83 |
| Teeworlds 32bit | teeworlds.exe | 46986EB88BC313FC93FCEEFF4D228C5D64929C1775AAE4D0746E6E02137B889A |
| Teeworlds 64bit | teeworlds.exe | 5AB62AEFE62B75EEBC4F849C0773CAECB4A051EA930FA95C8384885C248DDA04 |
| Kiki the Nanobot | kiki-1.0.2.exe | 2F68D8AB11A67D3B26F56F052323FBAFD314471FE566A13D4CF8FF2F5955857F |

For more about verifying your stick, see
[Check your stick is genuine](../../README.md#check-your-stick-is-genuine) on
the main page.

---

This is an unofficial copy. It is not made, endorsed or supported by any of the
game projects named. All names are used only to identify the software supplied,
and we use no project logos. "Tux" is the mascot of the Linux kernel.
