rfgphys @VERSION@ - physics mod for Red Faction Guerrilla Re-Mars-tered
=====================================================================

What it does
------------
- Debris is never removed: buildings you bring down stay as rubble. When the game rebuilds a building (an activity
  starting over, a structure the EDF restores), its rubble goes with it.
- Debris pieces are simulated by NVIDIA PhysX 5 on the graphics card, in a separate process, so piles of tens of
  thousands of pieces keep a high frame rate.
- Debris pieces collide with each other and pile up, explosions throw piles around, and you can stand on heavy
  rubble while lighter pieces get pushed aside.
- Loose parts of buildings, such as the top of a building shot out from under itself and the sections it breaks into,
  are simulated in PhysX as well. They land on the rubble and on each other, tip and roll, crack into sections along
  their weakest links, crush what they land on, and break by what they are made of: glass first, steel last.
- Rubble at rest is drawn the way a standing building is: the pieces of one building lying close together become one
  mesh, and a piece knocked loose leaves it again. A levelled map keeps its frame rate, even seen from high above.
- Vehicles and walkers push rubble out of their way, rockets strike piles, and the sledgehammer and bullets knock
  pieces around. Mods that widen the sledgehammer's blow (Sledge's Sledgehammer Shockwave) throw the rubble too.
- Flying and falling debris still smashes what it hits, as in the game: new pieces stay with the game's own physics
  for two seconds before PhysX takes them over.
- In the heaviest moments the debris keeps its speed: a PhysX step that starts late covers the time since the one
  before, up to two steps' worth ([Experiment] PhysXLateSteps).
- A piece pressed into the ground under a pile stays where it is, partly in it; one thrown through the ground goes
  back on top, and one that still ends up deep under it comes back onto what is there ([Experiment]
  PhysXRescueDepthM).
- The game's own physics (Havok) runs on several CPU cores.
- Tweaks for heavy scenes: no GPU occlusion queries, and small far-away objects cast no shadows.
- The display menu's general page gets two rows: PHYSICS (HAVOK or PHYSX) and KEEP DEBRIS, changed from the main menu
  and taken at the game's next start ([Menu]).
- The mod also runs in OpenRFG64, the game rebuilt as a 64-bit program, as a 64-bit plugin (PhysX then on a thread of
  the game's own process); that build comes with OpenRFG64's packages.

Works in the campaign and in Wrecking Crew. Its changes are never applied in multiplayer.

Requirements
------------
- Red Faction Guerrilla Re-Mars-tered, GOG or Steam version. The mod checks the game executable and stays inactive
  with any other build.
- 64-bit Windows 10 or 11.
- For GPU physics: an NVIDIA graphics card, GTX 16 / RTX 20 series or newer, with a current driver. With any other
  graphics card the debris runs on the CPU instead, which copes with fewer pieces.

Install
-------
The mod comes in two archives:
    rfgphys-@VERSION@-with-asi-loader.zip   everything, including Ultimate ASI Loader 9.7.4 (as dinput8.dll)
    rfgphys-@VERSION@-plugin-only.zip       the same without the loader, for a game that already has one
The mod needs Ultimate ASI Loader, any version from 2018 on, loading .asi files from the scripts folder. Other ASI
loaders may load it without starting it.

Extract the archive into the game folder, the one that contains rfg.exe, and let it merge the folders. In Steam:
right-click the game, Manage, Browse local files; in GOG Galaxy: the game's settings, Manage installation, Show
folder.
It adds:
    dinput8.dll                      Ultimate ASI Loader 9.7.4 (only in the archive with the loader)
    scripts\rfgphys.asi              the mod
    scripts\rfgphys.ini              its settings
    scripts\rfgphysx\                the PhysX process (rfgphysx_host.exe, PhysXGpu_64.dll); keep it next to
                                     rfgphys.asi
    CrashDumps\                      crash reports (see below)

With Sledge (the mod manager), which brings a dinput8.dll of its own that loads only Sledge, this mod's loader goes
in as winmm.dll instead: rename this mod's dinput8.dll to winmm.dll, then extract Sledge (again, if it was there
first). To update this mod later, extract the archive without the loader.

