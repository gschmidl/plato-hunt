# PLATO Adventure map (derived from play-log.txt by buildmap.py)

Counts = times observed. Several destinations = random exit (or a
state change). *DEATH: cause* = the player died right after this command
(a thief/grue death is not a property of the exit). "?" = seen only once
or twice next to a dominant destination: screen lag, or a rare random exit.

## "L" shaped room
- east -> Surface room (100)
- north -> Circular chamber (below the dome) (25)
- blocked: down, south, up, west

## 25 foot n/s canyon
- north -> Outer edge cavern (229)
- south -> Small pit (25)
- blocked: down, east, up, west

## Above dome
- down -> Pedestal room (193)
- east -> Small crawlway (137)
- jump -> *DEATH: fall* (1)
- score -> *DEATH: thief* (1)
- blocked: north, south, up, west

## Alcove
- east -> Eerie light room (67)
- up -> Tall e/w canyon (72)
- woof -> Eerie light room (5)
- blocked: down, north, south, west

## Alike maze
- d -> Alike maze (395), Deep canyon (18)
- down -> Alike maze (144), Deep canyon (2) ?
- e -> Alike maze (484), Deep canyon (15)
- east -> Alike maze (168), Deep canyon (11)
- n -> Alike maze (427), Deep canyon (17)
- north -> Alike maze (221), Deep canyon (13)
- s -> Alike maze (478), Deep canyon (21)
- south -> Alike maze (271), Deep canyon (6)
- u -> Alike maze (450), Deep canyon (23)
- up -> Alike maze (151), Deep canyon (8)
- w -> Alike maze (468), Deep canyon (17)
- west -> Alike maze (155), Deep canyon (8)

## Altar
- abandon every hope -> *DEATH* (1)
- east -> Temple (47)
- kill me -> *DEATH* (1)
- blocked: down, north, south, up, west

## Animal room
- south -> Clay hall (39)
- west -> Brick hall (56)
- blocked: down, east, north, up

## Anteroom
- east -> Giant room (130)
- west -> Top steep incline (152)
- blocked: down, north, south, up

## Armory
- east -> Skeleton room (138)
- kill thief with sword -> *DEATH: thief* (3)
- blocked: down, north, south, up, west

## Aura room
- east -> Computer room (27)
- west -> Hissing room (69)
- blocked: down, north, south, up

## Bag room
- north -> Platform (4547), Bag room (3)
- south -> Bag room (3)
- blocked: down, east, up, west

## Bat room
- north -> Computer room (14)
- west -> Flashing room (14)
- blocked: down, east, south, up

## Bottom of shaft
- kill thief with sword -> *DEATH: thief* (1)
- north -> Dingy box room (141)
- south -> Broken timbers (152)
- blocked: down, east, up, west

## Breath-taking view
- leap -> *DEATH: fall* (1)
- south -> Warm walls (72)
- blocked: down, east, north, up, west

## Brick hall
- east -> Animal room (43)
- west -> Carpet room (57)
- blocked: down, north, south, up

## Brink of pit
- down -> Splendid chamber (139)
- e -> Different mazes (5)
- east -> Different mazes (6)
- jump -> *DEATH: fall* (1)
- north -> Different mazes (6)
- read bell -> *DEATH: thief* (1)
- south -> Different mazes (3)
- west -> Different mazes (2)
- blocked: up

## Broken timbers
- north -> Bottom of shaft (145)
- west -> Coal room (158)
- blocked: down, east, south, up

## Carpet room
- east -> Brick hall (46)
- north -> River room (48)
- south -> Glass hall (40)
- west -> Stone all (50)
- blocked: down, up

## Cave below mountain
- abandon every hope -> *DEATH* (1)
- east -> East-west passage (80)
- north -> Dam (32), North forest (1) ?
- out -> Cave below mountain (1)
- put card in case -> Outside building (1)
- up -> Mountain (4)
- west -> Troll room (28)
- blocked: down, south

## Cellar
- abandon every hope -> *DEATH* (1)
- east -> Troll room (970)
- kill me -> *DEATH* (1)
- score -> Troll room (1)
- south -> North-south passage (766), *DEATH: grue* (1)
- up -> Small building (72)
- blocked: down, north, west

