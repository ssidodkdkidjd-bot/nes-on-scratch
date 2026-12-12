# NES on Scratch: Loader v18

An editable NES emulator built from standard Scratch blocks and the built-in Pen extension. Open the `.sb3` in Scratch or TurboWarp. TurboWarp is recommended for better speed and sound.

**AI disclosure:** This emulator and its ROM converter were made entirely with AI.

## Play

1. Open `NES_in_Scratch_loader_v18.sb3` in Scratch or TurboWarp and click the green flag.
2. Open `NES_ROM_to_Hex_v9.html` in a browser. Select your own uncompressed `.nes` file (up to 1 MiB). Copy the hex or download it as a text file. The converter runs offline and does not upload anything.
3. Name the game, paste the hex into the loader, and press Enter. The download starts with an empty library. Keep the old `.sb3` and re-add your ROMs when upgrading.
4. Save the `.sb3` after changing the library. Don't share a saved project that contains your ROMs.

| NES controls | Player 1 | Player 2 |
|---|---|---|
| Direction pad | Arrow keys | W/A/S/D |
| A / B | Z / X | K / J |
| Start / Select | Enter / Space | T / G |

Player 2 works with games that read a second NES controller. These are keyboard controls, not touch controls or gamepad support.

While playing, press **P** to pause or resume, **F** to step one frame while paused, **R** to restart from power-on, **U** to mute or unmute, and **M** to return to the library.

In the library, enter a game number to play. Use **A** to add, **N** or **P** to page, **I** plus the game number (like `I2`) to inspect the cartridge header, **R** plus the number to rename, **D** plus the number to delete after confirmation, or **H** for help.

## Opposite keyboard directions

Type **O** in the library to turn opposite-direction filtering on or off for both players. With filtering on, holding Left and Right together sends neither, and holding Up and Down together sends neither. Diagonals and the other buttons still work. Filtering is off by default; save the `.sb3` to keep your choice. No key bindings changed.

## Move battery saves to a new project

The library shows `*` beside entries with a battery save. Type **H** for save instructions and controls.

1. In the old project, save in-game, press and release **M**, then save the `.sb3`.
2. In the new loader, add the same ROMs and save its `.sb3`. The ROMs must match exactly, but game names and order can differ.
3. Download and open `NES_Battery_Save_Transfer.html` from the release assets. Select both projects, pick the saves to copy, and download a new project copy. Existing saves are not selected by default, and replacing any of them requires confirmation. Neither original file is changed. The page works offline.
4. Open the new copy and check your saved progress before deleting either original. The new copy has your ROM library, so do not share it.

## Battery saves introduced in v15

Standard iNES MMC1 and MMC3 cartridges (mappers 1 and 4) with the battery bit set can keep up to 8 KiB of game save data per library entry. Use the game's own save option, press **M** and release it to return to the library, then save your `.sb3` file. Reopen that file and choose the same game to continue. **R** also preserves battery RAM when restarting the game. Closing without returning to the library and saving the project may lose recent progress. Deleting a library entry also deletes its save.

This is not a save-state feature. NES 2.0, MMC3 multicarts, other mappers, flash and EEPROM saves are not covered by this release. 

## Mapper and renderer changes carried forward from v14

Loader v14 adds 16 mapper IDs: 16, 18, 19, 21, 22, 23, 24, 25, 26, 37, 44, 45, 47, 73, 76 and 85. That covers the Konami VRC2/VRC4/VRC6/VRC7 boards, Namco 163, Jaleco SS88006, Bandai FCG, NAMCOT-3446, VRC3 and four MMC3 multicarts. The 66 accepted IDs are:

0, 1, 2, 3, 4, 7, 9, 10, 11, 13, 15, 16, 18, 19, 21, 22, 23, 24, 25, 26, 30, 32, 33, 34, 37, 38, 44, 45, 46, 47, 58, 61, 65, 66, 69, 70, 71, 72, 73, 75, 76, 78, 79, 85, 87, 88, 89, 92, 93, 94, 97, 101, 107, 113, 133, 140, 145, 146, 152, 154, 177, 180, 184, 206, 232 and 241.

v14 is also faster: the frame renderer no longer copies a 61,440-entry framebuffer every frame, background and sprite pixels are decoded with a byte-reversal table instead of per-pixel division, and unbanked CHR and program reads take a shorter path.

## NES 2.0 board variants in v17

Loader v17 and Converter v9 accept submappers 1 and 2 for UxROM (2), CNROM (3), AxROM (7) and Color Dreams (11). Submapper 1 writes the value from the CPU directly. Submapper 2 uses the bitwise AND of that value and the PRG ROM byte visible at the write address before the bank switch. Old iNES files and submapper 0 retain the previous behavior. There are still 66 mapper IDs; no size limits changed.

The board behavior follows the [NES 2.0 submapper specification](https://www.nesdev.org/wiki/NES_2.0_submappers). Generated cartridges checked bank writes, AxROM mirroring, reset and header validation. No commercial games were tested.

## Cartridge support

Mapper 61 includes NES 2.0 submapper 1. Mapper 133 handles the Sachen 72008 latch variant. Mapper 177 handles default mirroring control with one 8 KiB work RAM bank. Mapper 241 covers basic BNROM-style banking. Mapper 15 permits always-writable CHR RAM and work RAM for mapper hacks. Jaleco 72/92 speech and educational cartridge speech are not emulated. NTSC timing only.

VRC2/VRC4 mappers 21, 23 and 25 follow the NES 2.0 submapper for board address wiring when one is given. VRC6 (24/26), VRC7 (85) and Namco 163 (19) expansion audio chips are not emulated; their games run without the extra voices. Bandai FCG (16) EEPROM saves are not kept. Mapper 73 needs a CHR-RAM cartridge. Mapper 19 nametable banking is approximated with the standard mirroring modes. Mappers 37, 44, 45 and 47 are MMC3 multicarts with an outer bank register.

Mapper 69 retains three Sunsoft 5B voices mixed with the four base NES audio channels. The playback is sample-based, and audio can stutter in stock Scratch. It is not cycle-accurate. No DPCM playback.

## Test scope and source

The mapper tests use generated cartridges with recognizable data in each bank, CPU boot markers, and no game data. They verify boot, mapped reads, mapper writes, IRQ latches and reset in the stock Scratch VM and compiled TurboWarp. For v15, generated MMC1 and MMC3 cartridges were used to check battery save persistence through reset, library changes and saving and reopening the `.sb3`. Tests ran with the TurboWarp VM interpreter and compiler. A rendered synthetic test matched v14 pixel for pixel at the same frame. The two controller ports were checked for independent serial reads. Tests do not establish commercial compatibility, cycle accuracy, or mobile support. No commercial games were tested.

The `.sb3` is the complete editable source. The v18 Scratch project JSON in the repository contains the same project data extracted for reading. No ROMs are included in either download.
