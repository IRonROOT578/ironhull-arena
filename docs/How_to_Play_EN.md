# IronHull Arena — How to Play

> Top-down team tank battles: hold capture points, farm resources to upgrade your team core, then push and destroy the enemy core.

Press **F1** in game at any time for the built-in help and vehicle guide.

---

## 1. Goal

- Blue and Red each have a **team core**. Destroy the enemy core to win.
- Hold the **capture points** and break resource nodes and wild monsters to earn **team materials**. Materials raise your core from **Tier 1 to Tier 7**, which unlocks stronger vehicles.
- **Core shield break**: if the enemy holds **2 or more uncontested capture points**, your core's shield breaks and it takes much more damage. Secure the map before pushing a core.
- A match lasts about **25–35 minutes** (hard cap 38). If time runs out, the winner is decided by core HP → capture points held → core tier → team materials.
- **All-out assault** starts at minute 28: both cores take more damage every minute and every held capture point bombards the enemy core. A message warns you 1 minute before, with a countdown at the top left. In the last 5 minutes the top left also shows the time-limit order and which side is leading.

## 2. Controls (defaults — rebind in Esc → Settings)

| Key | Action |
|---|---|
| `W A S D` / arrows | Move. **Omni mode**: moves in screen directions. **Tank mode**: W/S drive and reverse, A/D turn the hull. |
| `V` or `F2` | Toggle Omni / Tank driving |
| Mouse + Left click | Aim and fire. Side and rear hits do more damage. |
| Mouse wheel / `C` | Zoom / Move view toggle (for long-range ≥ 110 m & artillery vehicles) |
| `Space` / `F` | Active skill 1 / active skill 2 |
| `E` | Deploy / special (walls, mines, siege mode, …) |
| `Q` | Second special (switch ammo, manual reload, AI sub-gun mode) |
| `1`–`4`, `Z` / `X` | Pick inventory slot / cycle / use item |
| `G` / `H` / `J` / `K` | Throw crystals / core block / selected item / wreckage toward the crosshair |
| `B` / `N` | Near your team collector or core: deposit / withdraw |
| `Tab` | Maintenance panel: upgrades, evolution, shop, stats, team choices |
| `U` / `T` | Level up manually / toggle auto level-up |
| `Enter` | Chat (team / all) |
| `Esc` | Pause menu and settings · `R` quick restart |
| `F9` | Tester (GM) panel |
| `F10` | Online room panel (during an online match) |
| `Alt` (hold) | Show all HP bars, HP numbers and names while held (rebindable) |
| `Alt` + Left click | Tactical ping on the battlefield (attack / defend / caution is picked from where you click); nearby friendly bots answer and move to help |
| `M` | Full tactical map. Right click on the big map or the minimap also places a ping |

The rings next to the crosshair show reload progress (inner) and remaining shells in the clip (outer).

Vehicles with a deploy / siege mode show the remaining switch time on the skill bar ("Switching 1.2 s"). A vehicle that only reloads while packed shows "Drum empty: pack up to reload" when its drum runs dry while deployed.

## 3. Combat

- **Shield first, then armor**: shots hit the energy shield first (direction does not matter). After that, front / side / rear armor applies — the rear is usually weakest.
- **Penetration and angles**: if your shell's penetration is too low for the armor at that angle, it **does no damage** ("No penetration" / "Ricochet"). Hit flat surfaces, or go for the sides and rear.
- **Energy**: firing, skills, shields and drones use energy. Below 10% energy, reloading slows down.
- **Shared vision**: anything one teammate (or drone, beacon, turret) sees, the whole team sees. Enemies that leave vision show a "last seen" marker.
- **Bush ambush**: firing from a bush before the enemy has spotted you deals +25% damage.

## 4. Growth and economy

- **Crystals** (personal): from resource shapes, monsters and enemy vehicles. Spend them to level up and get **upgrade points**. Turn on **Auto-allocate** in the Maintenance panel to have new points spent in the same order you assigned them by hand.
- **Core blocks**: dropped by big reactor cores. Bring them home to give your team a lot of materials.
- **Cargo depends on the vehicle**: heavier vehicles carry more crystals (light scouts ×0.6, mediums ×1.0, the heaviest ×1.4). Light vehicles are fast but carry less — and lose less when destroyed.
- **Team supply**: crystals deposited at your core (`B`) or brought by team collectors go into the team supply. Every 10 s it is split: 20% always goes to whoever contributed (damage, healing allies, deposits); the rest goes to the core and to teammates by team vote — part is shared evenly, part fills up whoever is furthest behind in level, part again by contribution. Players idle for over 60 s get nothing.
- **Evolution**: when your level is high enough, evolve in the field to the next tier. You may stay on your route or switch to a neighbouring one. At Tier 7 there are 20 specializations.
- **Base swap**: inside your base safe zone you can switch to any unlocked vehicle (90 s cooldown).
- **Shop and defenses**: at your base, defense zones or owned capture points you can buy consumables, AI helpers and build walls, turrets and repair stations.
- **Death**: you lose unspent crystals and carried core blocks, but keep your level and upgrades. The death screen shows exactly what you lost: lost crystals go half to the killers and half scatter where you fell; core blocks drop on the spot and anyone can pick them up.
- **While dead** the camera stays where you fell. Press `A` / `D` to spectate teammates, nearest first. Settings → "After death, show" lets you choose: where you were destroyed (default), the nearest ally, or the same as last time.