## Chasm
- barf -> *DEATH* (1)
- fill lamp -> *DEATH: thief* (1)
- jump -> *DEATH: fall* (2)
- kill thief with knife -> *DEATH: thief* (1)
- kill thief with sword -> *DEATH: thief* (4)
- north -> Troll room (360)
- south -> Round room (1145)
- west -> Large steel door (353)
- blocked: down, east, up

## Circular chamber
- east -> Two pit room west (9)
- west -> Two pit room east (26)
- blocked: down, north, south, up

## Circular chamber (below the dome)
- out -> Pedestal room (1)
- south -> "L" shaped room (126)
- up -> Pedestal room (7)
- blocked: down, east, north, west

## Clay hall
- north -> Animal room (52)
- south -> Library (34), *DEATH: grue* (1)
- blocked: down, east, up, west

## Coal room
- east -> Broken timbers (152)
- south -> Mine shaft (181)
- blocked: down, north, up, west

## Computer room
- east -> Aura room (27)
- south -> Bat room (13)
- blocked: down, north, up, west

## Corridor room 0
- east -> Corridor room 1 (264), Corridor room 2 (1) ?
- ght -> Corridor room 1 (1)
- light -> Corridor room 1 (1)
- up -> Platform (529)
- west -> Corridor room 9 (220), Corridor room 8 (1) ?
- blocked: down, north, south

## Corridor room 1
- I see the light -> Corridor room 2 (1)
- east -> Corridor room 2 (265)
- west -> Corridor room 0 (74)
- blocked: down, north, south, up

## Corridor room 2
- light -> Corridor room 3 (1)
- north -> Corridor room 3 (76)
- south -> Elevator (188), *DEATH: train* (1), Corridor room 2 (1) ?
- west -> Corridor room 1 (74)
- blocked: down, east, up

## Corridor room 3
- I see the light -> Corridor room 4 (1)
- north -> Corridor room 4 (71)
- south -> Corridor room 2 (69)
- west -> Platform (2)
- blocked: down, east, up

## Corridor room 4
- south -> Corridor room 3 (66)
- west -> Corridor room 5 (10), Corridor room 3 (1) ?
- blocked: down, east, north, up

## Corridor room 5
- east -> Corridor room 4 (3), Corridor room 7 (1), Platform (1)
- west -> Corridor room 6 (25), Corridor room 7 (2) ?
- blocked: down, north, south, up

## Corridor room 6
- east -> Corridor room 5 (19)
- south -> Corridor room 5 (2), Bag room (1)
- west -> Corridor room 7 (29), Corridor room 5 (1) ?
- blocked: down, north, up

## Corridor room 7
- I see the light -> Corridor room 6 (2)
- east -> Corridor room 6 (25), Corridor room 0 (1) ?, Platform (1) ?
- light -> Corridor room 6 (1)
- south -> Corridor room 8 (218)
- blocked: down, north, up, west

## Corridor room 8
- I see the light -> Corridor room 7 (1)
- east -> Corridor room 9 (219), Corridor room 7 (1) ?
- north -> Corridor room 7 (208)
- south -> Bag room (1)
- blocked: down, up, west

## Corridor room 9
- I see the light -> Corridor room 7 (3)
- east -> Corridor room 0 (223), Corridor room 7 (1) ?, Platform (1) ?
- ght -> Corridor room 8 (1)
- west -> Corridor room 8 (211)
- blocked: down, north, south, up

## Curtain of light
- north -> North-south passage (695), Curtain of light (2) ?
- south -> Riddle room (306)
- walk through curtain -> Featureless room (209)
- walk through light -> Featureless room (1)
- blocked: down, east, up, west

## Dam
- down -> Deep ravine (250)
- jump -> *DEATH: fall* (1)
- south -> Cave below mountain (23)
- west -> Waiting room (294)
- blocked: east, north, up

## Dark-room
- south -> Eerie light room (66)
- take matches -> *DEATH: thief* (1)
- blocked: down, east, north, up, west

## Debris room
- east -> Outer edge cavern (70), Small building (2) ?
- south -> Low window (124)
- xyzzy -> Chasm (78), Small building (76)
- blocked: down, north, up, west

