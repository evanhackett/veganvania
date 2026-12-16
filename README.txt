                           V E G A N V A N I A
                    Version 1.0  /  Taper Lines Ship
                 Castlevania III: Dracula's Curse (USA)
                         Nintendo Entertainment System

Break a wall and find a carrot. This patch replaces the pork chop with
an orange carrot with green leaves. The locations and healing effect
are unchanged. The archive contains this guide and Veganvania.ips.
You supply the original game.

WHAT YOU NEED
-------------
A clean US .nes dump of Castlevania III: Dracula's Curse, including
its 16-byte iNES header, and an IPS patcher that supports ROM expansion.
Check the whole file, including the header, against these values.

  Size      393,232 bytes
  CRC32     7CF70CDE
  SHA-256   085ec6395681c7ebfda19c2986069c21a3d27738cc61ada76249de70a07ed7d3

IPS cannot verify the input for you. If the checksum differs, stop and
check your dump. Another region, a headerless file or an earlier hack
will produce the wrong result. This patch includes all previous fixes
selected for the release. Apply it only once.

HOW TO PATCH
------------
1. Extract the ZIP. Keep your original ROM safe and make a working copy.
2. Open an IPS patcher. Choose the option to apply an existing patch.
3. Select Veganvania.ips as the patch and the working copy of the clean
   US .nes file as the source. Keep its header. Allow the file to expand.
4. Save the result as Veganvania.nes. If your patcher edits the source
   in place, rename the patched working copy. Check the result below.
5. Open the patched .nes file in an emulator that supports MMC5 (mapper 5).
   Start a new game. No graphics pack, script or cheat is required.
   Keep the IPS in a separate folder if your emulator auto-applies patches.

  Patched file size    524,304 bytes
  Patched CRC32        4B9476D1
  Patched SHA-256
  7cc7e8a379447a6424c4c6b277646b55b70d5875c213796b8eb3f66bf43d2a46

  Veganvania.ips SHA-256
  dd51da0450791dde28472ed423fffb42f504e5ceecc6813cd95396818e450786

To check a file, substitute its name in one of these commands.

  Windows PowerShell   Get-FileHash -Algorithm SHA256 "game.nes"
  macOS                shasum -a 256 "game.nes"
  Linux                sha256sum "game.nes"

If the game will not start, verify the sizes and hashes, check for a
second automatically applied patch, and try a fresh boot without an old
save state. The expanded game uses 256 KiB of PRG and 256 KiB of CHR.

KNOWN ISSUES
------------
* The NES can display only eight sprites per scanline. In busy scenes
  parts of the carrot or other sprites may flicker or lose detail.
* In Murky Marshes 4-02, a bat can briefly lose its colored outline
  while the carrot is visible. Restoring it on alternate frames made
  it flicker more, so this release keeps the steadier version.
* In Ship of Fools 4-0D, small gaps may remain in a skeleton's sword
  outline or in wall debris. Compared with the previous build, Sypha's
  attack pose appeared one frame earlier in one sequence, and a few
  pixels near Alucard's head differed during a character change.
* If every safe color arrangement is unavailable, the leaves can
  temporarily lose their green color. This fallback never occurred
  in the recorded tests, but other play sequences are possible.

TESTING
-------
Tested in Mesen with the standard sprite limit and no graphics pack.
All 88 scripted pickups succeeded across Trevor, Sypha, Grant and
Alucard. Another 14 tests covered waiting and character changes.
No palette fallback occurred in 17,352 tested carrot frames. The
tests used room setups and recorded inputs. Physical NES hardware
and flash cartridges have not been tested.

Unofficial fan patch. The original game is required and is not included.
