AGM has a lot to offer for mission makers.

### Table of contents

1. Modules
  1. BlueForceTracking
  2. Check PBOs
  3. Fatigue System (deprecated)
  4. Interaction
  5. Medical System
  6. Respawn System
  7. LSD Vehicles
2. Scripting functions
3. Mission Tools

## Modules
### BlueForceTracking

[image editor]

When adding the "BlueForceTracking" to your mission it adds map markers to every group on the players side and refreshes them in certain configurable interval (in seconds). The module takes the group type into account and uses the proper NATO icon for each marker.

`Default Interval: 5`

[image map]

### Check PBOs

[image editor]

If you are worried that players haven't updated AGM to the version you're using on the server, you can place the "Check PBOs" module on your map. You can choose one of three posible actions that are being executed when a player joins that has a wrong version of AGM:
* Warn once
* Warn permanent
* Kick

`Default action: Warn once`

### Fatigue System (deprecated)
**Warning**
*This module is deprecated and only in there not to break older missions that have used this module.*

### Interaction

[image editor]

This module allows you to tweak the settings for player names tags.

**Settings:**

1. Player Names View Distance (Number)<br>
Sets the distance (in meters) at which player name tags become visible.<br>
`Default value: 5`

### Medical System

[image editor]

When using the medical system AGM offers you probably want to fine tune some aspects of the wounding, healing or gameplay mechanics and fit them to your needs. The "Medical System" module offers a lot of settings to do just that.

**Settings:**

1. Bleeding Speed Coefficient (Number)<br>
Multiplier for the rate of bleeding.<br>
`Default value: 1`
2. Pain Effect Coefficient (Number)<br>
Multiplier for the intensity of the pain effect (chromatic abberation).<br>
`Default value: 1`
3. Max Unconscious Time (Number)<br>
Maximum time (in seconds) for a unit to be unconscious before dying. -1 disables this.<br>
`Default value: -1`
4. Allow non-medics? (Boolean)<br>
This setting is used to allow non-medics to use epipens and bloodbags.<br>
`Default value: No`
5. Punish non-medics? (Boolean)<br>
Increase the time it takes to complete actions for non-medics.<br>
`Default value: Yes`
6. Require diagnosis? (Boolean)<br>
Require an unconscious patient to be diagnosed before allowing treatment.<br>
`Default value: No`
7. Prevent instant death? (Boolean)<br>
Prevent instant death and always put players in unconscious state instead.<br>
`Default value: No`
8. Prevent death while unconscious? (Boolean)<br>
Make unconscious units invulnerable.<br>
`Default value: No`
9. Single Bandage (Boolean)<br>
Use one bandage to heal the entire body.<br>
`Default value: No`
10. Unconscious can chat? (Boolean)<br>
Allow all players to use chat while unconcious? Admin can always use the chat regardless.<br>
`Default value: No`

### Respawn System

[image editor]

The "Respawn System" enables players to respawn with the gear they had before dying and to remove bodies of players after a configurable interval (in seconds).

**Settings:**

1. Save Gear? (Boolean)<br>
Respawn with the gear a player had just before his death.<br>
`Default value: No`
2. Remove bodies? (Boolean)<br>
Remove player bodies after respawn.<br>
`Default value: No`
3. Time to remove bodies. (Number)<br>
The amount of time (in seconds) after that a unit's body gets removed.<br>
`Default value: 90`

### LSD Vehicles

And then there's the "LSD Vehicles" that does 'something' to all vehicles synced to that module.
http://youtu.be/X3e0LTexEok