## Deep canyon
- east -> Round room (2235), *DEATH: grue* (1)
- jump -> *DEATH: fall* (1)
- kill thief with knife -> *DEATH: thief* (3)
- kill thief with sword -> *DEATH: thief* (5)
- push him -> *DEATH: thief* (1)
- push man -> *DEATH: thief* (1)
- score -> *DEATH: thief* (2)
- south -> Alike maze (162)
- west -> East-west passage (347)
- blocked: down, north, up

## Deep hole
- down -> Bottom of shaft (14)
- blocked: east, north, south, up, west

## Deep ravine
- I see the light -> Troll room (1)
- down -> Small crawlway (248)
- kill thief with knife -> *DEATH: thief* (1)
- kill thief with sword -> *DEATH: thief* (2)
- score -> Outside building (1)
- south -> Troll room (551)
- up -> Dam (252), Deep ravine (1) ?
- west -> Round room (1159)
- blocked: east, north

## Desert
- north -> Fork in road (163)
- south -> Desert (3), Fork in road (1)
- southeast -> Desert (1)
- southwest -> Desert (1)
- blocked: down, east, up, west

## Desert maze
- down -> Desert maze (2)
- east -> Desert maze (344), *DEATH* (2), Oasis (1) ?
- north -> Desert maze (380), Oasis (14), *DEATH* (8)
- south -> Desert maze (383), Oasis (13)
- up -> Desert maze (3)
- west -> Desert maze (1090), Oasis (58), *DEATH* (8)

## Different mazes
- d -> Different mazes (529), Brink of pit (31)
- down -> Different mazes (74), Brink of pit (6)
- e -> Different mazes (486), Brink of pit (17)
- east -> Different mazes (104), Brink of pit (5)
- kill thief with sword -> *DEATH: thief* (1)
- n -> Different mazes (516), Brink of pit (22)
- north -> Different mazes (119), Brink of pit (6)
- northeast -> Different mazes (3)
- northwest -> Different mazes (3)
- read map -> *DEATH: thief* (2)
- s -> Different mazes (499), Brink of pit (26)
- south -> Different mazes (110), Brink of pit (2) ?
- southeast -> Different mazes (3)
- southwest -> Different mazes (3)
- u -> Different mazes (553), Brink of pit (15)
- up -> Different mazes (101), Brink of pit (4)
- w -> Different mazes (653), Brink of pit (26)
- west -> Different mazes (153), Brink of pit (4)

## Dingy box room
- enter elevator -> *DEATH: fumes* (1)
- push next -> *DEATH: thief* (2)
- south -> Bottom of shaft (133), Broken timbers (1) ?
- take rod -> *DEATH: thief* (1)
- blocked: down, east, north, up, west

## Dining room
- east -> Hissing room (133)
- up -> Stream grate (50)
- west -> River room (60)
- blocked: down, north, south

## Dinosaur room
- north -> Ice room (99)
- west -> Temple (82)
- blocked: down, east, south, up

## Draft-up
- ne -> *DEATH* (2)
- north-east -> Intersecting corridors (119), *DEATH* (1)
- northeast -> *DEATH* (3)
- s -> Windy room (1)
- south -> Windy room (25)
- blocked: down, east, north, up, west

## East bank fissure
- east -> Pedestal room (85)
- jump -> *DEATH: fall* (1)
- wave rod -> *DEATH: thief* (1)
- west -> West bank fissure (77)
- blocked: down, north, south, up

## East end rainbow
- climb rainbow -> Top of rainbow (2)
- south -> Moss room (29)
- up -> Top of rainbow (70)
- blocked: down, east, north, west

## East end vast hall
- north -> East long hall (21)
- south -> West long hall (14)
- west -> West end vast hall (12)
- blocked: down, east, up

## East forest
- east -> Small building (4)
- west -> Small building (381), South forest (1) ?, North forest (1) ?
- blocked: down, north, south, up

## East long hall
- down -> West end vast hall (97)
- north -> West end vast hall (5)
- south -> East end vast hall (10)
- west -> West long hall (21)
- blocked: east, up

## East pit
- climb plant -> Two pit room east (3)
- up -> Two pit room east (25)
- blocked: down, east, north, south, west

