# Recommended server configuration

#### baseq3/autoexec.cfg

```
// This script is automatically run when the server starts.
// 1. Engine setings
set vm_game 2
set vm_cgame 2
set vm_ui 2
seta rate "12400"
seta snaps "40"
seta cl_packetdup "1"
set com_hunkmegs 256                     // maximum RAM used by the server

// 2. Server settings
// Note: net_port and sv_hostname are set in separate cfgs to enable multiple servers per machine
//
set sv_master1 "13.36.227.32:27950"      // default is master.ioquake3.org
set sv_master2 ""                        // default is master.ioquake3.org
set dedicated 2                          // 1: dedicated server, but not announced | 2: dedicated server, announced
set sv_pure 0                            // 1: pure server, no altered pk3 files
set g_log server.log                     // log file name
set logfile 0                            // 0:off 1:buffered 2:continuous 3:append to existing
set sv_allowDownload 1                   // enables downloading maps from server. Requires clientside config. See https://openarena.fandom.com/wiki/Manual/Automatic_downloading
set sv_dlURL ""                          // Tell clients to download pk3s from this URL instead of this server. Empty means use this server.
set sv_dlRate 4096                       // Maximum download rate offered to clients (kb/s)
set rconpassword "${RconPassword}"
sets g_needpass 0                        // To set a password set this to 1 and `sets g_password "my-password"`

// 3. Game settings (common across all modes)
//
set sv_maxclients 8                      // max. number of clients than can connect
set g_motd "Enter the Slaughter-Verse!"
set g_allowvote 1                        // allow players to vote for map changes
set timelimit 0                          // time limit in minutes for all modes (0 for no limit)
// Weapon settings
set g_weaponrespawn 5                    // weapon respawn in seconds
set g_inactivity 120                     // kick players after being inactive (in seconds)
set g_forcerespawn 0                     // 0:player has to press primary button to respawn
// Bot settings
set bot_enable 1                         // allow bots on the server
set bot_nochat 1                         // 1: disable bot chatting (recommended!)
set g_spskill 4                          // default skill of bots [1-5]
set bot_minplayers 0                     // fills the server with bots to satisfy the minimum
```

#### baseq3/server.cfg
```
set sv_hostname "My hostname"
set net_port 27960
exec basic_ffa.cfg
```


##### baseq3/basic_ffa.cfg:
```
set g_gametype 0                          //  0       Free for all
set fraglimit 20                          // frag limit for all modes (0 for no limit)
set d1 "map q3dm7 ; set nextmap vstr d2"
set d2 "map q3dm17 ; set nextmap vstr d3"
set d3 "map q3dm6 ; set nextmap vstr d4"
set d4 "map q3dm15 ; set nextmap vstr d1"

vstr d1                                   // load first map in rotation
```

Command to start server 

```
ioq3ded +exec server.cfg
```
