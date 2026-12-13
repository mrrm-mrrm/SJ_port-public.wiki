# Known issues and broken mechanics of v1.x

*Part of [[Track 1.x: Faithful port|Track-1.x-Faithful-Port]].*

v1.0 plays as the 1992 game did, and that includes the original's mistakes. This page lists what is known to be wrong:

1. [Broken mechanics kept on purpose](#broken-mechanics-kept-on-purpose): rules the original gets wrong, which v1.0 keeps so the game plays as it did.
2. [Stand-in values](#stand-in-values): rules where v1.0 had to pick a value because the original's was undefined.
3. [Designed but never reachable](#designed-but-never-reachable): content the original built but no button reaches.
4. [Known issues of the port](#known-issues-of-the-port): limits and open points of the port itself.

Faults that crashed or froze the game, or damaged your records, are not here: v1.0 fixes them, and [[How v1.x differs from the original|Track-1.x-Deviations]] lists the fixes.

The 2.x track is planned to fix sections 1 to 3, each either as the original's code or data evidently meant, or by the AD&D 2nd edition rules the game follows. See [[Track 2.x: Modernized port|Track-2.x-Modernized-Port]].

## Broken mechanics kept on purpose

### Characters, crew and levels

- Constitution 18 and 19 add 10 and 20 hit points a level: the game reads past the end of its table.
- A LICH of level 26 to 30 (the citadel's leader can be one) takes its THAC0 from the wrong table.
- A level gained does not reach the bridge positions until you assign the officers again.
- A spell your character already knows counts as a failed try at learning it.
- From prestige 28 the rank reads INFAMOUS; the ranks WELL KNOWN to HERO never show.
- Strength 18 in a class or race that gets no exceptional strength keeps an exceptional strength left over from before, and it counts in boarding fights. Captain creation's officers start as copies of the captain, so they keep a warrior captain's.
- An officer you recruit takes the captain's gender, a fixed name and the dead officer's race and alignment, and his level is the average of the old and the new.
- Hiring sailors is free; BUY A DRINK takes only 1 GP.
- Assigning an officer always costs a spare sailor.
- ESC in ASSIGN CREW keeps the changes you made.
- A full list replaces its last entry instead of refusing: the 16th item a character takes, or the 15th point of interest.
- A new captain keeps the port ledgers' dates and chances from the previous game.
- The crew table holds 10 officers and 110 sailors, though the tavern lets more serve. v1.0 caps the sailors at 110 (PD-68); 2.x is planned to lift the cap.

### Travel, time and air

- The clock has 61-minute hours and 25-hour days, and some of its counters wrap around.
- The day count ignores the year: a new year brings 365 encounter rolls at once and a full heal.
- The forced extra day never counts.
- Objects in a neighbouring map cell are drawn in the wrong place.
- Every encounter moves your ship to the corner of its map cell.
- Orbits count 1440-minute days and 60-minute hours, unlike the clock.
- When ships are grappled, the enemy's air counts double while yours is good.
- A weapon fired late in an hour stays unready for about an hour.

### Ship combat

- A shot takes its arc, position and target mode from the wrong weapon slot.
- Small arms: the hit test is inverted; the enemy's volley depends on your spare crew and free slots and always does 1–6 damage; your hits use the enemy's damage value.
- Shot impacts: your deflected shots still hit; the enemy's hits roll your weapon's damage; your weapon breaks by the enemy weapon's durability; the weapons target mode only ever hits the first weapon; a hit on the enemy's crew is reported as one on yours.
- Your grappling lines never stop the enemy ship from speeding up.
- The enemy's ram boards using a leftover percentage.
- A crash that breaks the enemy's smaller ship hurts your crew.
- Critical damage to the rigging first makes a ship turn faster; its effect on the enemy's crew uses your crew's count.
- Ships in normal flight move one point faster than their speed.
- The ram helm's dead band works only to port.
- Shots can touch across map cells.
- The ram's aim favours a worse helmsman and errs only to starboard.
- The STAR OF GLYTH names two weapons that no item file holds.

### Encounters, the parley in space and loot

- Two kinds of captain always carry cargo, from a value read past the end of a table.
- Cheap cargo in bulk weighs 1 pound.
- Two kinds of captain never get ship options, and the KARPRI's table never gives two of its results.
- A neogi mission ship's type is overwritten, and one kind of captain reuses a dice roll.
- A mission ship's tactics and identity are set only when you have a lookout.
- A tribute offer quotes your gold; accepting a demand for gold also hands over cargo; cargo priced 0 never moves.
- GET SHIP WEAPONS counts a fixed amount of space and ignores the weapon's weight.
- Loot items you keep go only to the captain, and are lost without a message when he is full.
- A derelict's helm and weapons come back for the loot.
- In story stage 7 every loot sets the story trigger.
- The hail in story stage 6 does not stop the boarding.

### Ports, shops, trade and missions

- Refusing taxes confiscates all your gold and cargo, and the debt stays.
- The ten-gold loan charges interest though you took no loan, at your first visit to every port.
- The crew's wages count dead sailors, so a short payment can take the sailor count below 0, or make sailors join instead of leave (v1.0 limits this: PD-68, PD-84).
- The temple charges healing per point you type; its BLESS does nothing; RAISE DEAD on a character with Constitution 1 or less takes the gold.
- Market prices are divided by the percentage, and the enemy's are inverted, both down to negative prices.
- Buying from a shop or from an enemy ship ignores the space in your hold, and a very heavy load wraps round to a light one.
- Ship weapons and hulls are charged and delivered once, whatever the count; a second helm is paid for and lost; a refused hull still leaves the shop's stock.
- Items bought in numbers become one stack, which wraps at 128.
- Selling hold cargo restocks one piece per line, not the amount sold.
- Every hull sells for 2500 GP.
- A drydock lists some hold cargo twice or not at all.
- A stock count is one byte: 256 PLANKS of ELM list as 0.
- Each port restocks only once a week.
- THICKEN HULL is free when it refuses.
- Weapon repairs need no gold.
- Cargo jobs ignore your hold: a full hold gets an empty job, and accepting a job does not change your load.
- Deliveries: a missing line costs its value; a fine takes everything and says "FINED 32 GP"; prestige can wrap around.
- Emptying a delivery's lines from the hold skips a line after each one removed.
- Every tavern tells the same rumours, and a rumour's truth goes by the file it came from.
- The pool's two refusals are swapped.
- CARGO STATUS rounds the hold down and leaves out the ship weapons.
- Metal repairs take every goods line from STEEL up, and part of the material can stay unpaid.
- Missions repeat freely: every new offer clears the marks of the ones done.
- A delivery's second leg adds no distance and counts the pick-up planet twice.
- A mission's chance is one byte: a very low prestige wraps to near-certain encounters and rewards of 10,000 or more.
- In mission texts, both planet placeholders name the same planet.
- Refusing an offer costs you your current job; cancelling a job for an offer you then refuse leaves you with no mission.

### The boarding fight

- The 20th figure of a side is counted but never placed on the map.
- Whether the enemy refuses to talk depends only on its first crew member.
- The guards' reaction makes the wrong figure active.
- A confused fighter's move checks the wrong figure and ignores doors, stairs and the map's edge; after a USE or LAY ON HANDS it is stored with armour class −40.
- Poison gas counts the unconscious as slain, and the first member decides for the whole group.
- Working out what is visible, and a missile that misses, open closed doors for good.
- In a walk after a fight, picking or smashing a lock lets a fight round pass with nobody's turn in it (v1.0 keeps the walker in place: PD-88).
- FLEE, TALK, QUICK and the preferences act on any fighter's turn.
- BOOTS OF SPEED work only before the first armour; a shield works only with a one-handed weapon.
- The end of each round resets every saving-throw bonus.
- Your side loses when all its fighters are only asleep or held.
- The line of sight tests the wrong cells left of and above the view.
- A group fights with its first member's weapon and ammunition.
- Weapon range is checked on both axes at once, and some attacks have no range check.
- An attack with a 0 % chance still hits 1 time in 100.
- DEFEND's +4 sticks and adds up for monsters and for sailors without items.
- VIEW refills the active figure's moves.
- A dwarf's failed item use costs nothing and can be tried again at once.
- A condition already running is not renewed; the target search skips invisible figures even for a fighter who can see them.
- TURN UNDEAD lasts 3d4 plus the round number; a cancelled target still spends the turn; GNOMEs can be turned.
- Hit and slayer bonuses count twice; GIANT SLAYER's bonus works against everyone; damage against large creatures applies to all.
- PROTECTION FROM GOOD makes its bearer easier to hit; PROTECTION FROM EVIL does nothing.
- A helpless target dies from any damaging blow.
- A missed SHOCKING GRASP charges every later hit.
- A level drain heals, and forgets one spell level too many.
- VAMPIRIC TOUCH heals past the maximum; ARMOUR absorbs nothing; CHILL TOUCH frightens for as many rounds as the round number.
- Exceptional strength counts at any strength; an attack's paralysis is rolled twice.
- A GHAST takes double damage from edged weapons.

### The computer's turn

- The computer's items never run out.
- A computer group repeats its first member's action, and blows go on after the target has fallen.
- A computer fighter on a STINKING CLOUD is always incapacitated.
- The computer looks for spells only among the first 9.
- A mage with spells does nothing when an enemy stands next to it.
- The computer spends ammunition it does not use.
- The enemy search tests the wrong cell.
- When a computer group casts a spell, every member casts it and spends it (v1.0 spends the right spell: PD-92).
- The computer acts on any figure at its goal, its own side included.

### Spells and items

- Casting inside a silence loses the turn; a cancelled target still spends the spell and the turn.
- A paladin can never cast spells.
- Area spells hit every level of the ship and the caster's own side, only on cells visible right now, with one damage roll for all.
- Elves are charmed or put to sleep 95 % of the time.
- REDUCE tests the wrong condition.
- FRIENDS, STRENGTH, RAY OF ENFEEBLEMENT and FEEBLE MIND change abilities for good.
- SCARE works only on low-level half-elves, elves and clerics.
- DISPEL MAGIC frees only the first member from a hold.
- DIMENSION DOOR keeps the level and ignores who stands at the target.
- KNOW ALIGNMENT, READ MAGIC, IDENTIFY and the MONSTER SUMMONING spells only say they were cast.
- BLINDNESS is applied twice.
- Every use of a charged item costs 5 or 7 charges instead of 1 or 2.
- The POTION OF HEALING is never used up.
- A magic-resistant target stops the whole spell or item.
- RAISE DEAD and HOLD UNDEAD never work; the undead are not immune to CHARM MONSTER, CONFUSION, FEAR, FUMBLE, CHAOS and the HOLD spells.
- DISPEL EVIL kills nothing with the game's data.
- SNAKE CHARM holds the caster.
- The 10' PROTECTION spells and BLESS miss their area.
- SLAY LIVING strikes twice; FUMBLE confuses; CHAOS spares lower levels.
- PRAYER cast by the computer blesses your side.
- SLOW POISON's duration wraps around.
- Spells without a saving throw ignore immunities; both FIRE SHIELDs act alike.
- A magic-resistant member is rolled again, and later members are skipped.
- The CAUSE WOUNDS spells "kill" at 0 hit points; healing skips members at −9.
- CONE OF COLD hits the first figure on each cell, of either side.
- LIGHTNING BOLT starts at the target and hits either side, some cells twice.

### The parley in a boarding, the title and the controls

- The parley compares the two sides' strength in a number too small for it, which can overflow.
- SUGGEST BOTH WITHDRAW's retry is empty; OFFER QUARTER can reply twice; the refusal level rises only on some refusals.
- The intro plays after you cancel captain creation; the title's music ignores music off.
- Ctrl+S turning the music off also turns the sound effects off for good.
- ESC on an untouched input box returns what was there before; a key that no button has gives 0.

## Stand-in values

Where the original read memory it never set, v1.0 uses a fixed value (see [[the deviations|Track-1.x-Deviations]]). For these, 2.x is planned to put the real rule in place:

- A thief's saving throw against spells (PD-27): the rogue's table of the tabletop rules.
- The saving throw against LIGHTNING BOLT (PD-90): each class's own column of the tabletop rules.
- SPIRITUAL HAMMER's damage and MIRROR IMAGE's duration (PD-28, PD-29): roll the dice the code sets up.
- Dexterity above 18 (PD-31, PD-63): by the tabletop rules.
- A monster fleeing a cloud (PD-33): flee to the cloud-free cell it found.
- The walker after a won fight (PD-34): an able officer.
- The shield check (PD-35): the fighter's own items.
- The second-chance talk of a parley (PD-36): that talk's own replies.
- ESC in the trade menu (PD-37): leave the menu.
- A weapon repair closed by Enter (PD-38): charge for the weapons selected.
- GET CARGO (PD-42): take the cargo you marked.

## Designed but never reachable

The original contains these, but nothing in the game leads to them:

- The surrender outcomes of the boarding parley (results 6 to 9). v1.0 ends the fight as "both sides withdraw" (PD-1).
- The government hall's missions and the letter of marque.
- Selling a helm.
- Your own ship's deck as a boarding-fight map.
- KNOW ALIGNMENT's own effect, and one other spell effect.

## Known issues of the port

These belong to the port, not to the original game.

- **Keypad with Shift.** With Num Lock on, Shift plus a keypad key can type the number instead of the key's other function, such as Home on keypad 7. Windows reports Shift as released around those keys. With Num Lock off the keypad works as in the DOS game. A fix is planned for 2.x (PD-61).
- **Mouse pointer.** When you leave the mouse still, the pointer can stay visible for more than ten minutes before it hides (PD-97).
- **At most 110 sailors**, those knocked out included (PD-68). 2.x is planned to lift this cap.
- **A failed save while Windows refuses to undo it.** Rarely, a file of the failed save can stay behind, and a file of your earlier save can be left only under a backup name or lost (PD-25).
- **Input oddities seen once, never compared with the original:**
  - a confirm box can ignore a click until the mouse moves;
  - the title screen can ignore P or a click for about a second;
  - a very short click is sometimes missed.
- **Boarding-fight status panel.** The name and the race/class lines of the status panel can go blank under the PREFS or TALK panel. Not yet compared with the original.
- **Music timing** was checked against the clock on one machine only.
- **Platforms.** Windows 10 and 11, x64 only. Made and tested for the GOG release; other releases of the DOS game have not been tried.
- **Saves.** The port does not load the DOS game's saves, and the DOS game cannot load the port's.

## Found something else?

Open an [issue](https://github.com/mrrm-mrrm/SJ_port-public/issues) with what you did, what you expected and what happened, the port's version and your Windows version. A save from `SJ_port_data\save\` helps. If you are not sure whether the DOS game did the same, say so: that is useful too.