Settings
--------
scripts\rfgphys.ini, explained in the file. Enabled=0 turns the mod off without uninstalling it. The display menu's
PHYSICS and KEEP DEBRIS rows set [Experiment] PhysX and KeepDebris, from the main menu, for the game's next start.
[FlyCamera] is a free camera for screenshots, off as it ships: rfgrt (the path tracing mod) has the same one, on in its
settings; keep only one of them on.

Uninstall
---------
Delete scripts\rfgphys.asi, scripts\rfgphys.ini, scripts\rfgphysx\, scripts\rfgphys_runs\ and CrashDumps\, and
dinput8.dll unless another mod uses it. The mod writes nothing into your saves.

Logs and crash reports
----------------------
Every game session writes scripts\rfgphys_runs\<date-time>-session\rfgphys.log and physx_host.log; the newest 10
sessions are kept. While the CrashDumps folder exists, Ultimate ASI Loader writes a crash dump there (about 60 MB
each) if the game crashes; delete the folder to turn that off. When reporting a problem, include the session folder
and, after a crash, the files from CrashDumps.

Known limitations
-----------------
- Debris lying in an area you leave far behind (roughly half a kilometre and more) is removed when the game unloads
  that area, as the game does with its own debris. Destroyed buildings stay destroyed.
- A piece pressed into the ground under a pile can stay partly in it (see PhysXRescueDepthM in the settings).
- Vehicles and walkers push the pieces but do not feel them: they plough through piles instead of riding over them.
- Where fresh debris lands in a pile, the pile can bubble for a moment, pieces rising and settling again.
- In the heaviest moments, with tens of thousands of pieces moving at once, a step covers at most two steps' worth of
  time: past that the debris moves in slow motion for a while instead of the frame rate dropping.
- PhysX keeps up to 65,536 pieces; past that the farthest from you are removed. PhysXMaxBodies in the settings raises
  it, at the cost of graphics memory and of the game's own memory, which is short: the game is a 32-bit program and
  can address 4 GB whatever your PC has. Each slot takes about 0.4 KB of it, used or not. About 125,000 is the
  suggested most. Up to 262,144 works, but on big maps (custom ones especially) it leaves the game very little or too
  little: it then stops drawing, crashes, or fails with "CreateTexture2D failed with error code 0x8007000e". Each
  session's rfgphys.log shows how much is left ("address space").
- RenderInstances above 65,000 does nothing: the game numbers render instances with 16 bits.
- If the game stops drawing, crashes, or shows "CreateTexture2D failed with error code 0x8007000e", it ran out of
  that memory. Keep PhysXMaxBodies at 125,000 or less and HavokHeapMB at 256. On NVIDIA cards the driver also keeps
  its shader cache for the game in it: once the game's shaders pass 16 MB the cache file is 256 MB, all of it in the
  game's memory. In the NVIDIA Control Panel (Manage 3D settings, Program Settings, rfg.exe), setting Shader Cache
  Size to Disabled should give that back; rfgphys.log names the cache when it is that big.
- A building standing next to a collapse can come loose whole a while later: that is the game's own structural stress.
- Very large piles need a fast CPU and graphics card. Tested on an NVIDIA RTX 4090 with an 8-core CPU.

License
-------
rfgphys is released under the MIT License (rfgphys_licenses\rfgphys-MIT.txt).

Third-party components
----------------------
- Ultimate ASI Loader (https://github.com/ThirteenAG/Ultimate-ASI-Loader), MIT License (in the archive with the
  loader)
- MinHook (https://github.com/TsudaKageyu/minhook), BSD 2-Clause License
- NVIDIA PhysX SDK 5.12 (https://github.com/NVIDIA-Omniverse/PhysX), Apache License 2.0
The license texts are in rfgphys_licenses\.

Misc
----
For more game fixes, visit: https://slop-blog.enkhayzomachines.net/fixes :)