## East-west passage
- crawl into hole -> Chasm (1)
- down -> Chasm (35)
- east -> Deep canyon (368)
- kill thief with sword -> *DEATH: thief* (4)
- look -> Chasm (1)
- west -> Cave below mountain (16)
- blocked: north, south, up

## Echo room
- east -> Riddle room (208)
- north -> Two pit room east (7), Echo room (1)
- south -> Two pit room west (222), Echo room (1) ?
- blocked: down, up, west

## Eerie light room
- north -> Dark-room (68)
- west -> Alcove (4)
- woof -> Alcove (67)
- blocked: down, east, south, up

## Egyptian tomb
- abandon every hope -> *DEATH* (1)
- e -> Windy room (1)
- east -> Windy room (142)
- kill me -> *DEATH* (1)
- south -> Granite wall (151)
- blocked: down, north, up, west

## Elevator
- out -> Curtain of light (187)
- blocked: down, east, north, south, up, west

## End of canyon
- east -> Tall e/w canyon (77)
- blocked: down, north, south, up, west

## Factory
- north -> Glass hall (38)
- blocked: down, east, south, up, west

## Featureless room
- east -> Bag room (58)
- north -> Bag room (43)
- south -> Bag room (51)
- west -> Bag room (55)
- blocked: down, up

## Fire station
- down -> Manhole (22)
- blocked: east, north, south, up, west

## Flashing room
- east -> Bat room (16)
- north -> Skeleton room (103), *DEATH: grue* (1)
- south -> Hissing room (94), *DEATH: grue* (1)
- blocked: down, up, west

## Foggy mist
- down -> Waterfall (1)
- east -> Waterfall (1)
- north -> Waterfall (239), *DEATH* (33), Foggy mist (1) ?
- south -> Waterfall (1)
- up -> Waterfall (1)
- west -> Waterfall (1)

## Fork in road
- east -> Outside building (342)
- north -> Orchard (312), Fork in road (6)
- south -> Desert (89), Fork in road (5)
- take gas can -> Orchard (1)
- turn off lamp -> Desert (1)
- vomit -> *DEATH* (1)
- blocked: down, up, west

## Forked path
- east -> Slippery room (97)
- north -> Warm walls (173)
- west -> Rumbling east/west (170)
- blocked: down, south, up

## Giant room
- south -> Paper room (135)
- west -> Anteroom (156)
- blocked: down, east, north, up

## Glass hall
- north -> Carpet room (40)
- south -> Factory (38)
- blocked: down, east, up, west

## Granite wall
- east -> Different mazes (23)
- north -> Egyptian tomb (127)
- blocked: down, south, up, west

## Hissing room
- east -> Aura room (69)
- north -> Flashing room (103)
- wave atomizer -> *DEATH* (1)
- west -> Dining room (123)
- blocked: down, south, up

## Hose room
- north -> Padded room (31)
- south -> Spiral room (23)
- blocked: down, east, up, west

## Ice room
- break wall -> *DEATH: cold* (1)
- east -> Ice room (1)
- south -> Dinosaur room (33)
- west -> Moss room (96)
- blocked: down, north, up

## Intersecting corridors
- east -> Large steel door (244)
- ne -> Intersecting corridors (1)
- north -> Pretty room (25)
- nw -> Intersecting corridors (1)
- se -> Intersecting corridors (1)
- south -> Stalactite room (147)
- sw -> Intersecting corridors (1)
- west -> Paper room (144)
- blocked: down, up

## Large steel door
- east -> Chasm (315)
- west -> Intersecting corridors (279)
- blocked: down, north, south, up

## Library
- down -> Under drain (3)
- north -> Clay hall (49)
- blocked: east, south, up, west

## Low window
- kill me -> *DEATH* (1)
- north -> Debris room (123)
- blocked: down, east, south, up, west

## Magnificant cavern
- (BETWEEN COMMANDS) -> *DEATH* (3)
- down -> *DEATH* (2)
- jump -> *DEATH* (1)
- north -> Riddle room (72)
- blocked: east, south, up, west

## Maintenance room
- out -> Waiting room (1)
- replenish gas can -> *DEATH: drowned* (1)
- south -> Waiting room (288)
- blocked: down, east, north, up, west

## Manhole
- east -> Under drain (21)
- up -> Fire station (4)
- blocked: down, north, south, west

