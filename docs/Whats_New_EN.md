# IronHull Arena — What's New

(English only.)

## 2026-12-04
- **New experimental vehicles** (Custom Match / Tester panel):
  - **EXP-31 Hurricane MLRS Truck**: a fast rocket truck whose rear 6-tube rack fires wide HE saturation barrages (rear and side firing arc only; it can't aim straight ahead of the cab).
  - **EXP-32 Kibu Superheavy Multi-Turret**: a 155 t tank with a high-explosive main turret and two front AI sub-turrets that engage close targets.
- **Balance**: EXP-31 rocket damage 255 → 170 and reload 11.2 → 14.0 s. Tier 7: T7-A2S damage 46 → 38, T7-A2 damage 23 → 21, T7-C3 / T7-C3S range 72 → 80.
- **Fix: EXP-27 could only fire 1 of its 3 drum shells per deployment.** It now fires all 3 while deployed; the drum still refills only while packed.
- **EXP-21**: while switching in or out of fixed mode, speed, hull turn, reload and dispersion all use the worse of the two modes until the switch finishes. The skill bar now says Fixed Mode / Mobile Mode.
- **Skill bar shows switch time** ("Switching 1.2 s") for deploy / siege vehicles, and "Drum empty: pack up to reload" when a pack-to-reload vehicle runs dry while deployed.
- **HP bars reworked** (Settings, every item can be turned off):
  - Hold **Alt** (rebindable) to show all HP bars, HP numbers and names.
  - Shield is part of the same bar as HP (blue after green) on one scale, with a tick every 500 HP and a short trail for damage just taken.
  - Own / ally / enemy / other HP bars and HP numbers can each be set to always, only when damaged, or off. Turrets, walls, traps, wild units, drones and cores use the same bar.
  - Colors follow friend / foe (ally green, enemy red) instead of Blue / Red team.
- **HUD detail levels**: Full / Compact (default) / Minimal remove duplicated information; every item can also be toggled under "Battle HUD details".
- **Passages tell you if your vehicle fits**: fragile bridges, rubble and narrow paths your vehicle can't use get red stripes, the label says whether your vehicle can pass, and driving into one tells you why ("Fragile bridge: max 110 t, your vehicle 155 t"). Map labels are split into three toggles (passage limits, terrain effects, objects).
- **Death and respawn**:
  - While waiting to respawn the camera stays where you fell; A/D spectates allies, nearest first. New setting "After death, show".
  - The death screen shows the crystals and core blocks you lost and where they went.
  - Your respawn pick is remembered, the panel always shows where you will spawn and the rule used, and the camera glides to the spawn point instead of jumping.
- **All-out assault warning**: a message 1 minute before the all-out assault, with a countdown at the top left.
- **Time limit made visible**: in the last 5 minutes the top left shows the decision order (core HP → zones held → core tier → total materials) and who is leading; the result screen says which one decided the match.
- **Fix: the time-limit decision skipped core tier** and went straight to materials.
- Drones now have team-colored edges, so both teams' drones can be told apart.
- Upgrade tracks in the B1 line are named after what they actually change on each vehicle (values unchanged).
- Capture point names moved inside the circle so they no longer cover the turret's HP bar.
- Fixes: wide-arc turrets (EXP-31, and the sub-turrets of EXP-13 and EXP-32) no longer get stuck at one edge; the Tester panel's player dropdown no longer closes by itself; EXP-32 sub-turrets are drawn under the main turret; missing English / Korean text for passage limits.

## 2026-12-03
- **Online match (testers)**: host or join a match over the internet or LAN, with an optional password. Pick Blue, Red or Spectate; the host sets each player's permissions (GM panel, side switching, spectator view). Bots fill empty seats and take over when someone disconnects. Only what your team can see is sent to you, so enemies hidden from your team stay hidden.
- Online room redesigned: the host edits every Custom Match option (team sizes, tiers, start level and crystals, bot personalities, rules, class caps, commanders, A/B vehicles, seed, per-player settings) in the same window as offline, and everyone sees the same settings summary. Each player picks any vehicle, not just Tier 1.
- Online room: typing in the password and team-size boxes is no longer interrupted.
- Online security & stability polish: stricter fog-of-war snapshot filtering (hides enemy tactical state, shockwaves, and hidden kill positions), packet size limits, automatic UPnP port cleanup on exit, cross-language reject messages, and fixed offline GM toggle indicators.
- Bugfixes & polish: bots, drones, and turrets no longer fire direct shots into low walls (while keeping vision over them); inapplicable upgrade tracks (such as Overheat Cooling on non-overheat drum vehicles like EXP-25) are now hidden; fixed a giant crosshair reload-flash circle persisting after restarting a match; online room inputs now support Enter to create/join and show clipboard copy confirmation.
- License: **CC BY-NC-SA 4.0**, by IRonROOT578 (GitHub). See LICENSE.txt.

## 2026-12-02
- **New map: Valley & Castle.** A central castle surrounded by abyssal moats with limited entrances, cities in the upper corners, open ground and side valleys to the south. The castle area is sized so its walls can actually cover the moat and approaches with normal weapon ranges.
- **Full vehicle rebalance** across the main routes and the EXP experimental vehicles.
- **Smarter bots**: fast light vehicles now hunt isolated long-range vehicles, and bots use their skills more sensibly.
- **Crosshair rings** now also show charge and belt-change progress.
- The game now starts in **English** by default (switch in Esc → Settings → Language).
- **Main menu fixes**: the Custom Match and Deploy windows no longer run off the screen in English or Korean (the Start / Enter Battle buttons are always visible).

## 2026-12-01
- **No more respawn trading at capture points**: a point that saw fighting in the last 8 seconds, has enemies nearby, or is contested can't be used for respawn.
- **Base respawn is always available.** When the base is under attack you spawn away from the attackers (never behind them) with 2 s extra protection.
- **Spawn protection** ends when you fire or move 45 m away from the spawn point.
- **Manual respawn** (optional setting): deploy with Space or the Respawn button, auto after 15 s.
- **Respawn status while dead**: the panel shows where you'll spawn and why a chosen point is blocked; a green ring marks the expected spawn point on the map and minimap (without revealing enemies you can't see).
- Your own team's walls no longer block friendly shells.

## 2026-11-29
- **Crosshair rings**: inner ring = reload progress, outer ring = shells left in the clip; optional shell flight time.
- **New Stats tab** in the maintenance panel (kills, deaths, K/D, best streak, damage, healing).
- Every new combat hint, effect and sound can be turned off individually in Settings.
- Long-range artillery: press **C** to toggle the long-view camera instead of holding the right mouse button.
- Many English and Korean interface fixes.
