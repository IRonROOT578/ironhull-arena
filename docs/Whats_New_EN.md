# IronHull Arena — What's New

(English only.)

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
