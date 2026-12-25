# Houkago Shounen (DS) English translation v1.0

An unofficial fan translation patch for **Houkago Shounen: After School Boy** (Houkago Shounen / 放課後少年).
It contains only the changes to the game's files, not the game. You need your own copy of
**Houkago Shounen (Japan)** (NTR-YHGJ-JPN), the No-Intro version.

Houkago Shounen is an adventure game from Konami, released in Japan in 2008 for the Nintendo DS. It is the mid-1970s, and sixth-grader Osamu has one last month of afternoons in the small town of Showa-cho before his family moves away. He talks with his classmates, collects sweets, menko and milk caps, and plays car-eraser races, car-eraser sumo and menko against his friends. This release has the full game in English.

The mid-1970s. Osamu is in the sixth grade in Showa-cho, a small town of shrines, paddy fields and a sweet shop run by Granny. His father's job transfer means the family will move away at the end of the first term, and the grown-up Osamu looks back on those last weeks. Every afternoon after school is his to spend. He can go to the secret base with the gang, walk home with the girls in his class, visit the sick boy who paints, or stay home with his little sister. Who he grows close to decides how the summer ends.

**[Download the patch (v1.0)](https://github.com/suddenlythis/houkago-shounen-ds-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the logo redrawn in English">
</p>

## Progress

Version 1.0: the whole game in English, from the story and its endings to the menus, the collections, the minigames, the name entry, the maps and the credits.

| Area | Status | Details |
|---|---|---|
| English text system | Done | Two English letters are drawn in each of the game's 12-pixel cells with proportional spacing, and the line limit was raised, so a line holds up to 50 letters |
| Story | Done | Every scene, every choice and every ending, and the tutorial messages |
| Menus and system text | Done | The title menu, file select, name entry, the in-game menu, items, Friend Notes, the album, the collections, records, the clock, save and load |
| Minigames | Done | The rules, tips and match screens of the car-eraser race, car-eraser sumo and menko |
| Names | Done | Items, sweets, cars, menko, milk caps, places, ranks and collector cards |
| Pictures with text | Done | The title logo, the menu icons, the maps, the windows and bars, the calendars, the collector cards and the staff roll |
| Tested on | DeSmuME | |

## About the game

| | |
|---|---|
| Released | 31 January 2008, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | Konami |
| Developer | Konami Digital Entertainment |
| Concept and characters | Kenji Kogami |
| Scenario supervisor | Kenji Terada |
| Development assistance | Will Co., Ltd. |
| Platform | DS |
| Product code | NTR-YHGJ-JPN |

It was never released outside Japan.

The mid-1970s. Osamu is in the sixth grade in Showa-cho, a small town of shrines, paddy fields and a sweet shop run by Granny. His father's job transfer means the family will move away at the end of the first term, and the grown-up Osamu looks back on those last weeks. Every afternoon after school is his to spend. He can go to the secret base with the gang, walk home with the girls in his class, visit the sick boy who paints, or stay home with his little sister. Who he grows close to decides how the summer ends.

## Screenshots

| | |
|---|---|
| ![The opening. The grown-up Osamu looks back](screenshots/02_opening.png) | ![Choosing a data file](screenshots/03_file_select.png) |
| ![Name entry, with the new Aa page for English letters](screenshots/04_name_entry.png) | ![Ms. Kiyomi ends the last lesson of the day](screenshots/05_homeroom.png) |
| ![Kaoru and Atsushi, talking across her desk](screenshots/06_classmates.png) | ![The boys keep their secret base a secret from Kaoru](screenshots/07_secret_base.png) |
| ![How to move and talk](screenshots/08_tutorial.png) | ![A choice at the secret base](screenshots/09_choice.png) |
| ![Granny outside Arare-ya, with the town map on the top screen](screenshots/10_town_map.png) | ![The in-game menu](screenshots/11_menu.png) |
| ![The item list, each with its own note](screenshots/12_items.png) | ![Friend Notes, where classmates can also be renamed](screenshots/13_friend_notes.png) |
| ![The photo album](screenshots/14_album.png) | ![The menko collection, with the stats of each card](screenshots/15_menko_collection.png) |
| ![The rules of the car-eraser race](screenshots/17_race_rules.png) | ![A car-eraser race on the desk](screenshots/18_race.png) |
| ![The rules of menko](screenshots/19_menko_rules.png) | ![Saving the day's memories](screenshots/20_save.png) |

## How to patch

Short version: patch your `Houkago Shounen (Japan).nds` with the `.xdelta` file and open the result
in a Nintendo DS emulator such as DeSmuME or melonDS, or a flashcart in a DS.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Start a new save file too.

## About this translation

- The script keeps the tone of the original. Funny, scruffy kid talk in the foreground, and the plain, wistful voice of the grown-up Osamu in the narration.
- There are no Japanese honorifics. Nicknames and the way the kids speak carry the relationships instead.
- Names are given name first and keep their Japanese forms, such as Osamu, Atsushi, Kazu and Kaoru. The game still lets you rename them.
- Period things stay period. Milk caps, menko, car erasers and a radio-cassette are what they were in the 1970s, and sweets keep their Japanese names where there is no English one.
- You can type names on the new Aa page. The dream you type is quoted in dialogue, so a short noun such as Pilot reads best.
- Song titles on the radio are given in their usual romanised form.
- The staff names in the credits are romanised from kanji without an official reading, so a few may differ from how the person writes it. The singer on the concert poster is partly cut off in the original and is a best guess.

## What is in English

- Every scene, every choice and every ending.
- The title menu, file select and name entry, with an Aa page for English names.
- The in-game menu, items, Friend Notes, the album, the collections, the records and the clock.
- The minigame rules, tips and match screens.
- Item, sweet, car, menko, milk cap, place and rank names.
- The title logo, the menu icons, the maps, the windows, the calendars and the collector cards.
- The staff roll.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- Two English letters are drawn in each of the game's character cells, with proportional spacing, so a line holds more than twice as many letters.
- The title logo was redrawn in English as After School Boy, in the style of the original.
- The title screen has the English credit directly above the copyright line, in the same style.
- The pictures with text listed above were redrawn in English in the style of the original.
- The game's banner, the title shown in the DS menu, is in English.

## Not translated

- The shop signs, posters and other scenery inside the background pictures. They stay Japanese as part of the period setting.
- The milk cap and candy wrapper designs, for the same reason.
- The hiragana and katakana pages of the name entry are still there, next to the new Aa page.
- The Konami logo.

## Known issues

- A save file made with the Japanese game loads, but the names stored in it show wrongly. Start a new save file.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English. |

---

This is an unofficial, non-commercial fan work. Houkago Shounen and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