## 5. Team choices and respawning

- At core Tier 2–6 the team votes on a direction (forward respawn, siege, fortify, radar, supply line, …). Click the vote panel at the top; bots fill empty votes.
- Once unlocked, you can choose where to respawn: base or a safe capture point.
- Your respawn pick is remembered for your next death. If you don't pick, you respawn at the team-choice spawn point (or the base if there is none). The respawn panel always shows where you will spawn, and just before respawning the camera glides to that spot.
- A capture point **can't be used for respawn** while it is contested, has enemies nearby, or saw fighting in the last 8 seconds. **Base respawn is always available.** If the base is under attack you spawn away from the attackers with 2 s extra protection.
- Spawn protection ends when you fire or move 45 m away from the spawn point.
- **Manual respawn** (optional setting): after the countdown, press `Space` or the Respawn button to deploy (auto after 15 s).

## 6. Maps and terrain

- 9 symmetric maps. Bushes hide you, mud slows you, ice makes you slide. Pits block vehicles but shells fly over them.
- **Passage limits**: fragile bridges have a weight limit, rubble needs a minimum weight, narrow passages limit vehicle width. Passages your vehicle can't use are marked with red stripes, and their label says "Your vehicle can't pass" or "Your vehicle can pass". If you drive into one, a message says why (for example "Fragile bridge: max 110 t, your vehicle 155 t"). After you evolve or swap, a notice warns you if your new vehicle can no longer use a passage your old one could.
- Wild sentinels, wolf packs and a 3-phase boss drop crystals and core blocks.

## 7. Bots and custom matches

- Bots follow a team commander: they defend, capture, farm or push together.
- **Custom Match** (main menu): set team sizes (1–16), starting tier, crystals, level, bot personalities and seed, or set every player individually. Experimental **EXP** vehicles are available here and in the Tester panel.
- **Tester (F9)**: give crystals or materials, set levels, switch any vehicle, change base tiers, toggle invincibility / infinite energy.

## 8. Settings and language

- **Esc → Settings**: language (English / 繁體中文 / 한국어), HUD detail and panels, minimap, driving aids, key bindings, effects and sounds.
- **HUD detail level**: Full / Compact (default, no duplicated info) / Minimal, or turn individual items on and off under "Battle HUD details".
- **HP bars**: choose separately for your own, ally, enemy and other units (always / only when damaged / off), and when HP numbers appear. Shields share the same bar as HP (blue after green), with a tick every 500 HP and a short trail showing damage just taken. Allies are green and enemies red.
- Map labels for passage limits, terrain effects and objects can be switched off separately.
- Every panel can be dragged by its title bar; "Reset panel positions" restores them.

## 9. Online match (testers)

- **Setup**: Main menu → **Online match (testers)**. Enter your name and the **Tester key** (all testers must use the same key; the port is 7777 by default).
- **Host**: click **Host match**. A password is optional. Share the address shown under "Address for others". The panel also tells you whether outside players can connect directly.
- **Join**: type the host's address (for example `10.147.17.5` or `123.45.67.89:7777`) and the password if there is one, then click **Join**. Matches on the same LAN or ZeroTier network appear under "Nearby matches".
- **Before the start**: everyone clicks **Blue**, **Red** or **Spectate**. The host chooses the map, team sizes and starting tier, and sets each player's permissions:
  - **GM panel** (give crystals, change vehicles, set levels and tiers, invincibility…),
  - **Can switch sides** during the match,
  - **Spectator view**: full map, Blue only or Red only.
  Empty seats are filled with bots. The host clicks **Start match**.
- **During the match**: press **F10** to open the room panel (switch sides or spectate if allowed). Joining a team takes over one of its bots after a respawn countdown. If someone disconnects, a bot drives their tank. Pause does not stop an online match.
- **Spectating**: use ◀ ▶ to follow any tank, **Free camera** (WASD), and choose the view you are allowed to see.
- **Can't connect?** The host's router must open the port automatically (UPnP) or forward UDP 7777 to the host's PC. If the host has no public IP (carrier NAT, phone hotspot, dorm), everyone installs **ZeroTier**, joins the same network and uses the host's ZeroTier address.
- Everyone must use the **same release** of the game; the game checks this when you join.
- Fairness: the host's PC runs the match, so online matches are meant for trusted testers.
