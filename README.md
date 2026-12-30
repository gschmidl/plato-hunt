# plato-hunt

The hunt for the ending of **Adventure**, a 1979 PLATO game by Phil Seastrand, Dave Schoeller and Mark Ciskey, adapted from Zork. It still runs on [Cyber1](https://www.cyber1.org/). All 21 treasures and 142 of 148 rooms are found, but nobody has documented the way to Hades, the Tomb and VICTORY!

## Start the game

Download Pterm for your Windows and unzip it. There is nothing to install.

- **64-bit Windows 10 or 11:** [pterm-6.0.4-win64.zip](https://github.com/gschmidl/plato-hunt/raw/main/pterm-6.0.4-win64.zip)
- **32-bit Windows, or Windows 7 or 8:** [pterm-6.0.4-win7-32.zip](https://github.com/gschmidl/plato-hunt/raw/main/pterm-6.0.4-win7-32.zip). So far it has only been tested on Windows 11, not on a real Windows 7.

1. Run `start.cmd`, then press **Enter**.
2. Name: `demo1` (or `demo2`, `demo3` and so on), then **Enter**. If its records are "already being used", take another number.
3. Group: `demo`, then **Alt+Shift+S**. Not Enter.
4. Password: `demo`, then **Enter**.
5. Press `d` for "Run any lesson by name". If the first menu shows D&D-type games instead, press **Enter** once before that.
6. Type `adventure`, then **Enter**. You are at the title page.
7. Press **Enter** to begin. When it asks for a common lesson and block, press **Alt+Shift+N**.

**You can't save.** That takes a common block of your own, which the demo accounts don't have. Leaving the game ends it.

| PLATO key | In Pterm | Used for |
| --- | --- | --- |
| NEXT | Enter or Alt+N | send, continue |
| SHIFT-NEXT | Alt+Shift+N | skip the question about saving |
| BACK | Alt+B | go back |
| SHIFT-STOP | Alt+Shift+S | leave the game; again at the menu: sign off |
| HELP | Alt+H | instructions, on the title page |
| DATA | Alt+D | records and room list, on the title page |
| LAB | Alt+L | notes by other players, on the title page |
| ERASE | Backspace | delete a letter |

## Open issues

**Rooms never reached:** Entrance to hades, Hades, Tomb, Tomb sub-chamber, VICTORY! (The Lava room is only known as a death.)

**Points:** none are missing any more, and they are not the key. Without refills one game can have 858 to 867 points. The game also pays 10 points every time the tin cup is filled in the West pit, even when it is full: [Loxnine](docs/loxnine/README.md) reached 1000 points in 848 turns with fifteen cups, and a later game 1654 with 82 cups, all 43 objects and all 142 rooms. From 900 points on you are a Dungeon Master, but that opened nothing, and "Last Dungeon Master was:" on the title page is still empty.

**Items with no known use:** burned-out lantern, bible, candle, matches. (The clay brick has one: while it is in the trophy case, `up` leads from the Cellar back to the house. The grail has one, too: with it in hand, `up` leads from the Cave below mountain to the Mountain.) Bell, bible, candle and matches are what Zork's ritual at the gate of Hades needs, but no place for it has been found.

**Unsolved:**

- Emergency exit (Out room): "This isn't an emergency!" every time, even with all four buttons pushed and the Maintenance room completely flooded
- Immense slab (Circular chamber by the two pits): too heavy to move
- Ghost (Train): says "Welcome aboard" and vanishes; can't be exorcised
- Jeweled coffin (Egyptian tomb): can't be moved or opened
- "The unknown implementors are godlike" (ancient book on the Altar): does nothing anywhere
- Foreign inscriptions and chanting from above (Temple)
- Elevator full of fumes (Dingy box room): kills on the twelfth try in a row
- Yellow and brown button (Maintenance room)
- Falling house (Top of rainbow): changes nothing
- Scrap of paper (Paper room): it warns "BEWARE - if yo ucontinue, you will be cursed!!", but nothing noticeable happens if you go on
- Shadowy figure and hanging mirror (Low window, 25 foot n/s canyon)
- Coal gas and old gunpowder (Coal room, Armory): fire sets off neither
- Slimy east exit (Slippery room): lava, 24 times out of 24, whatever you carry (every object has been tried)
- Blocked openings: Small pit, Underground reservoir, Outer edge cavern, Debris room, Circular chamber, End of canyon

**Impediments:**

- The thief robs, wounds or kills, and about 180 blows have never hurt him, not even as Grand Master or with an oiled sword. The troll dies at the first blow (325 times out of 325), even from afar (`kill troll with knife` outside the house or inside it, 19 times out of 19); the thief doesn't (30 tries). Press LAB, then NEXT, and he is gone (209 times out of 221; if not, do it again), or just leave the room. Now and then a stolen piece turns up again in one of the next rooms.
- The parser answers unknown words and wrong ideas with the same random refusals. Try everything twice.
- The lamp lasts 300 turns, then 500 more after its only refill. It warns you during the last 20. Filling it early wastes gas.
- You can carry 25 units, and many exits are random.
- `put all in case` gives no points. `take all from case` is a slip in the original: in the Small building it puts the first 17 objects of the game into your hands, wherever they are, but costs their 210 points.
- `down` in the Magnificant cavern is a deadly whirlpool the first time, unless the crystal trident is in your hand. With it you land in the Underground reservoir with your lamp out, 10 points richer.
- `go west` written out skips checks that `west` makes: it crosses the freezing river without boots and the tight squeeze with a full load. Doors and the troll still stop you.
- `kiss` works like `kill`, so `kiss me` is the end of you. Not recommended.
- `detect` crashes the lesson, and `hint` is switched off.

Every object scores in the trophy case, not only the treasures. All 43 of them in the case at once change nothing (all 142 known rooms were visited with 38 to 43 of them in the case, and it made no difference in any), and neither do all 21 treasures at the Curtain of light. Carrying them by hand doesn't help either: 98% of all pairs of object and room have been seen, and only the grail (cave), the bell (Draft-up), the boots (river), the crystal trident (whirlpool) and the size of the load (tight squeeze) make a difference. Ten small changes (altar prayer, drain, manhole, curse sign, overwatered plant and others) were followed by a full tour as well, and no page was different.

## What is here

| File | Content |
| --- | --- |
| [docs/walkthrough.md](docs/walkthrough.md) | Short walkthrough to all 21 treasures, and the open issues in detail |
| [docs/findings.html](docs/findings.html) | Full write-up: rooms, exits, puzzles, deaths, scoring (download it and open it in a browser) |
| [docs/plato-adventure.trizbort](docs/plato-adventure.trizbort) | Graphical map for [Trizbort](https://www.trizbort.com/) |
| [docs/map.md](docs/map.md), [map.json](docs/map.json) | Raw count from the log: where each direction led and how often. It includes a few false hits, mostly the first move of a new game (a lone "east" to the Small building). For the checked exits use the map or the write-up |
| [docs/room-texts.txt](docs/room-texts.txt) | Room descriptions |
| [docs/in-game-help.txt](docs/in-game-help.txt) | The game's own help pages, with object and word lists |
| [docs/vocabulary-check.txt](docs/vocabulary-check.txt) | Which words the parser knows |
| [docs/best-game-commands.txt](docs/best-game-commands.txt) | Every command of the 457-point game |
| [docs/play-log-condensed.md](docs/play-log-condensed.md) | Every command tried and its reply, by room |
| [docs/loxnine](docs/loxnine/README.md) | Loxnine's 156 games of December 2026: an interactive map, field notes, tested directions and the logs, the 1000-point game among them |
| [docs/play-log.zip](docs/play-log.zip) | The complete log, 117,500 commands. "L" numbers elsewhere are its line numbers. |
| [pterm-6.0.4-win64.zip](pterm-6.0.4-win64.zip) | Modified Pterm for 64-bit Windows 10 and 11 |
| [pterm-6.0.4-win7-32.zip](pterm-6.0.4-win7-32.zip) | The same for 32-bit Windows 7 and later |
| [pterm](pterm) | The 64-bit Pterm again, unzipped |

Both logs leave out the pages of the game's notesfile, because other players wrote them. You can read them in the game with LAB.

## About this Pterm

Pterm 6.0.4 is © 2005–2018 Paul Koning, Joe Stanton and Dale Sinder. The original, with source code, is at [cyber1.org](https://www.cyber1.org/pterm.asp). This unofficial build runs from its own folder and adds session logs and optional control by an AI agent, which is off until you turn it on; see [README-AI-AGENT.txt](pterm/README-AI-AGENT.txt).
