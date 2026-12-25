# Installing Houkago Shounen: After School Boy, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Houkago Shounen (Japan)** (NTR-YHGJ-JPN), the No-Intro version.

## What you need

- The Japanese game as in the No-Intro version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Houkago Shounen (Japan).nds` | 67,108,864 bytes | `56e78a9664c8f644630b73d5e1f38fe8b1ddab45` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A Nintendo DS emulator such as DeSmuME or melonDS, or a flashcart in a DS.

## What is in the zip

| File | What it is |
|---|---|
| `HoukagoShounen-EN-v1.0.xdelta` | The patch |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Houkago Shounen (Japan).nds`
2. XDelta patch = `HoukagoShounen-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Houkago Shounen (English).nds`.

### With the command line

```
xdelta3 -d -s "Houkago Shounen (Japan).nds" "HoukagoShounen-EN-v1.0.xdelta" "Houkago Shounen (English).nds"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Houkago Shounen (English).nds` | 67,108,864 bytes | `2ed7cf9c7e7e71c4013800fa8a6ecf10a24b9d9e` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Start a new save file too.
- A save file made with the Japanese game loads, but the names stored in it show wrongly. Start a new save file.

## Problems

- "The patch does not apply" or a checksum error: your file is not the No-Intro version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
