# CFC Random Spawn
CFC's Implementation of random spawn points for use with maps that have spawns which are less-than-ideal for PvP

## Overview
Not all maps have desirable spawns, and gmod doesn't easily allow you to modify them. Also, we cannot rely on random chance to not give poor spawns from time to time. For example, in a PvP setting, many players have started fighting in a specific place, spawning in the middle of this before having chance to get weapons/a better position can lead to being spawnkilled, and an unpleasent experience.  
This project aims to be the solution to these problems, providing simple spawnpoint configuration, and automatic spawnpoint ranking based on player proximity.  
It also allows map specific spawns, allowing you to change map as you would normally, and the spawn points will automatically change to whatever you have configured.  

## Installation
Clone or download this repository into your `garrysmod/addons` folder and restart your server/game.

## Configuration
Global settings live in `lua/cfc_random_spawn/sv_config.lua`:
- `DEFAULT_CENTER_RADIUS` `(default 3000)` - Fallback radius for the pvp center. The dynamic pvp center normally sizes itself (2000-4000 units, based on how many spawns are nearby), so this is rarely used.
- `CLOSENESS_LIMIT` `(default 300)` - Will not choose spawnpoints that are within this many units of a living player. 0 to disable.
- `SELECTION_SIZE` `(default 16)` - Max number of 'ideal' spawnpoints (closest to the pvp center) to select from randomly.
- `CENTER_UPDATE_INTERVAL` `(default 120)` - The gap (in seconds) between each pvp center recalculation.
- `IGNORE_BUILDERS` `(default true)` - Should the pvp center ignore builders? Requires a PvP addon which has a function of the form `PLAYER:IsInPvp()`

### Per-map spawn configs
Spawns are defined per map, in `lua/cfc_random_spawn/configs/<mapname>.lua`. The file name must exactly match `game.GetMap()`. Only the current map's file is loaded. Maps with no config file use the normal gmod spawns.

```lua
CFCRandomSpawn.Config.CUSTOM_SPAWNS["gm_mymap"] = {
    centerUpdateInterval = NUMBER, -- optional
    dynamicCenterStartingPos = VECTOR, -- optional
    zones = { -- optional
        { cornerA = VECTOR, cornerB = VECTOR },
        ...
    },
    spawnpoints = {
        { spawnPos = VECTOR, spawnAngle = ANGLE },
        ...
    }
}
```
Where
- `centerUpdateInterval` overrides `CENTER_UPDATE_INTERVAL` for this map.
- `dynamicCenterStartingPos` is the position used to find the pvp center when no combat is happening. It's best placed at the map's 'natural spawn area', because that's where the center starts when the map loads. Defaults to `Vector( 0, 0, 0 )`.
- **zones** are boxes that split spawns into groups. Except in rare cases, a spawn will only be chosen if it is in the same zone as the active pvp center. Spawns outside every zone go into a default group.
  - `cornerA` and `cornerB` are opposite corners of the box.
  - Lower-index zones are checked first and take priority if zones overlap.
- **spawnpoints**:
  - `spawnPos` is the foot position of the spawn.
  - `spawnAngle` is the view angle for the spawn.
  - `pvp` (optional, currently does nothing).

Map variants can reuse another map's spawns:
```lua
include( "gm_boreas.lua" )
CFCRandomSpawn.Config.CUSTOM_SPAWNS["gm_boreas_night"] = CFCRandomSpawn.Config.CUSTOM_SPAWNS["gm_boreas"]
```

## Creating / editing spawnpoints
The in-game editor is admin-only. Edits apply live on the server, so players will start using them immediately, **but they are not saved**. They are lost on map change unless you export them into the map's config file.

1. Run `cfc_spawneditor_toggle` to turn the editor on. Any existing spawns and zones for the map are loaded and drawn.
2. Stand where you want a spawn and look in the direction players should face, then run `cfc_spawneditor_spawnadd`. The yaw snaps to 11.25° steps. Binding it helps, e.g. `bind k cfc_spawneditor_spawnadd`.
3. To delete a spawn you placed by mistake, stand on it (within ~70 units) and run `cfc_spawneditor_spawndel`. It removes the **nearest** spawn to your feet, and does nothing if you are too far from every spawn.
4. Zones (optional):
   - `cfc_spawneditor_zonea` / `cfc_spawneditor_zoneb` mark the two corners at your feet. Add `eyes` to use your eye position instead. The box previews in magenta.
   - `cfc_spawneditor_zoneadd` confirms the zone (it turns cyan). `cfc_spawneditor_zonecancel` discards the marked corners.
   - `cfc_spawneditor_zonedel` removes the smallest zone you are standing in (accepts `eyes` too).
5. Run `clear` in console, then `cfc_spawneditor_export`. You must run it twice; if you have fewer than 25 spawns it warns you first, so you need a third run. The output is a complete `CUSTOM_SPAWNS[...]` block for the map.
6. Paste the output into `lua/cfc_random_spawn/configs/<mapname>.lua`, replacing any existing contents, and commit it. The editor can't set `dynamicCenterStartingPos` or `centerUpdateInterval`, so add those by hand. If they're already in the config, the export keeps them.

Other commands:
- `cfc_spawneditor_clearall <code>` - removes every spawn and zone for the current map. Run it without the code first to be shown the code.
- `cfc_spawneditor_pvpcenter_update_interval <seconds>` - temporarily changes how often the pvp center is recalculated, for debugging. Lasts until map change.

Editor colours:
- Spawns are green, or cyan when they're inside the active pvp center (and its zone).
- The active pvp center is a blue sphere, with its radius shown in purple.
- Zones are magenta while being marked and cyan once confirmed.

Visual appearance:
![image](https://user-images.githubusercontent.com/69946827/190715330-645c7701-953d-452e-aa52-9908e479eecf.png)

## Limitations
This addon is not finished, the following is required for completion:
- Currently `pvp` in the spawns table does nothing.
- The whole code could do with a bit of a cleanup, theres unused vars, params, old print tables, etc.
- Could make it possible for multiple pvp centers to be selected and then randomly chosen between (when under certain conditions) for maps with long and narrow or wide and sparse pvp areas that would benefit from having multiple centers grouped together.