## Mine entrance
- abandon every hope -> *DEATH* (1)
- north -> Mine shaft (190)
- score -> *DEATH: thief* (3)
- south -> Round room (1098)
- west -> Mine room (19)
- blocked: down, east, up

## Mine room
- down -> Deep hole (17)
- east -> Mine entrance (20)
- south -> Wide room (8), Round room (1)
- blocked: north, up, west

## Mine shaft
- east -> Wide room (30)
- north -> Coal room (178)
- south -> Mine entrance (170)
- blocked: down, up, west

## Moss room
- east -> Ice room (33)
- south -> East end rainbow (93)
- blocked: down, north, up, west

## Mountain
- down -> Cave below mountain (19), *DEATH: grue* (1)
- enter -> *DEATH: grue* (1), Cave below mountain (1)
- jump -> *DEATH: fall* (1)
- west -> Orchard (22)
- blocked: east, north, south, up

## Narrows
- east -> Stream divide (61)
- west -> Stream grate (89)
- blocked: down, north, south, up

## North forest
- east -> Small building (2)
- move rug -> Small building (1)
- north -> North forest (11), Small building (3), South forest (1) ?, Outside building (1) ?
- south -> Outside building (42), Small building (16), South forest (2) ?
- take gas can -> Small building (1)
- turn on lamp -> Small building (1)
- blocked: d, down, e, n, up, west

## North-south passage
- north -> Cellar (691)
- south -> Curtain of light (770)
- blocked: down, east, up, west

## Oasis
- down -> Desert maze (1)
- north -> Fork in road (2)
- south -> Desert maze (1)
- up -> Desert maze (2)
- west -> Desert maze (1)
- blocked: east

## Orchard
- e -> Mountain (17)
- east -> Mountain (44)
- enter -> Shed (1)
- in -> Shed (1)
- north -> Orchard (3), Fork in road (1)
- south -> Fork in road (268), Desert (1) ?
- west -> Shed (270)
- blocked: d, down, n, up

## Out room
- south -> Pedestal room (37)
- blocked: down, east, up, west

## Outer edge cavern
- jump -> *DEATH: fall* (1)
- south -> 25 foot n/s canyon (70)
- west -> Debris room (226)
- blocked: down, east, north, up

## Outside building
- east -> Small building (201), South forest (3)
- enter -> Small building (1)
- enter building -> Small building (10)
- follow stream -> Wide stream (369)
- in -> Small building (1)
- kill troll with sword -> South forest (1)
- north -> North forest (43), Outside building (7)
- open trap door -> South forest (1)
- south -> South forest (46), Outside building (2) ?, North forest (1) ?
- west -> Fork in road (302), Orchard (1) ?
- blocked: down, up

## Padded room
- north -> Stone all (33)
- south -> Hose room (49)
- blocked: down, east, up, west

## Paper room
- east -> Intersecting corridors (132)
- north -> Giant room (161)
- south -> Pretty room (10)
- blocked: down, up, west

## Pedestal room
- down -> Circular chamber (below the dome) (115)
- north -> Out room (40)
- up -> Above dome (73)
- west -> East bank fissure (90)
- blocked: east, south

## Platform
- I see the light -> Corridor room 9 (2)
- down -> Corridor room 0 (739), Train (201), Corridor room 9 (2) ?
- east -> Platform (1), Corridor room 0 (1)
- fast: down / west / west / north / connect cable / south / east / east / up -> *DEATH: grue* (1)
- north -> Platform (4), Bag room (2)
- out -> Platform (2)
- south -> Bag room (4338), Platform (4), *DEATH: grue* (2)
- west -> Platform (2), Corridor room 0 (1), Corridor room 9 (1)
- blocked: up

## Pretty room
- north -> Paper room (25)
- south -> Intersecting corridors (11)
- blocked: down, east, up, west

## Riddle room
- north -> Curtain of light (263)
- read inscription -> *DEATH: thief* (1)
- score -> *DEATH: thief* (2)
- south -> Magnificant cavern (92)
- west -> Echo room (233)
- blocked: down, e, east, up

## River room
- down -> Carpet room (1)
- east -> Dining room (48)
- north -> Dining room (3)
- south -> Carpet room (1)
- up -> Dining room (1)
- west -> Carpet room (54)

