##

Hosting a great game session will typically involve two things adjusting the *maps* and *fraglimit* to the number of players.


## Fraglimit
Adjusting the fraglimit is easy, it's just one command, for example: `set fraglimit 15`

Guidelines

* 2 players - 10
* 3 players - 15
* 4 players - 20
* 6 players - 25
* 8 players - 30


## Maps

The best way of jumping between maps is to use an `exec` command to pick a map rotation. Here are the ones available:

exec ctf
```
set g_gametype 4                    //  0       Capture the Flag
set capturelimit 8                  // capture limit for CTF mode (0 for no limit)
set g_teamAutoJoin 1                // 0:goes into spectator mode, 1:auto joins a team
set g_teamForceBalance 1            // 0:free selection, 1:forces player to join weak team
set g_friendlyFire 1                // 1: friendly fire allowed in CTF mode

set c1 "map q3ctf1 ; set nextmap vstr c2"
set c2 "map q3ctf2 ; set nextmap vstr c3"
set c3 "map q3ctf4 ; set nextmap vstr c1"
vstr c1                             // load first map in rotation
```
exec 1x1
```
set g_gametype 0                    //  0       Free for all
set fraglimit 10
set d1 "map Q3DM2 ; set nextmap vstr d2"
set d2 "map Q3DM3 ; set nextmap vstr d3"
set d3 "map Q3DM4 ; set nextmap vstr d4"
set d4 "map Q3DM5 ; set nextmap vstr d5"
set d5 "map Q3TOURNEY3 ; set nextmap vstr d6"
set d6 "map Q3TOURNEY5 ; set nextmap vstr d7"
set d7 "map Q3TOURNEY6 ; set nextmap vstr d1"
vstr d1                             // load first map in rotation
```

exec demo
```
set g_gametype 0
set fraglimit 20                    // frag limit for all modes (0 for no limit)
set d1 "map q3dm7 ; set nextmap vstr d2"
set d2 "map q3dm17 ; set nextmap vstr d3"
set d3 "map q3tourney2 ; set nextmap vstr d1"
vstr d1
```

exec varied
```
set g_gametype 0
set fraglimit 20                    // frag limit for all modes (0 for no limit)
set d1 "map q3dm4 ; set nextmap vstr d2"
set d2 "map q3dm5 ; set nextmap vstr d3"
set d3 "map q3dm6 ; set nextmap vstr d4"
set d4 "map q3dm7 ; set nextmap vstr d5"
set d5 "map q3dm8 ; set nextmap vstr d6"
set d6 "map q3dm9 ; set nextmap vstr d7"
set d7 "map q3dm13 ; set nextmap vstr d8"
set d8 "map q3dm14 ; set nextmap vstr d9"
set d9 "map q3dm15 ; set nextmap vstr d10"
set d10 "map q3dm16 ; set nextmap vstr d11"
set d11 "map q3dm17 ; set nextmap vstr d1"
vstr d1
```

exec custom2
```
// Custom set of maps for experimentation
set g_gametype 0
set fraglimit 20
set d1 "map hub3aeroq3 ; set nextmap vstr d2"     // https://ws.q3df.org/map/hub3aeroq3/
set d2 "map hub3tourney1 ; set nextmap vstr d3"   // https://ws.q3df.org/map/hub3tourney1/
set d3 "map cpm1a ; set nextmap vstr d4"          // https://ws.q3df.org/map/cpm1a
set d4 "map ztn3dm1 ; set nextmap vstr d5"        // https://ws.q3df.org/map/ztn3dm1/
set d5 "map alkdm06 ; set nextmap vstr d6"        // https://ws.q3df.org/map/alkdm06/
set d6 "map bal3dm3 ; set nextmap vstr d7"        // https://ws.q3df.org/map/bal3dm3/
set d7 "map simetrik ; set nextmap vstr d8"       // https://ws.q3df.org/map/simetrik/
set d8 "map klzdeadly ; set nextmap vstr d9"      // https://ws.q3df.org/map/klzdeadly/
set d9 "map charon3dm8 ; set nextmap vstr d10"    // https://ws.q3df.org/map/charon3dm8/
set d10 "map auh3dm1; set nextmap vstr d11"       // https://ws.q3df.org/map/auh3dm1/
set d11 "map mksteel; set nextmap vstr d12"       // https://ws.q3df.org/map/mksteel/
set d12 "map akutatourney6; set nextmap vstr d13" // https://ws.q3df.org/map/akutatourney6/
set d13 "map akutatourney8; set nextmap vstr d14" // https://lvlworld.com/media/id:2362
set d14 "map akutadm1; set nextmap vstr d15"      // https://ws.q3df.org/map/akutadm1/
set d15 "map akutadm2; set nextmap vstr d16"      // https://ws.q3df.org/map/akutadm2/
set d16 "map akutadm3; set nextmap vstr d17"      // https://ws.q3df.org/map/akutadm3/
set d17 "map charonq2dm1v2; set nextmap vstr d18" // https://ws.q3df.org/map/charonq2dm1v2/
set d18 "map tabd2map01; set nextmap vstr d1"     // https://ws.q3df.org/map/tabd2map01/
vstr d1
```

