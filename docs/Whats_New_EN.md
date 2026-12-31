# IronHull Arena — What's New

(English only.)

## 2026-12-31
- **Full Tech-Tree & Tier-7 Remake + Cross-Tier Balance**:
  - Reworked the 123-vehicle mainline tech tree and all **32 Tier-7 specializations** (M0–M4) alongside a cross-tier balance pass, turret/ramming contact tuning, and improved bot role behavior.
  - Added batch T7 selection, AI personality, per-item behavior, and match-start presets in the player/AI roster.
- **New Experimental Vehicles (up to EXP-54) & Mode-Switch Rules**:
  - **EXP-54 Quad-Form Transformer**: switches between **Normal**, **Limited-Arc Firepower**, **Recon**, and **Tank** forms, each with its own hull silhouette, hitbox, stats, and direct-switch skills (`Space` Tank / `F` Recon / `Q` Normal / `E` Firepower).
  - **EXP-53** 3-step linear gear shift and **EXP-52** limb energy economy (load scaling, energy tiers, continuous grapple hold).
  - **Mode-switch anti-abuse**: switching stances or siege modes locks weapons and introduces multi-dimensional transition vulnerability.
- **HUD, Vital Bars & Spectate UX Overhaul**:
  - **Independent vital bar slot selectors (Bar 1 / 2 / 3)** per group (Self / Spectate, Ally, Enemy) with clear color legends; reload progress and cargo stay hidden from allies.
  - **5 independent vehicle name tag settings** (Self, Ally, Enemy, Spectate mode, Spectate-follow target: Always / Hold Alt / Off).
  - **0-player team support** in Custom Match (`0vN`, `Nv0`, `0v0` spectate, `0vN` join red); spectating no longer forces your lobby vehicle onto Blue #1.
  - **Distinct 3-tier Blue/Red palette** and team-colored corner viewfinder brackets (`⌜ ⌝ ⌞ ⌟`) for the spectate-followed vehicle.
- **Camera, Visuals & Combat VFX**:
  - Far-view zoom anti-jitter smoothing and optional keep-vehicle-on-screen pan limit.
  - Tactical golden offscreen self-vehicle indicator arrow with clamped distance pill (`XXm`).
  - 25+ multi-layer vector skill icons, upgraded dual-tier tactical grid, cover depth/bevels, glowing resource facets, dual-layer rotating Core Hex, projectile tracers, vehicle ground shadows, and layered explosion VFX.
- **Turret Pivot Alignment, AI & Performance**:
  - Aim line, spread cone, firing arc guides, penetration indicator, and muzzle spawns originate from `TurretPivot` for front/mid/rear turrets (including `EXP-42` coaxial 75 mm); full EN/KO localization parity maintained.
  - Team-owned fixed turrets now attack visible wild swarms (neutral turrets remain mutually non-aggressive); bots no longer waste shockwave skills out of range.
  - Decoupled HUD and minimap updates from the render loop, added nested-safe vision/stats and per-vehicle upgrade-totals caches, capped simulation catch-up steps, and removed hot-loop allocations — cutting frame/CPU/bot spikes by 44–59%.

## 2026-12-09
- **New experimental vehicles** (Custom Match / Tester panel):
  - **EXP-35 Surge Battlecruiser**: triple main gun plus two AI secondary guns on each side — strongest when broadside to the enemy.
  - **EXP-36 Dawnwind AA Destroyer**: fast and light; high-velocity twin main gun and bow/stern AI guns that also shoot drones.
  - **EXP-37 Islewind Torpedo Destroyer**: the fastest ship; its main weapon is **three rotating torpedo racks** firing 5-torpedo spreads to either side. Each rack has its own firing arc and reloads on its own; racks turn over when you switch sides. `Q` switches between **5-torpedo fan** (wide, hard to dodge) and **Narrow spread** (all 5 can hit). The crosshair ring is split into 3 segments (front / mid / rear): green = loaded, gold = reloading.
  - **EXP-38 Frosthammer Pike-Nose Heavy (IS-7 reference)**: a fast assault heavy tank with a pike nose (angled front plates), mechanized loading, a roof AA machine gun and two rear-facing turret machine guns.
- **Torpedoes are stealthier but slower**: torpedoes are spotted later than other shells, but they also travel slower by the same factor, so you get the same time to react once you see one.
- **Team supply is fairer**: 20% of every split always goes to whoever contributed; **healing allies now counts** as contribution; part of the rest is shared evenly so capturing, scouting and tanking still pay.
- **Cargo depends on vehicle weight** (×0.6 light to ×1.4 heaviest). Bots no longer send artillery or the slowest vehicles on long resource runs.
- **Enemy deployed turrets block and can be rammed**; your own team's turrets can still be driven through.
- **Combat rules**: angled armor now shows the effective thickness when a shot fails to penetrate (e.g. "No penetration eff. 312"); "Ricochet" now only means a real ricochet off a steep angle; AP shells straighten slightly on angled plates; explosive shells and area blasts never ricochet. Ship bows count as angled plates.
- **Smarter AI**: bots reverse instead of turning their back when retreating, artillery bots keep to their own range and relocate when hit, and collectors no longer get stuck on stepped walls.
- **New controls**: `Alt` + Left click places a tactical ping (bots respond); `M` opens the full tactical map; right click on the minimap or big map also pings.
- **Visual fixes**: secondary turrets no longer blur while moving; drones, wild units and patrol turrets move smoothly; fixed-gun vehicles are no longer drawn with a rotating turret; each evolution line keeps its own hull shape from T2 up.
- **Early access**: the main menu and window title now mark this as an early-access build and show where to report bugs: https://github.com/IRonROOT578/ironhull-arena/issues
- **Text fixes**: "No penetration" and "Ricochet" are now two different messages in English and Korean (before, both said Ricochet); EXP-37 rack labels read Fwd / Mid / Aft.
- **Fixes**: several skills that did nothing now work (EXP-32 / EXP-33 / EXP-35); English and Korean no longer show Chinese in some vehicle descriptions and tags; Valley & Castle no longer places explosive barrels inside the abyss.

