# UNITY-VR-MOD-KIT
Make a VR mod for a Unity game together with Claude


<img width="1254" height="1254" alt="KingEJ Unity Flat2 VR" src="https://github.com/user-attachments/assets/0d1b25c5-4df6-4d62-8559-c85a5274314d" />

UNITY VR MOD KIT  -  make a VR mod for a Unity game together with Claude
=========================================================================

This kit lets you (and Claude) turn a flat Unity PC game into a VR game, step by step, the same way the
mods in reference_mods/ were made (15 games so far). You don't need to know how to program: you play,
send Claude the log file and screenshots, and Claude writes and builds the mod.

WHAT YOU NEED
  * A Windows PC with a VR headset that works with OpenXR (Quest via Link / Air Link / Virtual Desktop,
    or SteamVR headsets). The headset's software must be the "OpenXR runtime".
  * The Unity game (PC version).
  * Claude with file uploads and code tools (claude.ai with the code / file features on, or Claude Code).

WHAT YOU GET (two zips)
  Unity_VR_Mod_Kit.zip  - for CLAUDE (upload it in the chat). Small enough to upload.
    - START_HERE.txt ............... this file (for you)
    
    - 1_FIRST_MESSAGE.txt .......... the message you paste into Claude to start (fill in the blanks)
    
    - 2_CLAUDE_GUIDE.md ............ the full method, for Claude
    
    - 3_FEATURE_CHECKLIST.md ....... everything a mod can have - tick what you want
    
    - 4_TROUBLESHOOTING.md ......... problems seen before and how they were fixed
    
    - Request_Builder.html ......... open in your browser: tick features, it writes your request for you
    
    - reference_mods/ .............. full source code of 15 finished VR mods (Claude copies from these)
    
    - tools/ ....................... small programs Claude uses to look inside the game's code
    
    - build_refs/ .................. the VR bridge DLLs + BepInEx files Claude compiles against

  Unity_VR_Runtime.zip  - for YOUR PC (don't upload): BepInEx mod loaders + VR bridge DLLs
       BepInEx_win_x64_5.4.23.5 ........ for 64-bit Mono games
       BepInEx_win_x86_5.4.23.6 ........ for 32-bit Mono games
       BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.788 ... for IL2CPP games

STEP BY STEP
  1. Find out what kind of Unity game it is (Claude can do this from the log, but it helps):
       - Open the game folder. If there is a file "GameAssembly.dll" -> IL2CPP game.
         If there is a folder "<GameName>_Data\Managed" with "Assembly-CSharp.dll" -> Mono game.
       - 64-bit or 32-bit: almost every new game is 64-bit. Old games (before ~2018) can be 32-bit.
  2. Install the matching BepInEx from Unity_VR_Runtime.zip : copy everything INSIDE that BepInEx folder (winhttp.dll,
     doorstop_config.ini, the BepInEx folder...) into the game folder, next to the game's .exe.
  3. Start the game once and quit. BepInEx makes the folder BepInEx\ and the file BepInEx\LogOutput.log
     (IL2CPP games: the first start takes long - it builds BepInEx\interop).
  4. Make a zip for Claude:
       - Mono game: zip the folder <GameName>_Data\Managed  -> Managed.zip
       - IL2CPP game: zip the folder BepInEx\interop       -> interop.zip
         (it is in the GAME folder -> BepInEx -> interop, full of DLLs like Assembly-CSharp.dll, usually 10-60 MB.
          NOT <GameName>_Data\il2cpp_data - that folder only has metadata and is no use to Claude.)
  5. Open Request_Builder.html, tick what you want (or just start with the basics), copy the text.
  6. In a new Claude chat, upload: Unity_VR_Mod_Kit.zip, LogOutput.log and Managed.zip / interop.zip.
     Paste the first message (1_FIRST_MESSAGE.txt or the Request Builder text). If a zip is too big to
     upload, split it (e.g. upload only the reference mods Claude asks for).
  7. Claude sends back a zip like GameName_VR_v0.1.0.zip. Copy its BepInEx folder into the game folder
     (merge). Start your VR runtime FIRST, then the game.
  8. Play. Then send Claude: BepInEx\LogOutput.log (always), screenshots / what is wrong, what you want next.
     Claude sends v0.1.1, v0.1.2... Repeat. One or two problems per message works best.

TIPS (learnt the hard way)
  * Always send the LOG after each try - most fixes come from it. The mod writes a "report" into it.
  * Say exactly what you see ("the gun is 30 cm to the left", "menus are upside down"). Screenshots help a lot.
  * If a new version is worse, say "go back to v0.1.X" - Claude keeps every version.
  * Tell Claude which button you want for what (e.g. "hold left grip + Y = pause").
  * Every mod has a VR settings menu in the headset: hold both stick clicks for 1.2 seconds.
  * The config file BepInEx\config\<name>.vr.cfg can be edited while the game runs.
  * Start simple: get the view, controls and menus working first, then add hands / weapons / HUD.

Credits: OpenXR.dll bridge by Astien (free, non-commercial - see OpenXR_bridge_LICENSE.txt and keep it with
any mod you share). BepInEx (LGPL). openvr_api.dll by Valve (BSD). Mods made by the user and Claude.e
