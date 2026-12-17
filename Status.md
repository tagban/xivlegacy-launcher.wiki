# Client status

What works in the XIVLegacy client today, as of **2026-11-19**. "Works" means it was played in the client against [XIVLegacy Server](https://github.com/tagban/xivlegacy-server). Game content (quests, recipes, gear, zones by server data) is tracked on the server wiki's [Status page](https://github.com/tagban/xivlegacy-server/wiki/Status); this page is about the client program itself.

✅ Works · 🔧 Works with a known issue · ❌ Not working · ⬜ Not tested yet

## Platforms

| | Status | Notes |
|---|---|---|
| macOS (Apple Silicon, macOS 13+) | ✅ | Main platform. Draws with Metal. Signed and notarized. macOS 27 supported since 0.1.21. |
| Windows | ✅ | Since 0.1.40 the launcher runs Square Enix's original 1.23b `ffxivgame.exe` with XIVLegacy's fixes and features loaded into it (the stock helper, [#95](https://github.com/tagban/xivlegacy-launcher/pull/95)): 59.6 fps standing in busy Ul'dah on a Ryzen 7950X3D + RTX 4060, against 31.5 fps for our translated client, with far fewer stutters. Needs Microsoft's DirectX 9 (June 2010), which the launcher installs once. `XIVLEGACY_STOCK=Off` in Settings runs the translated client (Direct3D 12 or Vulkan through wgpu). Not code-signed yet. |
| Linux | ⬜ | Not tested yet: we need a Linux machine to test on. The Windows client's Vulkan graphics are the groundwork for it. |
| Steam Deck / controllers | 🔧 | Controller play and the bug-report stick combo work. Full controller-first testing is still to come. |

## The game in the client

| Area | Status | Notes |
|---|---|---|
| Setup from archive.org or your own disc and patches | ✅ | Builds a checked 1.23b install (188,697 files). |
| Login, character list, character creation | ✅ | Faster login since [#1](https://github.com/tagban/xivlegacy-launcher/pull/1). |
| Zones | ✅ | The zone sweep loaded every real zone. Of 111 server zone entries, 85 load and play (4 of them since [server #294](https://github.com/tagban/xivlegacy-server/pull/294)), and 24 are placeholders with no map, which the server now refuses ([server #295](https://github.com/tagban/xivlegacy-server/pull/295)). Most zones load in 3-7 s and use 400-600 MB. Per-zone results: [Status-Zones](https://github.com/tagban/xivlegacy-server/wiki/Status-Zones). |
| Frame rate | ✅ | About 60 fps standing still in every zone tested (Apple Silicon). In busy towns the engine went from 21 to 35 fps in October. |
| Movement and camera | ✅ | Smoother motion and a steady mouse camera ([#6](https://github.com/tagban/xivlegacy-launcher/pull/6), [#10](https://github.com/tagban/xivlegacy-launcher/pull/10), [#13](https://github.com/tagban/xivlegacy-launcher/pull/13)). Knockback slides the player instead of a warp fade ([#23](https://github.com/tagban/xivlegacy-launcher/pull/23)). |
| Combat, battle log | ✅ | Battle messages have their own log tab ([#2](https://github.com/tagban/xivlegacy-launcher/pull/2)). Timed duties show a countdown ([#22](https://github.com/tagban/xivlegacy-launcher/pull/22)). |
| Quests, cutscenes, dialogue | ✅ | 267 of 281 quests played through in the client. |
| Crafting and gathering windows | ✅ | All 5,384 recipes crafted in the client by an automated sweep. |
| Character window stats | ✅ | Gear bonuses show in the Attributes window ([server #292](https://github.com/tagban/xivlegacy-server/pull/292); 100 of 100 pieces checked in the client). |
| Chat, hotbar | ✅ | More solid chat window, profanity filter off, action bar visible outside active mode ([#16](https://github.com/tagban/xivlegacy-launcher/pull/16), [#18](https://github.com/tagban/xivlegacy-launcher/pull/18)). |
| Sound and music | 🔧 | Plays in most zones. A zone-in crash in the sound filter is fixed in [#27](https://github.com/tagban/xivlegacy-launcher/pull/27); released in 0.1.24. |
| Bug reports from the game | ✅ | Ctrl+F12, or both sticks held for a second, sends a screenshot and logs to the server ([#5](https://github.com/tagban/xivlegacy-launcher/pull/5)). |
| Launcher Settings and launch profiles | 🔧 | **Settings…** (or Start on a gamepad) sets sound and volume, resolution, window / borderless / full screen, VSync, the graphics API (Windows) and the test switches before Join. A drop-down beside Join picks Speed test A–I or P (the profiler, Windows) for one Join and tags the bug report `!bug speed X`. Tested on macOS; not clicked on Windows yet ([#41](https://github.com/tagban/xivlegacy-launcher/pull/41), 0.1.28). |

## Stability fixes

| Fix | PR | Released in |
|---|---|---|
| Lua script errors no longer close the game | [#15](https://github.com/tagban/xivlegacy-launcher/pull/15) | 0.1.22 |
| No more running out of memory after many zone changes (Waking Sands crash) | [#17](https://github.com/tagban/xivlegacy-launcher/pull/17), [#20](https://github.com/tagban/xivlegacy-launcher/pull/20) | 0.1.23 |
| The client leaves the world when the server stops answering, instead of freezing | [#21](https://github.com/tagban/xivlegacy-launcher/pull/21) | 0.1.24 |
| Crash when an actor was deleted (a translation bug overwrote type names) | [#24](https://github.com/tagban/xivlegacy-launcher/pull/24) | 0.1.24 |
| Actor lookup by id ignores freed actors | [#25](https://github.com/tagban/xivlegacy-launcher/pull/25) | 0.1.24 |
| Camera lookup only counts a live character (also stops the camera flipping on the Ul'dah stairs) | [#26](https://github.com/tagban/xivlegacy-launcher/pull/26) | 0.1.24 |
| Zone-in crash in the sound filter | [#27](https://github.com/tagban/xivlegacy-launcher/pull/27) | 0.1.24 |
| The game no longer closes at startup when a controller is plugged in (Windows) | [#32](https://github.com/tagban/xivlegacy-launcher/pull/32) | 0.1.24 |
| The camera no longer stops while you keep running, then swings back and turns you (Windows, Ul'dah near Dural Tharal; confirmed on Windows) | [#39](https://github.com/tagban/xivlegacy-launcher/pull/39) | 0.1.27 |
| The Monster Mode camera no longer calls into the game for a normal character body | [#38](https://github.com/tagban/xivlegacy-launcher/pull/38) | 0.1.27 |
| The Journal's Map button opens the map for every quest (around the player when the quest has no map marker; it used to show an empty window) | [#47](https://github.com/tagban/xivlegacy-launcher/pull/47) | 0.1.31 |
| First Join finishes on Windows PCs with less memory: the game build runs only as many compilers as free memory holds and retries failed files alone (it used to fail with "compiling the game failed") | [#49](https://github.com/tagban/xivlegacy-launcher/pull/49) | 0.1.32 |
| The game closes right away on Quit, Cmd+Q, the close button or a plain `kill`; a test client used to hang there until `kill -9` ([#62](https://github.com/tagban/xivlegacy-launcher/issues/62)) | [#63](https://github.com/tagban/xivlegacy-launcher/pull/63) | 0.1.35 |
| The party list shows NPC party members' HP and MP numbers (the opening battle's helpers) instead of ??? (server issue [#346](https://github.com/tagban/xivlegacy-server/issues/346), with server [#439](https://github.com/tagban/xivlegacy-server/pull/439)) | [#66](https://github.com/tagban/xivlegacy-launcher/pull/66) | 0.1.35 |
| In-place cutscenes and NPC talks no longer crash while clearing characters: the actor-listener loop skips destroyed listeners and bad entries (Nogeloix, the Ascilia echo, Anaidjaa; issue [#64](https://github.com/tagban/xivlegacy-launcher/issues/64)) | [#73](https://github.com/tagban/xivlegacy-launcher/pull/73), [#74](https://github.com/tagban/xivlegacy-launcher/pull/74) | 0.1.36 |
| Windows: the camera stops turning when you let go of right-click, even on a quick click at low frame rates (issue [#65](https://github.com/tagban/xivlegacy-launcher/issues/65); not yet tried on Windows) | [#68](https://github.com/tagban/xivlegacy-launcher/pull/68) | not released yet |
| Tab-targeting while monsters stream in no longer crashes on a freed texture: a material texture that is no longer a real object is drawn with the default texture and logged (`[textures]`), so the next sighting shows what freed it (issue [#76](https://github.com/tagban/xivlegacy-launcher/issues/76); seen once, not reproduced; `XIVLEGACY_TEXCHECK=0` turns it off) | [#77](https://github.com/tagban/xivlegacy-launcher/pull/77) | 0.1.37 |
| Arriving in Ul'dah by airship no longer crashes when the game's fixed pool of four 512-byte blocks runs out: the client adds a block instead of the game's deliberate null write, and logs `[pools]` (issue [#71](https://github.com/tagban/xivlegacy-launcher/issues/71); `XIVLEGACY_POOLGROW=0` turns it off) | [#79](https://github.com/tagban/xivlegacy-launcher/pull/79) | 0.1.38 |
| The crash log's own stack scans stop at the top of the running thread's or fiber's stack, so they can't fault reading a block another thread is freeing (issue [#84](https://github.com/tagban/xivlegacy-launcher/issues/84), a teleport into Limsa) | [#85](https://github.com/tagban/xivlegacy-launcher/pull/85) | 0.1.38 |
| Windows: the game's main loop runs beside the guest lock, and its next tick runs while the frame draws (pipelined pacing), by default. Windows test PC, Ul'dah: standing 32 → 35.5 fps, turning 30 → 40.6 fps, worst turning frame 106 → 38 ms (`XIVLEGACY_PARALLEL=0` / `XIVLEGACY_PACEPIPE=0`, or Settings, turn them off) | [#88](https://github.com/tagban/xivlegacy-launcher/pull/88) | 0.1.39 |
| game.log notes the frame rate, slowest frame and draws once a minute, plus the CPU, threads and memory, with no switch, so every player's Ctrl+F12 report shows how the game runs on their machine (`[perf]` lines) | [#90](https://github.com/tagban/xivlegacy-launcher/pull/90) | 0.1.39 |
| [#92](https://github.com/tagban/xivlegacy-launcher/pull/92) | Sound: game.log names the sound device, or why there is none, and tries again every 5 s; bug reports get an audio line; fewer missing-file lines (issue #91; 0.1.40) | 2026-12-15 |
| [#94](https://github.com/tagban/xivlegacy-launcher/pull/94) | Files: the game's repeat checks for optional files 1.23b never shipped are answered from memory, with no disk check and no log line (issue #93; 0.1.40) | 2026-12-15 |
| [#95](https://github.com/tagban/xivlegacy-launcher/pull/95) | Windows: the original 1.23b game with our crash fixes, bug reports (click in chat, Ctrl+F12 or Alt+F12, then !bug), sound settings, file features, knockback slides and the monster camera loaded into it, about twice as fast; the opening notice explains bug reports (0.1.40) | 2026-12-15 |
| [#99](https://github.com/tagban/xivlegacy-launcher/pull/99) | Windows original game: the VSync setting applies, XIVLEGACY_FPS shows the frame rate on screen, XIVLEGACY_STOCK_FPSCAP raises the game's own 60 fps limit, the monster camera and party NPC numbers work, and launcher.log records how the game closed (0.1.41) | 2026-12-16 |
| [#101](https://github.com/tagban/xivlegacy-launcher/pull/101) | Crash log (diagnostics for issue #76): a texture guard hit names the heap block holding the handle and texture, live or freed, and the nearest recorded free with its age and callers | 2026-12-16 |
| [#103](https://github.com/tagban/xivlegacy-launcher/pull/103) | Windows original game: fullscreen runs as a borderless window so tabbing out no longer closes the game with "Unable to detect DirectX device" (#102), and mouse points are scaled to the game's resolution in that window; XIVLEGACY_STOCK_BORDERLESS=0 brings back the game's own fullscreen |
| [#105](https://github.com/tagban/xivlegacy-launcher/pull/105) | Windows original game: bug reports carry each controller's state and its last 32 button changes (for #104); XIVLEGACY_CONTROL key file and `--play-stock` let a test rig drive the original game, including under Wine |

The last release is **0.1.41** (2026-12-16), for Windows and macOS (notarized): on Windows the VSync setting now applies to the original game, XIVLEGACY_FPS shows the frame rate on screen, XIVLEGACY_STOCK_FPSCAP raises the game's own 60 fps limit, the monster camera and party NPC numbers work there, and launcher.log records how the game closed ([#99](https://github.com/tagban/xivlegacy-launcher/pull/99)); macOS unchanged. 0.1.40 (2026-12-15): Windows runs Square Enix's original 1.23b game with our fixes loaded into it, about twice as fast ([#95](https://github.com/tagban/xivlegacy-launcher/pull/95)). 0.1.39 (2026-12-14), for Windows and macOS (notarized): Windows runs the main loop beside the drawing thread with pipelined pacing by default, about 10% faster standing and a third faster turning with far smaller stutters ([#88](https://github.com/tagban/xivlegacy-launcher/pull/88)), and game.log notes the frame rate and the machine once a minute so player reports show their speed ([#90](https://github.com/tagban/xivlegacy-launcher/pull/90)); no game remake. 0.1.38 (2026-12-12): the airship-arrival crash when a small memory pool runs out ([#79](https://github.com/tagban/xivlegacy-launcher/pull/79)) and a crash in the crash log's own stack scan on teleports ([#85](https://github.com/tagban/xivlegacy-launcher/pull/85)) are fixed; the first Join remakes the game. 0.1.37 (2026-12-01): a freed texture no longer crashes the game, it is drawn as the default texture and logged as `[textures]` ([#77](https://github.com/tagban/xivlegacy-launcher/pull/77)); the first Join remakes the game. 0.1.36 (2026-11-29): in-place cutscenes and NPC talks no longer crash while clearing characters ([#73](https://github.com/tagban/xivlegacy-launcher/pull/73), [#74](https://github.com/tagban/xivlegacy-launcher/pull/74)), a quick right-click on Windows is no longer lost ([#68](https://github.com/tagban/xivlegacy-launcher/pull/68)), crash logs name the running Lua script ([#72](https://github.com/tagban/xivlegacy-launcher/pull/72)), and a translation older than the current patches is remade ([#70](https://github.com/tagban/xivlegacy-launcher/pull/70)); the first Join remakes the game. 0.1.35 (2026-11-26): the party list shows NPC party members' HP and MP numbers instead of ??? ([#66](https://github.com/tagban/xivlegacy-launcher/pull/66), with server [#439](https://github.com/tagban/xivlegacy-server/pull/439)), and quitting closes the game right away ([#63](https://github.com/tagban/xivlegacy-launcher/pull/63)). 0.1.34 (2026-11-23): fixes the 13001 lobby TIMEOUT after signing in with 0.1.33, which handed the game the sign-in web address instead of the server's name ([#53](https://github.com/tagban/xivlegacy-launcher/pull/53)). 0.1.33 (2026-11-23): sign-in is encrypted over HTTPS when the server offers it, as xiv.ffxi.cc does now; Secure / Not encrypted shows next to the server ([#51](https://github.com/tagban/xivlegacy-launcher/pull/51), with server [#383](https://github.com/tagban/xivlegacy-server/pull/383)). 0.1.32 (2026-11-21): First Join finishes on Windows PCs with less memory, because making the game runs only as many compilers as free memory holds and retries failed files alone ([#49](https://github.com/tagban/xivlegacy-launcher/pull/49)). 0.1.31 (2026-11-20): the Journal's Map button opens the map for every quest, around the player when the quest has no map marker ([#47](https://github.com/tagban/xivlegacy-launcher/pull/47), with server [#332](https://github.com/tagban/xivlegacy-server/pull/332)). 0.1.30 made the arrow keys, number pad 1–9 and Num Lock no longer start the menu naps, which halved the frame rate while running with FFXI-style controls; Direct3D 12 is the Windows default; Speed tests H (no frame pacing), I (no menu naps) and P (profiler) ([#45](https://github.com/tagban/xivlegacy-launcher/pull/45)). 0.1.29 turned on the Windows speed changes ([#31](https://github.com/tagban/xivlegacy-launcher/pull/31)) and made Speed tests A–G work. 0.1.28 added a Settings screen in the launcher and launch profiles for the Windows speed tests (in 0.1.28 only Speed test A and G changed anything). 0.1.27 fixed the Windows camera: it no longer freezes, swoops back or turns the character when it passes near an NPC on Windows (confirmed on Windows), and the Monster Mode camera no longer calls into the game for player bodies. 0.1.26 fixed the Windows game build (0.1.24 and 0.1.25 failed to link on players' PCs); 0.1.25 added the Monster Points shop window and 0.1.24 the stability fixes above.

## Known issues

| Issue | Status |
|---|---|
| Peasants Ward loads, but the world around its NPCs renders black | ❌ under investigation |
| The Cieldalaes has no sound (the zone has no music set) | 🔧 server data |
| Two rare crashes (a null read at ca2f90 and a pure virtual call) | 🔧 seen once each, not reproduced |
| Sound clamp ([#27](https://github.com/tagban/xivlegacy-launcher/pull/27)) not yet tried in a release build (0.1.24) | ⬜ |
| Camera stop fix ([#39](https://github.com/tagban/xivlegacy-launcher/pull/39)) on Windows | ✅ confirmed on Windows in 0.1.27: the camera moves continuously |
| Launcher Settings screen ([#41](https://github.com/tagban/xivlegacy-launcher/pull/41)) on Windows | ⬜ not clicked on Windows yet (0.1.28) |
| Windows speed ([#31](https://github.com/tagban/xivlegacy-launcher/pull/31), [#45](https://github.com/tagban/xivlegacy-launcher/pull/45)) | ✅ speed tests 2026-11-19 found the menu naps; running about 2x faster in 0.1.30. Frame pacing off (Speed test H) is about 10% faster standing, kept on for smooth running |

## All client changes

| PR | Change | Merged |
|---|---|---|
| [#1](https://github.com/tagban/xivlegacy-launcher/pull/1) | Faster login and loading | 2026-10-27 |
| [#2](https://github.com/tagban/xivlegacy-launcher/pull/2) | Battle messages in a tab of the main log window | 2026-10-28 |
| [#3](https://github.com/tagban/xivlegacy-launcher/pull/3) | Keep the log of a game that closed right after starting | 2026-10-28 |
| [#4](https://github.com/tagban/xivlegacy-launcher/pull/4) | Snappier windows: load at full speed after a tap | 2026-10-28 |
| [#5](https://github.com/tagban/xivlegacy-launcher/pull/5) | Bug-report key: Ctrl+F12 or both sticks held | 2026-10-28 |
| [#6](https://github.com/tagban/xivlegacy-launcher/pull/6) | Steadier mouse camera | 2026-10-28 |
| [#8](https://github.com/tagban/xivlegacy-launcher/pull/8) | The "A Word to Our Players" box in XIVLegacy's words | 2026-10-28 |
| [#10](https://github.com/tagban/xivlegacy-launcher/pull/10) | Steady mouse camera during a drag | 2026-10-29 |
| [#13](https://github.com/tagban/xivlegacy-launcher/pull/13) | 0.1.20: smoother motion, faster engine | 2026-10-29 |
| [#14](https://github.com/tagban/xivlegacy-launcher/pull/14) | macOS 27 support (0.1.21) | 2026-10-29 |
| [#15](https://github.com/tagban/xivlegacy-launcher/pull/15) | Survive Lua script errors | 2026-10-30 |
| [#16](https://github.com/tagban/xivlegacy-launcher/pull/16) | Action bar shown outside active mode | 2026-11-02 |
| [#17](https://github.com/tagban/xivlegacy-launcher/pull/17), [#20](https://github.com/tagban/xivlegacy-launcher/pull/20) | No more running out of memory after zone changes (0.1.23) | 2026-11-03 |
| [#18](https://github.com/tagban/xivlegacy-launcher/pull/18), [#19](https://github.com/tagban/xivlegacy-launcher/pull/19) | Solid chat window, profanity filter off (0.1.22) | 2026-11-03 |
| [#21](https://github.com/tagban/xivlegacy-launcher/pull/21) | Leave the world when the server stops answering | 2026-11-08 |
| [#22](https://github.com/tagban/xivlegacy-launcher/pull/22) | Countdown for timed duties | 2026-11-07 |
| [#23](https://github.com/tagban/xivlegacy-launcher/pull/23) | Knockback slides the player | 2026-11-07 |
| [#24](https://github.com/tagban/xivlegacy-launcher/pull/24) | Actor-delete crash fix | 2026-11-08 |
| [#25](https://github.com/tagban/xivlegacy-launcher/pull/25) | Guard the actor lookup against freed actors | 2026-11-09 |
| [#26](https://github.com/tagban/xivlegacy-launcher/pull/26) | Camera lookup fix | 2026-11-13 |
| [#27](https://github.com/tagban/xivlegacy-launcher/pull/27) | Sound filter zone-in crash fix | 2026-11-14 |
| [#28](https://github.com/tagban/xivlegacy-launcher/pull/28) | Monster Mode: the camera scales to the monster body, and monster moves show icons on the hotbar in place of "Undefined" | 2026-11-17 |
| [#32](https://github.com/tagban/xivlegacy-launcher/pull/32) | A controller plugged in at startup no longer closes the game | 2026-11-18 |
| [#33](https://github.com/tagban/xivlegacy-launcher/pull/33) | Release 0.1.24 | 2026-11-18 |
| [#34](https://github.com/tagban/xivlegacy-launcher/pull/34) | Monster Mode: the Monster Points shop window lists the monster vendors' goods (with the server's monstermode module on); released in 0.1.25 | 2026-11-18 |
| [#35](https://github.com/tagban/xivlegacy-launcher/pull/35) | Release 0.1.25 | 2026-11-18 |
| [#36](https://github.com/tagban/xivlegacy-launcher/pull/36) | Windows: the launcher's game build includes the actor-lookup and camera-follow hooks, so the game links again on players' PCs (broken since 0.1.24); a test now catches a missing hook; released in 0.1.26 | 2026-11-18 |
| [#37](https://github.com/tagban/xivlegacy-launcher/pull/37) | Release 0.1.26 | 2026-11-18 |
| [#38](https://github.com/tagban/xivlegacy-launcher/pull/38) | Monster Mode camera: no calls into the game for a normal character body; `XIVLEGACY_ACTORLOOKUP=0` switches the camera's actor lookup check off (for testing); in 0.1.27 | 2026-11-18 |
| [#39](https://github.com/tagban/xivlegacy-launcher/pull/39) | Camera: the "is something locked on?" test uses the same checked lookup as the camera, so the camera no longer gets stuck in lock-on mode with nothing to follow (Windows camera stopping near Dural Tharal); in 0.1.27 | 2026-11-18 |
| [#40](https://github.com/tagban/xivlegacy-launcher/pull/40) | Release 0.1.27 | 2026-11-18 |
| [#41](https://github.com/tagban/xivlegacy-launcher/pull/41) | Launcher: a Settings screen (sound, volume, resolution, window mode, VSync, graphics API, test switches) applied at Join, and launch profiles for speed tests A–G that tag the bug report; in 0.1.28 | 2026-11-19 |
| [#43](https://github.com/tagban/xivlegacy-launcher/pull/43) | Release 0.1.28 | 2026-11-19 |
| [#31](https://github.com/tagban/xivlegacy-launcher/pull/31) | Windows speed: the game prefers the big-cache cores (Ryzen X3D), models stay on the graphics card, spinning threads nap, waiting threads are woken one at a time; each can be switched off (Speed tests B–F); in 0.1.29 | 2026-11-19 |
| [#44](https://github.com/tagban/xivlegacy-launcher/pull/44) | Release 0.1.29 | 2026-11-19 |
| [#45](https://github.com/tagban/xivlegacy-launcher/pull/45) | Windows speed: arrows, number pad 1–9 and Num Lock no longer start the menu naps (running 2x faster); Direct3D 12 by default; translated code reads the guest base once; the launcher replaces a changed host of the same size; Speed tests H, I, P, a Windows sampling profiler and frame-pacing timings in the fps log; in 0.1.30 | 2026-11-19 |
| [#46](https://github.com/tagban/xivlegacy-launcher/pull/46) | Release 0.1.30 | 2026-11-19 |
| [#47](https://github.com/tagban/xivlegacy-launcher/pull/47) | Journal: the Map button opens the map for every quest, around the player when the quest has no map marker (with server [#332](https://github.com/tagban/xivlegacy-server/pull/332)); in 0.1.31 | 2026-11-19 |
| [#48](https://github.com/tagban/xivlegacy-launcher/pull/48) | Release 0.1.31 | 2026-11-20 |
| [#49](https://github.com/tagban/xivlegacy-launcher/pull/49) | Making the game: compilers fit free memory, failed files retried alone (Windows First Join out-of-memory fix); in 0.1.32 | 2026-11-21 |
| [#50](https://github.com/tagban/xivlegacy-launcher/pull/50) | Release 0.1.32 | 2026-11-21 |
| [#51](https://github.com/tagban/xivlegacy-launcher/pull/51) | Sign in over HTTPS when the server offers it (server [#383](https://github.com/tagban/xivlegacy-server/pull/383)); plain HTTP only for servers that never offered HTTPS; Secure / Not encrypted next to the server; 3 s connect timeout; in 0.1.33 | 2026-11-23 |
| [#52](https://github.com/tagban/xivlegacy-launcher/pull/52) | Release 0.1.33 | 2026-11-23 |
| [#53](https://github.com/tagban/xivlegacy-launcher/pull/53) | Fix 13001 lobby TIMEOUT from 0.1.33: the game gets the server's name, not the sign-in URL; the game keeps only the host if handed a URL; in 0.1.34 | 2026-11-23 |
| [#54](https://github.com/tagban/xivlegacy-launcher/pull/54) | Release 0.1.34 | 2026-11-23 |
| [#58](https://github.com/tagban/xivlegacy-launcher/pull/58) | Test clients walk themselves to a spot: `walkto` / `walkpath` on the control fifo, fed by the server's route planner (server [#385](https://github.com/tagban/xivlegacy-server/pull/385), `tools/nav`); `rclick`; `XIVLEGACY_LOBBY_PORT` for a second local server; test builds only, not in a release yet | 2026-11-24 |
| [#63](https://github.com/tagban/xivlegacy-launcher/pull/63) | Quitting flushes only stdout and stderr, so a quit (SIGTERM, Cmd+Q, the close button) no longer waits on a stream another thread is reading; test clients exit on a plain `kill` (fixes [#62](https://github.com/tagban/xivlegacy-launcher/issues/62)) | 2026-11-24 |
| [#66](https://github.com/tagban/xivlegacy-launcher/pull/66) | Party list: NPC party members show their HP and MP numbers, not ??? (server [#346](https://github.com/tagban/xivlegacy-server/issues/346), [#439](https://github.com/tagban/xivlegacy-server/pull/439)); `XIVLEGACY_PARTY_NUMBERS=0` turns it off | 2026-11-26 |
| [#67](https://github.com/tagban/xivlegacy-launcher/pull/67) | Release 0.1.35 | 2026-11-26 |
| [#68](https://github.com/tagban/xivlegacy-launcher/pull/68) | Windows: a right-click let go before the camera drag's relative mouse mode starts no longer sticks, so the camera stops turning (issue [#65](https://github.com/tagban/xivlegacy-launcher/issues/65)) | 2026-11-26 |
| [#69](https://github.com/tagban/xivlegacy-launcher/pull/69) | Test client walker: no longer cuts the inside of sharp turns (the ramp at Gridania's Roost south exit, server issue [#458](https://github.com/tagban/xivlegacy-server/issues/458)) | 2026-11-26 |
| [#70](https://github.com/tagban/xivlegacy-launcher/pull/70) | Builds refuse a translation made before the current patches (issue [#60](https://github.com/tagban/xivlegacy-launcher/issues/60); the cause of server [#388](https://github.com/tagban/xivlegacy-server/issues/388) on test clients); `XIVLEGACY_STALE_TRANSLATION=1` builds anyway | 2026-11-26 |
| [#72](https://github.com/tagban/xivlegacy-launcher/pull/72) | Crash logs show the Lua coroutine a crash was running, a script error's message, and the caller on an unhandled-exception exit; `luastate` on test clients (diagnostics for issues [#61](https://github.com/tagban/xivlegacy-launcher/issues/61) and [#59](https://github.com/tagban/xivlegacy-launcher/issues/59), not a fix) | 2026-11-29 |
| [#73](https://github.com/tagban/xivlegacy-launcher/pull/73) | An actor being destroyed skips listeners that were destroyed without leaving its list (a `_purecall` or freed vtable), which crashed in-place cutscenes and talks (Nogeloix, the Ascilia echo; issue [#64](https://github.com/tagban/xivlegacy-launcher/issues/64), still open for the Anaidjaa signal-10 sighting) | 2026-11-29 |
| [#74](https://github.com/tagban/xivlegacy-launcher/pull/74) | The actor-listener loop from #73 also skips a list entry that isn't a valid pointer, the likely cause of the Anaidjaa crash (issue [#64](https://github.com/tagban/xivlegacy-launcher/issues/64), closed after a Gridania Man1g0 run passed); replaces #73's two patches with one | 2026-11-29 |
| [#75](https://github.com/tagban/xivlegacy-launcher/pull/75) | Release 0.1.36 | 2026-11-29 |
| [#77](https://github.com/tagban/xivlegacy-launcher/pull/77) | Texture bind check (hook at 0xC1D4A8, module ABI 8): a material texture whose memory was freed and reused (the LightEnv magic `VETL`) becomes the default texture instead of crashing; logs the handle, sampler and draw (issue [#76](https://github.com/tagban/xivlegacy-launcher/issues/76)) | 2026-11-30 |
| [#78](https://github.com/tagban/xivlegacy-launcher/pull/78) | Release 0.1.37 | 2026-12-01 |
| [#81](https://github.com/tagban/xivlegacy-launcher/pull/81) | Test client walker: trusts an actor object's own position block over drawn copies, so it no longer locks onto a copy at an NPC's spot (facing 0.000) after login or a talk (issue [#80](https://github.com/tagban/xivlegacy-launcher/issues/80)); `XIVLEGACY_WALKSCAN=1` lists the candidates; test builds only | 2026-12-12 |
| [#79](https://github.com/tagban/xivlegacy-launcher/pull/79) | Crash fix: when the game's fixed pool of four 512-byte blocks runs out, the client now adds a block instead of crashing on purpose (issue #71, the airship-arrival crash). Logs a [pools] line when it happens. | 2026-12-12 |
| [#83](https://github.com/tagban/xivlegacy-launcher/pull/83) | Test walk tool: in field zones it no longer fills its player search with ground points, so it finds the player every time (issue #82). Test tool only; the game client is unchanged. | 2026-12-12 |
| [#85](https://github.com/tagban/xivlegacy-launcher/pull/85) | Crash fix: the client's own crash log could crash the game while scanning the stack, for example on a teleport into Limsa. Its stack scans now stop at the top of the stack in use (issue #84). | 2026-12-12 |
| [#86](https://github.com/tagban/xivlegacy-launcher/pull/86) | Release 0.1.38 | 2026-12-12 |
| [#88](https://github.com/tagban/xivlegacy-launcher/pull/88) | Windows speed: the main loop runs beside the guest lock and the next tick runs while the frame draws, by default on Windows (tested by the owner on Windows: much better) | 2026-12-14 |
| [#89](https://github.com/tagban/xivlegacy-launcher/pull/89) | Release 0.1.39 | 2026-12-14 |
| [#90](https://github.com/tagban/xivlegacy-launcher/pull/90) | game.log: frame rate once a minute and the machine, for every player, so bug reports show player speed | 2026-12-14 |

Found a problem? Press Ctrl+F12 in the game, or tell us on the [XIVLegacy Discord](https://discord.gg/D9k3khqvy8).
