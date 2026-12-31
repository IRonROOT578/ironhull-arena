IronHull Arena - Windows 64-bit (no install needed) - EARLY ACCESS
====================================================

HOW TO START
1. Extract the whole ZIP to any folder.
2. Double-click "IronHull_Arena.exe".
   - Nothing else to install (.NET and Godot are built in).
   - Keep the "data" and "data_IronHull.Godot_windows_x86_64" folders
     next to the exe.
   - If Windows shows "Windows protected your PC", click
     "More info" -> "Run anyway" (the game is not code-signed).
3. Main menu -> pick a vehicle and a map -> Start. Bots fill both teams.

LANGUAGE
- The game starts in English.
- Change it any time: Esc -> Settings -> Language
  (English / 繁體中文 / 한국어).

BASIC CONTROLS (rebind in Esc -> Settings)
  W A S D        Move (V or F2: switch to tank-style driving)
  Mouse + LMB    Aim and fire        Mouse wheel   Zoom
  Space / F      Skill 1 / Skill 2
  E / Q          Deploy-special / second special (ammo, reload mode)
  1 - 4          Use items
  Tab            Maintenance panel (upgrades, evolution, shop)
  F1             In-game help and vehicle guide
  Alt (hold)     Show all HP bars, HP numbers and names
  Esc            Pause menu and settings

GUIDES (folder "docs")
  How_to_Play_EN.md          How to play (English)
  玩法說明_繁體中文.md         How to play (Traditional Chinese)
  How_to_Play_한국어.md        How to play (Korean)
  Whats_New_EN.md            What's new (English only)

THE GAME
- Top-down 10v10 team tank battle: hold capture points, upgrade your
  team core from Tier 1 to 7, then destroy the enemy core.
- 123 vehicles on 10 routes (32 Tier-7 specializations) plus 54
  experimental EXP vehicles (Custom Match / Tester panel).
- 10 symmetric maps; front/side/rear armor, angles and ricochets.

ONLINE MATCH (TESTERS)
- Main menu -> "Online match (testers)". Every tester enters the same Tester key.
- One tester clicks "Host match" (password optional) and shares the address shown.
- Others type that address (or pick it from "Nearby matches") and click Join.
- Before the start everyone picks Blue / Red / Spectate; the host sets each
  player's permissions (GM panel, side switching, spectator view). Empty seats
  are filled with bots. In a match, press F10 for the room panel.
- If players can't connect, everyone installs ZeroTier, joins the same network,
  and uses the host's ZeroTier address. Details: docs/How_to_Play_EN.md.

EARLY ACCESS / REPORTING PROBLEMS
- This is an early-access tester build: balance and content still change
  between versions. Everything is free and unlocked, including the
  Tester (GM) panel (F9).
- Found a bug or have feedback? Open an issue (a screenshot, the vehicle
  and the map help a lot):
  https://github.com/IRonROOT578/ironhull-arena/issues

LICENSE
- IronHull Arena by IRonROOT578 (GitHub), licensed CC BY-NC-SA 4.0:
  non-commercial, modifications allowed, share alike, credit the author.
  See LICENSE.txt. Bundled Godot / .NET: see THIRD_PARTY_NOTICES.txt.