## Round room
- down -> Mine entrance (2), Chasm (2), Temple (1), Deep canyon (1)
- east -> Deep canyon (758), Temple (417), Chasm (406), Mine entrance (394), Deep ravine (388)
- north -> Deep canyon (460), Chasm (241), Deep ravine (239), Mine entrance (234), Temple (225)
- south -> Deep canyon (343), Mine entrance (172), Deep ravine (166), Chasm (157), Temple (153)
- up -> Deep ravine (2), Temple (1), Mine entrance (1), Deep canyon (1)
- west -> Deep canyon (675), Temple (339), Deep ravine (330), Mine entrance (320), Chasm (313)

## Rumbling east/west
- east -> Forked path (199)
- score -> *DEATH: thief* (1)
- west -> Small pit (167)
- blocked: down, north, south, up

## Secret canyon
- east -> West bank fissure (73)
- west -> Tall e/w canyon (76)
- blocked: down, north, south, up

## Sedimentary rock
- east -> Different mazes (124)
- blocked: down, north, south, up, west

## Shed
- e -> Orchard (17)
- east -> Orchard (254)
- out -> Orchard (1)
- blocked: down, north, south, up, west

## Skeleton room
- east -> Skeleton room (1)
- south -> Flashing room (99)
- west -> Armory (142)
- blocked: down, north, up

## Slippery room
- east -> *DEATH: lava* (20)
- run east -> *DEATH: lava* (2)
- walk east -> *DEATH: lava* (1)
- walk slowly east -> *DEATH: lava* (1)
- west -> Forked path (70)
- blocked: down, north, south, up

## Small building
- abandon every hope -> *DEATH* (2)
- commit suicide -> *DEATH* (1)
- cough -> South forest (1)
- down -> Cellar (353), South forest (1) ?, North forest (1) ?
- ears -> East forest (1)
- east -> East forest (386), Small building (19)
- exist -> Outside building (1)
- exit flimble -> Outside building (1)
- exits -> Outside building (1)
- inventory -> South forest (1)
- kill troll with sword -> South forest (1), North forest (1)
- leaves -> Outside building (1)
- mouth -> South forest (1)
- north -> Small building (52), North forest (19)
- open trap door -> South forest (1), North forest (1)
- out -> Outside building (3)
- return -> Outside building (1)
- rotten -> Outside building (1)
- south -> Small building (56), South forest (47), Fork in road (1) ?, Outside building (1) ?, North forest (1) ?
- take lantern -> North forest (1)
- wart -> Outside building (1)
- west -> Outside building (449), Small building (1) ?, South forest (1) ?, North forest (1) ?
- wet -> Outside building (1)
- why me lord? -> South forest (1)
- blocked: up

## Small chamber
- west -> Warm walls (169)
- blocked: down, east, north, south, up

## Small crawlway
- east -> West end vast hall (164)
- up -> Deep ravine (123)
- west -> Above dome (264)
- blocked: down, north, south

## Small pit
- east -> Rumbling east/west (200)
- north -> 25 foot n/s canyon (184)
- score -> *DEATH: thief* (1)
- south -> Underground reservoir (12)
- blocked: down, up, west

## South forest
- east -> Small building (3), Outside building (1), East forest (1)
- move rug -> Outside building (1), Small building (1)
- north -> Small building (49), Outside building (45), South forest (3), North forest (2) ?
- out -> Small building (1)
- south -> South forest (15), Outside building (4), Small building (2)
- take lamp -> Outside building (1), Small building (1)
- take sword -> Small building (1)
- turn off lamp -> Small building (1)
- turn on lamp -> Outside building (1), Small building (1)
- west -> South forest (2)
- blocked: down, up

## Spiral room
- down -> Fire station (18)
- north -> Hose room (4)
- slide down pole -> Fire station (1)
- blocked: east, south, up, west

## Splendid chamber
- northeast -> Splendid chamber (1)
- southeast -> Splendid chamber (1)
- west -> Windy room (154)
- blocked: down, east, north, south, up

## Stalactite room
- down -> Sedimentary rock (126)
- ne -> Stalactite room (1)
- north -> Intersecting corridors (19)
- nw -> Stalactite room (1)
- se -> Stalactite room (1)
- sw -> Stalactite room (1)
- blocked: east, south, up, west

