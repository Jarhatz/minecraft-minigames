# The minigames

All games are run from in-game by an operator. The front door is:

```
/function minigames:help
```

…which prints a clickable menu of every game plus Start/Stop buttons. Only
**one game runs at a time** — starting another while one is active is refused
with a prompt to stop the current one first:

```
/function minigames:stop          # end whatever is running, reset everyone to the lobby
```

Every start wipes and re-kits all players (inventory, health, hunger, effects,
XP, gamemode) so each round begins from a clean slate.

---

## Circle Hunt — `/function circle_hunt:start`
Everyone is secretly assigned a **target** and is secretly someone else's
**hunter**. A compass in slot 9 always points at your target; sneak with it to
ping their exact coordinates. First to **25 points** wins.

- Kills re-scramble everyone's targets and shrink the border by 50 blocks.
- Direct kill of your target = 2 points; any other death of your target = 1.
- The leader (2+ pts) becomes a public **bounty** worth double.
- Dynamic events: supply drops, Open Season, and Inversion (compass flips to
  point at your *hunter*).
- A proximity warning tells lower-ranked players when their hunter is within
  50 blocks (toggle with `/function circle_hunt:prox_off` / `prox_on`).

## Mole Hunt — `/function circle_hunt:start_mole`
Circle Hunt, but everyone spawns **entombed in a solid-stone custom dimension**.
You get a Silk Touch "Mole Claw" pickaxe (seal your tunnels), bread, and night
vision. Tunnel toward your target. Supply drops carve loot rooms into the stone.

> A brand-new custom dimension only registers on a server **restart** (not a
> `/reload`). After first install, restart once before running Mole Hunt.

## Block Shuffle — `/function blockshuffle:start`
Each round every player gets a random block (drawn from a large, varied flat
pool); stand on it before the timer ends. Fail → eliminated. Last player
standing wins. A sidebar shows everyone's block and ✔/✖ status.

## Boss Hunt — `/function boss_hunt:start_boss`
One random player becomes a **scaled boss** (glowing red) versus everyone else.
Boss stats (health, strength, speed, resistance, knockback resistance) scale to
the hunter count so a 1-v-N fight stays fair. Boss has one life; hunters respawn
after a short lockout. **Kill the boss** to win, or the boss wins if it survives
10 minutes (shown on a countdown bossbar). The previous boss can't be boss again
next match.

## Hot Potato — `/function hotpotato:start`
Pass the "potato" by **hitting** another player (bare-hand, minimal damage).
Whoever holds it when the fuse blows loses a life (3 lives each); last player
standing wins. A tight arena keeps everyone close.

- Randomized **90–150s fuse** shown on a bossbar.
- The holder is **hidden** (no glow) and their screen edges glow red, while
  **everyone else glows** so only the holder can see where people are.
- An accelerating heartbeat plays for the holder as the fuse burns down.
- Everyone gets a pickaxe + blocks to build/dig, and infinite saturation.
- A sidebar shows each player's remaining lives.

---

## The "gambler" (Upgrader item)
If the Upgrader mod is installed, every player always carries one Upgrader item
(it's re-given within a second if lost, in every mode). Toggle it globally:

```
/function minigames:upgrader_off   # remove it from everyone (incl. on next login)
/function minigames:upgrader_on    # give it back to everyone
```

## Random Gravity — `/function randomgravity:start`
Inspired by the Dream/Sapnap "Minecraft, But Gravity Is Random" mod: every player
has their **own** gravity direction (down, up, north, south, east or west) and
everyone's gets reshuffled every **5 minutes**. A purely cooperative survival
overlay — no kits, no resets; just play (or race to beat the game) while the
world keeps tilting.

- **10-second warning:** a title shows *your* incoming direction, an actionbar
  counts down (`⚠ GRAVITY -> ▲ NORTH in 7s`), and chat lists everyone's next
  direction. A bossbar shows time until the next shift.
- Directions are **unique per player** within each group of 6 (there are 6
  directions); with more than 6 players a new group starts. Nobody is ever given
  the direction they already have.
- Gravity is driven by a **Gravity Anchor** item that the game places in your **offhand**
  (anything already there is moved to your inventory). Keep it there: if you swap it
  away or drop it, the game puts it back within a second. `DOWN` needs no item.
- A compass heading (`🧭 NORTH (-Z)`) and your current gravity show above the hotbar.
- Only players are affected — mobs, items, anvils and water keep normal gravity.
- `NORTH = -Z`, `SOUTH = +Z`, `EAST = +X`, `WEST = -X` (open F3 to orient).
- Extras: `/function randomgravity:start_fast` (1-minute shifts, for testing) and
  `/function randomgravity:skip` (jump to the warning). End with
  `/function minigames:stop`.
- **Needs extra client+server mods** — see `server/mods.md`.


## Chained Together — `/function chainedtogether:start`
Inspired by the Steam game. Uses the *Chained Together* Forge mod (CurseForge file 7852988,
v1.0.0 — **clients need the same jar**) for the chain links and visuals, plus our own
server-side mod **ctphys** (`server/ctphys`, clients do NOT need it) for the physics.
- **Start:** everyone online is teleported to whoever ran the command and the whole group is
  chained (every pair linked). Running start again re-gathers and re-chains everyone.
- **Physics (ctphys):** rope length 8. A stretched link pulls both players toward each other
  (spring + damping), equal and opposite, summed over all links (net force), added to your own
  momentum. Hard limit at 9 blocks. Hold **R** for the mod's active pull.
- **Deaths (mod default):** you respawn next to the group and are rechained; nobody else dies.
  keepInventory is OFF during the game (you drop your items); the previous setting is restored on stop.
- **Stop:** `/function minigames:stop` removes every chain instantly.
- Admin: `/ctphys status` (links + distances), `/ctphys set <length|stiff|damp|maximp|slack> <v>`,
  `/ctphys on|off`, `/ctphys chainall`, `/ctphys release`.
- Fall damage always applies: ctphys clears the ct mod's sticky "being pulled" flag every tick (the
  mod otherwise leaves a player immune to fall damage after anyone R-pulls them). A chain that
  catches you mid-fall still cancels the fall, like a rope would.
- ctphys sets the ct mod's own `maxChainLength` to 128 so its weaker per-link pull stays out of the way.
