# Retro & Classic Games Collection

Ten free and open-source games for Windows, preloaded on a USB stick by
**Software Packaging Limited**. Each game is the official, unmodified release
from its own project.

This page records what is on the stick, the licence each game is under, and
where to get the complete source code.

## What's on the stick

| Game | Version | Licence | Official source |
| --- | --- | --- | --- |
| SuperTux | 0.7.0 | GNU GPL v3 | https://github.com/SuperTux/supertux |
| SuperTuxKart | 1.5 | GNU GPL v3 (assets CC-BY-SA) | https://github.com/supertuxkart/stk-code |
| Pingus | 0.7.6 | GNU GPL v3 | https://github.com/Pingus/pingus |
| Neverball (+ Neverputt) | 1.6.0 | GNU GPL v2 | https://github.com/Neverball/neverball |
| Enigma | 1.30 | GNU GPL v2 | https://github.com/Enigma-Game/Enigma |
| Rocks'n'Diamonds | 4.4.0.6 | GNU GPL v2 | https://git.artsoft.org/rocksndiamonds.git |
| Stunt Rally | 3.1 | GNU GPL v3 | https://github.com/stuntrally/stuntrally3 |
| Hedgewars | 1.0.0 | GNU GPL v2 | https://github.com/hedgewars/hw |
| Teeworlds | 0.7.5 | zlib-style; content CC-BY-SA 3.0 | https://github.com/teeworlds/teeworlds |
| Kiki the Nanobot | 1.0.3 | Public domain | https://kiki.sourceforge.net/ |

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
| SuperTux |  |  |
| SuperTuxKart |  |  |
| Pingus |  |  |
| Neverball |  |  |
| Enigma |  |  |
| Rocks'n'Diamonds |  |  |
| Stunt Rally |  |  |
| Hedgewars |  |  |
| Teeworlds |  |  |
| Kiki the Nanobot |  |  |

For more about verifying your stick, see
[Check your stick is genuine](../../README.md#check-your-stick-is-genuine) on
the main page.

---

This is an unofficial copy. It is not made, endorsed or supported by any of the
game projects named. All names are used only to identify the software supplied,
and we use no project logos. "Tux" is the mascot of the Linux kernel.