## Stone all
- east -> Carpet room (31)
- south -> Padded room (51)
- blocked: down, north, up, west

## Stream divide
- east -> Stream divide (1)
- north -> Foggy mist (282)
- south -> Wide stream (61)
- west -> Narrows (86)
- blocked: down, up

## Stream grate
- down -> Dining room (71), Stream grate (5)
- east -> Narrows (67)
- blocked: north, south, up, west

## Surface room
- north -> Desert maze (100)
- blocked: down, east, south, up, west

## Tall e/w canyon
- down -> Alcove (3)
- east -> Secret canyon (73)
- north -> Alcove (72)
- west -> End of canyon (78)
- blocked: south, up

## Temple
- abandon every hope -> *DEATH* (1)
- east -> Dinosaur room (147)
- kill me -> *DEATH* (1)
- kill thief with knife -> *DEATH: thief* (1)
- kill thief with sword -> *DEATH: thief* (1)
- north -> Round room (1056)
- west -> Altar (54)
- blocked: down, south, up

## Top of rainbow
- east -> East end rainbow (11)
- west -> West end rainbow (59)
- blocked: down, north, south, up

## Top steep incline
- down -> Egyptian tomb (23)
- east -> Anteroom (127)
- blocked: north, south, up, west

## Train
- out -> Platform (197), Train (4)
- south -> Platform (4)
- blocked: down, east, north, up, west

## Troll room
- abandon every hope -> *DEATH* (1)
- east -> Cave below mountain (90), Troll room (1) ?
- fie -> Deep ravine (1)
- north -> Deep ravine (720)
- south -> Chasm (322), Troll room (2) ?
- up -> *DEATH: troll* (1)
- west -> Cellar (774), Troll room (2) ?, *DEATH: troll* (1)
- blocked: down

## Two pit room east
- dive -> *DEATH: fall* (1)
- down -> East pit (48), *DEATH* (1)
- east -> Circular chamber (16)
- south -> Echo room (208)
- west -> Two pit room west (40)
- blocked: north, up

## Two pit room west
- down -> West pit (223)
- east -> Two pit room east (244)
- jump -> *DEATH: fall* (1)
- kill thief with knife -> *DEATH: thief* (1)
- kill thief with sword -> *DEATH: thief* (2)
- west -> Circular chamber (22)
- blocked: north, south, up

## Under drain
- open drain -> *DEATH: thief* (1)
- up -> Library (18)
- west -> Manhole (4)
- blocked: down, east, north, south

## Underground reservoir
- north -> Small pit (170)
- blocked: down, east, south, up, west

## Waiting room
- east -> Dam (289)
- north -> Maintenance room (291)
- blocked: down, south, up, west

## Warm walls
- east -> Small chamber (170)
- north -> Breath-taking view (75)
- south -> Forked path (172)
- blocked: down, up, west

## Waterfall
- north -> Small pit (36)
- turn on lamp -> Underground reservoir (160)
- blocked: east, west

## West bank fissure
- east -> East bank fissure (74)
- jump -> *DEATH: fall* (1)
- west -> Secret canyon (76)
- blocked: down, north, south, up

## West end rainbow
- north -> Round room (55)
- up -> *DEATH* (3)
- blocked: down, east, south, west

## West end vast hall
- east -> East end vast hall (29)
- north -> West long hall (9)
- south -> East long hall (97)
- west -> Small crawlway (166)
- blocked: down, up

## West long hall
- east -> East long hall (15)
- north -> East end vast hall (8)
- south -> West end vast hall (21)
- blocked: down, up, west

## West pit
- up -> Two pit room west (222)
- blocked: down, east, north, south, west

## Wide room
- north -> Mine room (29)
- west -> Mine shaft (7)
- blocked: down, east, south, up

## Wide stream
- north -> Stream divide (368)
- south -> Outside building (61)
- blocked: down, east, up, west

## Windy room
- east -> Splendid chamber (17)
- n -> Draft-up (1)
- north -> Draft-up (156)
- w -> Egyptian tomb (1)
- west -> Egyptian tomb (149)
- blocked: down, south, up

