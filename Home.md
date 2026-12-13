# SJ_port

SJ_port is a native Windows port of *Spelljammer: Pirates of Realmspace*, the DOS game by SSI and Cybertech from 1992. It is written in C on top of SDL3 and runs on Windows 10 and 11 (x64) without DOSBox. It plays the game's own files from your GOG copy, which you need to own, and never changes them.

SJ_port is an unofficial fan project, free of charge, and its own code is released under CC0 1.0. It contains none of the original game's files. Legal notice: [NOTICE.md](https://github.com/mrrm-mrrm/SJ_port-public/blob/main/NOTICE.md). How to install and play: [README.md, Playing](https://github.com/mrrm-mrrm/SJ_port-public/blob/main/README.md#playing).

**Current version: v1.0, the Faithful Windows Port.** The whole game, from the title screen to the endings, with the original's rules, pictures, texts and music.

## What was done

The work had two parts.

**1. A decompilation of the original.** The game is three DOS programs: SJ.EXE (title and captain creation), SF3.EXE (travel, ship combat, ports, saving) and OTC.EXE (the boarding fight). A separate project decompiled all three into readable C. It is functional, not byte-matching: it says what each function does, rather than rebuilding the original bytes.

- All 3,119 functions of the three programs are named, and about 91 % of them are fully typed.
- Every data file format is specified, and each has a decoder that rebuilds the game's files byte for byte.
- The behaviour was checked against traced runs of the original game in DOSBox-X.
- The original's bugs are recorded as they are, not fixed. That makes the decompilation a reference for what the game really does.

**2. The port, built from that reference.** The port follows the original's behaviour, not its code.

- The three DOS programs are merged into one Windows program. The game no longer starts one program after another to switch between space and a boarding fight.
- Everything DOS did is rebuilt on SDL3: the screen, keyboard and mouse, the timer, the OPL3 music (played through the Nuked-OPL3 emulator) and the files and saves.
- The game was brought up in twelve slices, in a fixed order. Each slice was tested against the original before the next one started, from the platform layer up to the boarding fight and the music.

## How it was done

The decompilation and the port were built with AI coding agents (Claude Code), directed and reviewed by the project's owner.

The work followed a staged process driven by documents. For each part of the game, the agents wrote in turn a vision, requirements, a game design, a technical architecture and an implementation plan. A separate agent reviewed each document before the next stage began. The code was then written one task at a time, and an independent review agent checked each task before it was accepted.

Two habits kept the port honest:

- **Every deviation is a recorded decision.** When the port plays differently from the original, the difference has a number (PD-n) and a reason. The player-visible ones are listed in [DEVIATIONS.md](https://github.com/mrrm-mrrm/SJ_port-public/blob/main/DEVIATIONS.md).
- **The original is the test.** Besides ordinary unit tests, the port's results were compared with the original's own: scripted runs of the DOS game, saves taken field by field, and traces of which functions ran. Mutation audits then checked that the tests would catch a broken rule.

## Four tracks

The project is planned as four tracks. Each major version number is a track with its own goal, and each builds on the one before.

| Track | Goal | Status |
|---|---|---|
| [[1.x Faithful port|Track-1.x-Faithful-Port]] | The original game on modern machines, playing as it did | v1.0 released |
| [[2.x Modernized port|Track-2.x-Modernized-Port]] | The original's content on a modern design, with its broken mechanics fixed and better ease of use | Planned |
| [[3.x Lore-friendly expansion|Track-3.x-Lore-Friendly-Expansion]] | New content from official Spelljammer sources, true to the lore and the tabletop game | Future |
| [[4.x Beyond the tabletop|Track-4.x-Beyond-the-Tabletop]] | Mechanics bound by neither the 1992 game nor the tabletop rules | Future |

From 2.x on, the 1992 game is a platform to build on rather than something to preserve. The aim is a computer version of the Spelljammer tabletop game as it could be.

## Links

- [Releases](https://github.com/mrrm-mrrm/SJ_port-public/releases): download the port.
- [[How v1.x differs from the original|Track-1.x-Deviations]] and [[Known issues and broken mechanics of v1.x|Track-1.x-Known-Issues]].
- [Issues](https://github.com/mrrm-mrrm/SJ_port-public/issues): report a bug.
- [CONTRIBUTING.md](https://github.com/mrrm-mrrm/SJ_port-public/blob/main/CONTRIBUTING.md): how pull requests are handled.
