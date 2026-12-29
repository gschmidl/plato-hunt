# PLATO Adventure through game 156

**143 of 148 locations accounted for.** The [interactive map](exploration-map.html) records 367 routes, including one-way passages and moves with more than one possible destination. Download the HTML file and open it in a browser to pan, zoom or search by room name.

**Five entries remain unvisited** in these logs. They are Entrance to Hades, Hades, Tomb, Tomb Sub-Chamber and Victory! In one copy of the Help list, the number 125 appears on a line by itself and “Entrance to hades” starts the next line. The surrounding entries show that this is part of the list. Egyptian Tomb is a separate room.

## What worked

| Where | What to do | What happened |
| --- | --- | --- |
| Draft-up | Carry the brass bell when you type `NORTH-EAST`. | Picking up the bell and moving immediately reached Intersecting Corridors twice, even with the danger warning still visible. Dropping the bell after it rang made the move fatal. |
| River Room | Take the boots from Armory. Use `E` for Dining Room or `W` for Carpet Room. | With boots in the pack, `N`, `S`, `U` and `D` each crossed from either bank. `GO DOWN` failed immediately before `D` succeeded. See [all 12 tests](river-boots.tsv). |
| Oasis | Use `REST` and press NEXT to wake in the surface Desert. | Every ordinary direction led back into Desert Maze before resting. In the maze, DATA then NEXT could reveal the bracelet or trees without advancing the turn counter. |
| Train | `PUSH STOP BUTTON`, then `S` or `GO SOUTH`. | Both reached Platform. Both failed while the train was moving. |
| Maintenance Room | `PUSH RED BUTTON`, then `PUSH BLUE BUTTON`. Return to the Dam and check that the green bubble is **glowing**. | `TURN BOLT WITH WRENCH` worked. Blue first left the bolt stuck. After red alone, returning to press blue worked. |
| Cave Below Mountain | Bring the grail from East Pit. Look for light above and go `U`. | The passage led to Mountain. If you picked up the grail in the cave, refresh with DATA then NEXT. |
| East Pit | Take the grail and water the plant twice. Go `U`. | If a third watering has shrivelled the plant, a fourth watering followed by DATA, NEXT, NEXT ejected the player with substantial injury. Avoid going back down. |
| Magnificant Cavern | Carry the crystal trident and use `D`. Relight the lamp immediately if needed. | The whirlpool led to Underground Reservoir. The same first descent with just the lamp was fatal. |

In Different Mazes, all nine `UP` replies in 428 map readings came with the thief present. Going up as the first move with the thief visible reached Brink of Pit only once in 36 attempts. The two counts measure different things. The first tracks the map's replies and the second tracks the player's moves.

## The 1,000-point game

In game 126, `FILL CUP WITH OIL` in West Pit awarded 10 points even when the tin cup was full. Consecutive readings were 838, 848 and 858. Refilling also closed the Large Steel Door. Use `OIL HINGES` and `OPEN DOOR` again.

The game showed Grand Master Adventurer at 890 and **Dungeon Master at 900**. All 43 objects were in the trophy case at 1,000 points on turn 838. Play continued. A grue killed the character and the results screen showed 1,000 points in 848 turns. The score includes repeated oil fills. No victory screen appeared.

## Logs and evidence

| File | How to use it |
| --- | --- |
| [Directions](directions.tsv) | One sample outcome for each of the six ordinary directions in 141 locations. Read the River Room row alongside the [boots tests](river-boots.tsv). |
| [Sources for all 846 checks](direction-sources.tsv) | Room display, input and reply line numbers. 724 examples come from our logs and 122 from the [original play log](https://github.com/gschmidl/plato-hunt/blob/5dc6c9a7/docs/play-log.zip). Count lines from 1 using newline characters. |
| [Field notes for games 94–156](runs-94-156.txt) | Tests in play order, including failed attempts and later corrections. |
| [Screenshots and experiments](search-evidence.zip) | Open `Read me.txt` for the contents. Includes the full game 126 transcript, 43 screenshots, Help excerpt, Hades tests, maze readings and command sequences. |
| [Gameplay logs](play-logs.zip) | All 15 filtered Pterm logs. The files ending in `062638`, `063810` and `064505` cover games 94, 95 and 96–156 respectively. Blank lines preserve the positions of excluded screens. |

Equipment, previous actions, timing and chance can all change a move. A blocked example records one attempt. The tables do not cover every item combination, diagonal or special command. The two Circular Chambers have different descriptions and count separately. Waterfall and Lava Room have no ordinary movement prompt, so they are included on the map only.

For the West Pit score checks, see lines 126992–127014 and 127603–127615 of the file ending in `064505.txt`. The final case list starts at 129093 and the result at 129241. The river comparison starts at 224264.

## The Cellar shortcut and the earlier 847-point game

Putting the **clay brick in the trophy case** lets you climb back into the Small Building from the Cellar. This worked on the first descent with only the brick stored. It also makes it possible to bring the rope home from Above Dome.

### Try the shortcut

From Outside Building, enter each command in order. The lamp and sword were picked up on the test route.

```text
W
S
TAKE BRICK
N
E
E
TAKE LAMP
E
TAKE SWORD
W
MOVE RUG
OPEN TRAP DOOR
PUT BRICK IN CASE
D
U
```

After `D`, the Cellar description says the trap door is “just barely in reach”. After `U`, look for Small Building. Run 88 had 26 points in 15 turns at this point.

In run 86 the score stayed at 723 and the case held 31 objects for all three checks. Both the matches and the brick are worth 20 points.

| Turn before descent | Stored | Carried | Result of `U` |
| --- | --- | --- | --- |
| 821 | Brick | Matches | Small Building |
| 851 | Matches | Brick | Too high |
| 887 | Brick | Matches | Small Building |

### What happened with all 43 items

Run 86 first stored all 43 objects at 845 points on turn 916. The last check showed **847 points in 1,061 turns**, Grand Master Adventurer, all 43 objects in the case and an empty pack. No victory screen or countdown appeared.

The case was worth **490 points** across 43 individually measured deposits. The 21 treasures in the [walkthrough](../walkthrough.md) contributed 142 points and the other 22 objects contributed 348. In particular, the statue scored 30. Using the computer card in the slot earned 10 in a separate game and consumed the card. Storing it earned 20. The 847-point game kept it in the case.

### Earlier files

| File | Contents |
| --- | --- |
| [Item scores and tests](all-items.txt) | All 43 deposits, route to recover the rope, endgame checks and log line references. |
| [Earlier field notes](field-notes.txt) | Exploration through run 83, including unsuccessful attempts. Later tests are in the item report. |
| [Run 86 inputs](run-86.txt) | Every recorded input from the 847-point game with its line number in the session log. |

Download the HTML and open it in a browser. Keep `directions.tsv`, `all-items.txt` and `play-logs.zip` alongside it to use the footer links. The map works offline.

### Where to check the earlier evidence

In `play-logs.zip`, open `pterm-cyberserv.org-8005-20261228-211207.txt`. Run 86 begins at line 8325. The three Cellar checks start at lines 17542, 17950 and 18354. The final case list starts at 20027, the empty inventory at 20090 and the score at 20109. For the first-descent test, see lines 152–207 of `pterm-cyberserv.org-8005-20261229-030504.txt`.

The files contain game screens and commands. Sign-in screens, player scoreboards, other players’ Notes pages and raw network traces are excluded. Pterm sometimes splits the echoed input across lines. The lines starting with `>` show the submitted commands. Run numbers refer to this set of field notes. The line numbers are independent of the repository’s [original play log](../play-log.zip).
