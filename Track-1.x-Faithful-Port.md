# Track 1.x: Faithful port

**Goal:** the original game, running on modern machines, playing as it did.

1.x is a reasonably faithful port of the 1992 game, built from its decompilation. You get the same rules, dice, pictures, texts and music, and the same saving and loading. It runs natively on Windows, without DOSBox.

## What "faithful" means here

Keeping the original is the default, not a dogma.

- **Kept:** the game's rules and balance, including the original's bugs that change how the game plays. Fixing those is the job of 2.x. They are listed in [[Known issues and broken mechanics|Track-1.x-Known-Issues]].
- **Fixed:** technical faults. These are crashes, freezes, damage to the program's memory or to your game's records, and failures that came only from DOS.
- **Given a fixed value:** places where the original read whatever happened to be in memory. The port picks one fixed value and rolls no extra dice.
- **Decided by the owner:** a few cases where neither the original nor a plain fix gives a clear answer.

Every such difference is recorded with a number (PD-n) and listed in [[How v1.x differs from the original|Track-1.x-Deviations]].

## v1.0: Faithful Windows Port

Released. v1.0 is the whole game, from the title screen through captain creation, travel, ports, ship combat and boarding fights to the endings.

- Runs on Windows 10 and 11, x64. Nothing else needs installing: no DOSBox and no Visual C++ Redistributable.
- Needs your own copy of the game from GOG. It finds the GOG installation by itself and only reads from it.
- Keeps its saves in its own folder beside the program. It does not load the DOS game's saves, and the DOS game cannot load its saves.
- Made and tested for the GOG release only. Other releases of the DOS game have not been tried.

## Later 1.x versions

None are planned yet. Bug fixes to v1.0 would come as 1.x releases. New behaviour belongs to 2.x.

## Pages

- [[How v1.x differs from the original|Track-1.x-Deviations]]
- [[Known issues and broken mechanics|Track-1.x-Known-Issues]]