exec custom3
```
// 'LvL Pack - The cream off the top' from https://lvlworld.com/review/id:664
set g_gametype 0
set fraglimit 20
set d1 "map natedm2 ; set nextmap vstr d2"       // https://lvlworld.com/review/id:482
set d2 "map ik3dm1 ; set nextmap vstr d3"        // https://lvlworld.com/review/id:20
set d3 "map JAPANDM ; set nextmap vstr d4"       // https://lvlworld.com/review/id:44
set d4 "map mrcq3t3 ; set nextmap vstr d5"       // https://lvlworld.com/review/id:428
set d5 "map ztn3dm2 ; set nextmap vstr d6"       // https://lvlworld.com/review/id:107
set d6 "map lun3dm2 ; set nextmap vstr d7"       // https://lvlworld.com/review/id:423
set d6 "map bal3dm2 ; set nextmap vstr d7"       // https://lvlworld.com/review/id:429
set d7 "map ztn3dm1 ; set nextmap vstr d8"       // https://lvlworld.com/review/id:203
set d8 "map auh3dm2 ; set nextmap vstr d9"       // https://lvlworld.com/review/id:501
set d9 "map shortcircuit ; set nextmap vstr d10" // https://lvlworld.com/review/id:494
set d10 "map cpm8 ; set nextmap vstr d11"        // https://lvlworld.com/review/id:525
set d11 "map auh3dm1 ; set nextmap vstr d12"     // https://lvlworld.com/review/id:614
set d12 "map fff ; set nextmap vstr d13"         // https://lvlworld.com/review/id:551
set d13 "map devdm3 ; set nextmap vstr d14"      // https://lvlworld.com/review/id:591
set d14 "map d3xf1 ; set nextmap vstr d15"       // https://lvlworld.com/review/id:663
set d15 "map tig_den ; set nextmap vstr d1"      // https://lvlworld.com/review/id:307
vstr d1
```

exec custom4
```
// 'LvL & PlanetQuake Pack 2: The Top Peg' from https://lvlworld.com/download/id:929
// KtSdm3 (aka H2SO4) missing due to performance problems
set g_gametype 0
set fraglimit 20
set lvlpq1 "map yog3dm2 ; set nextmap vstr lvlpq2"         // https://lvlworld.com/review/id:585
set lvlpq2 "map bal3dm3 ; set nextmap vstr lvlpq3"         // https://lvlworld.com/review/id:670
set lvlpq3 "map alkdm06 ; set nextmap vstr lvlpq4"         // https://lvlworld.com/review/id:689
set lvlpq4 "map cpm1a ; set nextmap vstr lvlpq5"           // https://lvlworld.com/review/id:701
set lvlpq5 "map cpm11 ; set nextmap vstr lvlpq6"           // https://lvlworld.com/review/id:766
set lvlpq6 "map qxtourney1 ; set nextmap vstr lvlpq7"      // https://lvlworld.com/review/id:784
set lvlpq7 "map saiko_tourney1a ; set nextmap vstr lvlpq8" // https://lvlworld.com/review/id:797
set lvlpq8 "map hub3dm1 ; set nextmap vstr lvlpq9"         // https://lvlworld.com/review/id:822
set lvlpq9 "map hub3aeroq3 ; set nextmap vstr lvlpq10"     // https://lvlworld.com/review/id:836
set lvlpq10 "map bal3dm4 ; set nextmap vstr lvlpq11"       // https://lvlworld.com/review/id:857
set lvlpq11 "map unitooldm4 ; set nextmap vstr lvlpq1"     // https://lvlworld.com/review/id:869
vstr lvlpq1
```

exec custom5
```
// 'LvL Q3A - 20 Years' from https://lvlworld.com/review/id:2401
// Some maps missing due to performance problems
set g_gametype 0
set fraglimit 20
set d1 "map chiropteraDM ; set nextmap vstr d2"   // https://lvlworld.com/review/id:1243
set d2 "map auh3dm1 ; set nextmap vstr d3"        // https://lvlworld.com/review/id:614
set d3 "map d3xf1 ; set nextmap vstr d4"          // https://lvlworld.com/review/id:663
set d4 "map ik3dm2 ; set nextmap vstr d5"         // https://lvlworld.com/review/id:994
set d5 "map fr3dm1 ; set nextmap vstr d6"         // https://lvlworld.com/review/id:637
set d6 "map jof3dm2 ; set nextmap vstr d7"        // https://lvlworld.com/review/id:1757
set d7 "map focal_p132 ; set nextmap vstr d8"     // https://lvlworld.com/review/id:2084
set d8 "map hub3dm1 ; set nextmap vstr d9"       // https://lvlworld.com/review/id:822
set d9 "map hub3aeroq3a ; set nextmap vstr d1"  // https://lvlworld.com/review/id:1717
vstr d1
```

## Putting it all together

You might start a session duelling with another player with `exec 1x1`. Two players join and you switch to another map set with `exec custom3`. At some point 8 players join, so you adjust the fraglimit to 30 with `exec fraglimit 30`.

Picking a map pack for the day presents players with a natural end to the session. Most people drop off once they are presented with a map they've played already that day.