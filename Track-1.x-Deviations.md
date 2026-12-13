# How v1.x differs from the original

*Part of [[Track 1.x: Faithful port|Track-1.x-Faithful-Port]].*

v1.0 plays as the DOS original plays in its GOG release. This page explains the kinds of difference there are and gives the main examples. The full list, with every item, is **[DEVIATIONS.md](https://github.com/mrrm-mrrm/SJ_port-public/blob/main/DEVIATIONS.md)** in the repository. If this page and DEVIATIONS.md ever disagree, DEVIATIONS.md is right.

Each difference has a number, PD-n, which DEVIATIONS.md names in brackets.

## Four kinds of difference

1. **Crashes, freezes and damage removed.** Most items fix a bug of the original that crashed or froze the game, or damaged its memory or your game's records. Example: talking after the last enemy has fallen no longer crashes the game with "Divide error" (PD-16).
2. **DOS-only things replaced.** The copy-protection question, floppy disks and DOS's drives are gone; saves live in the port's own folder. Example: PLAY GAME no longer asks for a word from the manual (PD-8).
3. **Fixed values where the original read stray memory.** Some rules read memory the original never set, so their results depended on whatever was there. The port gives each a fixed value and rolls no extra dice. Example: SPIRITUAL HAMMER always deals 2 damage (PD-28).
4. **The owner's decisions.** In a few cases neither the original nor a plain fix gives a clear answer, and the project's owner chose. Example: a lone sailor in a boarding shows the SQUAD STATUS box, not your first officer's items (PD-89).

Bugs of the original that change how the game plays, but do not crash it or damage your records, are **kept**. They are listed in [[Known issues and broken mechanics|Track-1.x-Known-Issues]], to be fixed in 2.x.

## How the port runs

These are not changes to the game, only to how it runs on Windows:

- The picture is the original's, scaled whole at 4:3 into a window you can resize. Alt+Enter switches full screen.
- Closing the window quits at once without saving, as Ctrl+Shift+Esc did.
- Music and effects play through the computer's default audio device. Without one, the game plays silent. `SOUND.CFG` is not read.

## The main differences, by area

### Keyboard and mouse

- With Num Lock on, Shift plus a numeric-keypad key can type the number instead of the key's other function (PD-61). A fix is planned for 2.x.
- Keys typed while the game's timer is paused appear within 0.2 seconds; the DOS game could hold them for seconds (PD-74).

### Starting a game

- PLAY GAME loads your last save, never asks for a floppy and, if that save is missing, opens the LOAD GAME list instead of freezing (PD-9).
- A missing or unreadable game file is named in a message instead of crashing the game (PD-26).

### Saves

- Saves live in the port's own save folder, which the game shows as `C:\SPELLJAM`. Only drive C: exists (PD-10, PD-11).
- The port's saves are its own files. It does not load the DOS game's saves, and the DOS game cannot load its saves (PD-12).
- A save that cannot be written completely says "SAVE FAILED." and changes nothing, where the original could end the program or keep half a save (PD-25).
- Saves named TEMP or DEFAULT are ordinary saves; the game no longer destroys them (PD-7, PD-60).

### Boarding fights

- Parley results 6 to 9, the surrender outcomes, end the fight as "both sides withdraw" (PD-1).
- Each sailor returns to his own place in the crew with his own items; sailors are no longer doubled or brought back to life (PD-5).
- Ammunition and charges used in a boarding stay used (PD-6).
- An undead figure destroyed with TURN UNDEAD stays destroyed (PD-58).
- An enemy spellcaster uses up the spells it casts, instead of casting its best spell turn after turn (PD-92).

### Space, ship combat and the crew

- Animations no longer stall at midnight (PD-14).
- Hit points your sailors lose in a ship fight stay lost; disengaging no longer restores them (PD-53).
- Several "Divide error" crashes and freezes around rams, shears and critical hits are gone (PD-67, PD-77, PD-78, PD-79).
- CARGO STATUS lists every line of your hold however long it gets (PD-76).

### Ports, shops and the tavern

- Your ship carries at most 110 sailors, those knocked out included (PD-68). The original let more join and then damaged the enemy crew's records.
- Buying lowers the stock of the line you bought, and selling restocks what you sold (PD-46, PD-47).
- A ship weapon or helm you buy works as itself, not as the previous one (PD-49, PD-50).
- Delivering a cargo job no longer throws away other cargo in your hold (PD-87).

### Trade, loot and missions

- A tribute hands over only the agreed share of cargo (PD-45).
- GET SHIP WEAPONS takes the weapon on the row you chose, and GET CARGO takes every cargo while there is room (PD-56, PD-42, PD-57).
- A ship mission remembers the planet it was given (PD-55).

### Values the original left to stray memory

- A thief's saving throw against spells starts at 15 and improves with level (PD-27).
- MIRROR IMAGE lasts the average of its dice (PD-29).
- Dexterity above 18 counts as 18 for armour class, and gives +3 to hit with missiles (PD-63, PD-31).
- Lists and screens that showed leftover text or numbers from memory now show "None", 0 or a blank (for example PD-65, PD-71, PD-85).

For everything else, see [DEVIATIONS.md](https://github.com/mrrm-mrrm/SJ_port-public/blob/main/DEVIATIONS.md).
