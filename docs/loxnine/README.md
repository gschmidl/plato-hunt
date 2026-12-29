# The Cellar shortcut and the 847-point game

Putting the **clay brick in the trophy case** lets you climb back into the Small Building from the Cellar. This worked on the first descent with only the brick stored. It also makes it possible to bring the rope home from Above Dome.

## Try the shortcut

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

## What happened with all 43 items

Run 86 first stored all 43 objects at 845 points on turn 916. The last check showed **847 points in 1,061 turns**, Grand Master Adventurer, all 43 objects in the case and an empty pack. No victory screen or countdown appeared.

The case was worth **490 points** across 43 individually measured deposits. The 21 treasures in the [walkthrough](../walkthrough.md) contributed 142 points and the other 22 objects contributed 348. In particular, the statue scored 30. Using the computer card in the slot earned 10 in a separate game and consumed the card. Storing it earned 20. The 847-point game kept it in the case.

## Files

| File | Contents |
| --- | --- |
| [Interactive map](exploration-map.html) | 143 of 148 Help entries across multiple games, including the fatal Lava Room visit. The 348 recorded directions include one-way and variable routes. |
| [Item scores and tests](all-items.txt) | All 43 deposits, route to recover the rope, endgame checks and log line references. |
| [Earlier field notes](field-notes.txt) | Exploration through run 83, including unsuccessful attempts. Later tests are in the item report. |
| [Run 86 inputs](run-86.txt) | Every recorded input from the 847-point game with its line number in the session log. |
| [Gameplay logs](play-logs.zip) | 12 Pterm text logs. Blank lines preserve the positions of omitted screens. |

Download the HTML and open it in a browser. Keep `all-items.txt` and `play-logs.zip` alongside it to use the footer links. The map works offline.

## Where to check the evidence

In `play-logs.zip`, open `pterm-cyberserv.org-8005-20261228-211207.txt`. Run 86 begins at line 8325. The three Cellar checks start at lines 17542, 17950 and 18354. The final case list starts at 20027, the empty inventory at 20090 and the score at 20109. For the first-descent test, see lines 152–207 of `pterm-cyberserv.org-8005-20261229-030504.txt`.

The files contain game screens and commands. Sign-in screens, player scoreboards, other players’ Notes pages and raw network traces are excluded. Pterm sometimes splits the echoed input across lines. The lines starting with `>` show the submitted commands. Run numbers refer to this set of field notes. The line numbers are independent of the repository’s [original play log](../play-log.zip).

The five Help entries still missing from this map are Entrance to Hades, Hades, Tomb, Tomb Sub-Chamber and Victory! The Egyptian Tomb is a separate location.