## 2026-12-06
- **T7 / EXP Specialization Passives**: in the Maintenance panel (Upgrades & Level tab), T7 and experimental vehicles can now pick one of two specialization passives (costs half a level of crystals): **Assault Specialization** (+8% penetration, +10% energy on kill) or **Bastion Specialization** (+10% all-round armor, +12% out-of-combat self-repair / shield regen). Changing vehicles or resetting all points clears the choice.
- **20 Unique Upgrades & T7 Hull Silhouettes**: expanded vehicle-specific unique upgrades to 20 (covering all 10 mainline T7 vehicles and 10 flagship EXP vehicles) and added 4 new hull silhouettes (`wedge`, `fortress`, `carrier`, `heavy_ram`).
- **Central Heavy Guard Elite**: a neutral heavy armored guard (`heavy_guard`) now spawns near the central reactor at 2:30 (respawns every 3:00) with a directional frontal shield encouraging two-player flanking; defeating it drops 2 core blocks and high crystals.
- **Smarter Team AI & Tactical Ping Response**: patrol/escort drones follow the invisible commander's Push / Defend / Expand focus; support and carrier bots escort frontline heavy tanks; sending tactical pings (Focus Fire / Defend / Rally) now prompts nearby friendly bots to reply and move to support.
- **APHE Containment & Blast Leakage**: internal APHE detonations now scale with target hull thickness and size — thick heavy hulls contain the blast for stronger internal damage, while thin hulls or hull-shattering kills leak remaining blast energy outward to nearby enemy vehicles and drones.
- **Mortar & Explosive Shell Fixes**: overhead lobbing shells (including **EXP-34 Sturmmörser**) now fly over mid-flight units to detonate reliably at the target point with full splash; explosive shells also properly splash when hitting cores, turrets, drones, mines, and wild units.
- **Pure Sight-Blocking Fog/Forest & Map Polish**: added sight-blocking fog/canopy zones (blocks line of sight without blocking movement or shells) across Forest Ambush, Frost River, and Valley & Castle.
- **UI & Quality-of-Life Fixes**:
  - Fixed Maintenance panel specialization passive selection, instant auto-upgrade status sync (`Active` / `Paused`), and minimized panel height.
  - Added low-energy crosshair warning rings, smoother free-camera respawn fade, and main-line T4/T5 balance smoothing (`T4-A1`, `T5-C2`).
  - **EXP-31** now charges full 6-tube barrage energy during reload; **EXP-34** Move view range tuned to 75 m.

## 2026-12-05 (update 2)
- **Long-range vehicles can move view**: all vehicles with range ≥ 110 m (including long-range snipers, T5–T7 scouts/SPGs, and designated long-range vehicles, not only artillery) now automatically support **Move view** (`C`, extending the camera toward the cursor up to 50–160 m, or up to 170–190 m on heavy artillery). The skill-bar/settings label is unified as **Move view** (移動視野 / 시야 이동).

## 2026-12-05
- **New mode: Brawl 5v5** — in match setup, the Format button now cycles 10v10 → 12v12 → Brawl 5v5. Brawl lasts at most 18 minutes; siege barrages, core fortify, the all-out assault and the anti-stalemate rules all come earlier, and core tier thresholds scale with team size.
- **Main mode is at least 10 per side**: 8v8 was removed (10v10 / 12v12). A saved 8v8 setting becomes 10v10.
- **Export / import settings**: "Export settings…" / "Import settings…" at the bottom of Settings save or load one file with HUD detail, every item, keys and panel positions. A file that is not a settings file is rejected with the reason.
- **After death, show** now defaults to "Same as last time" (same ally / free camera). On your first death there is no last time, so the camera stays where you fell.
- **Vehicle change while dead**: you can evolve while dead (applies at once, no crystals spent). A base swap picked while dead is applied when you respawn at base; if you don't respawn at base it is cancelled and you are told.
- **Base swap now costs crystals**: half the price of your next level (e.g. about 75 at Lv.10, 168 at Lv.20). The swap section shows the price, what you have and what you are missing. Evolving now refunds points spent on upgrades the new vehicle can't use ("N points refunded").
- **Refund / reset buttons show prices**: "-1 (refund 20)", "Reset all (N)"; right after taking damage they say "You must avoid damage for 5 s before refunding points".
- **Maintenance tab names are no longer cut off** in English and Korean: the text shrinks to fit and the full name shows on hover.

## 2026-12-04
- **Auto-allocate (last build)**: a new toggle in the Maintenance panel (Upgrades tab). When it is on, unspent upgrade points are spent in the same order you assigned them by hand this match, including after you level up, change vehicle or die. Reset All Points clears the recorded order.
- **Warning after a vehicle change**: if you evolve or swap into a vehicle that can no longer use a fragile bridge, rubble pile or narrow passage your old vehicle could use, a notice at the top tells you which limit and your new weight or width.
- **English and Korean no longer show Chinese text** in the special-class slot notices (slot open, slot reserved, joined queue) or in in-match messages (pick-ups, purchases, item use, evolve/swap, zone capture, boss, final phase and more).
- **Unspent crystals warning** on the vehicle card ("Unspent crystals 32: dying drops 16"); the special-class queue shows your position and, once a slot opens, how many seconds you have to switch (30 s); the spawn shield shows how many seconds are left.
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
