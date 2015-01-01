# Authentic Gameplay Modification

The AGM tries to achieve the maximum amount of authenticity possible in Arma 3 without sacrificing playability. The mod is modular, so you can disable features that you don't want or are incompatible with other mods.
All the code is open-source, so everyone can contribute, or fork this repo and customize it to their own needs.

Below you can find lists with the features that are already included. If you want to see what we have planned, simply look at the [feature requests on the issue tracker](https://github.com/KoffeinFlummi/AGM/issues?labels=feature+request&state=open).

If you downloaded AGM, but have no idea where to start, visit [this page](https://github.com/KoffeinFlummi/AGM/wiki/Getting-Started).


***


## Features

This list shows the most prominent features of AGM, sorted by the PBO containing them

### AGM_AI  
*Requires: AGM_Core*  

- __Adjusted AI skill values__  
  The idea here is to reduce the AI's godlike aiming capabilties while retaining it's high intelligence.
  The AI should be smart enough to move through a town, but also be 'human' in their reaction time and aim.  
  Note: All these values can still be adjusted via scripts, these arrays just change what 0 & 1 are for setSkill.  
- __Firing in burst mode__  
  AIs will now use the automatic mode of their weapons on short distances, instead of always relying on firing single shots in quick succession.
- __Longer engagement ranges__  
The maximum engagement ranges are increased: AI will fire in bursts with variable length on high ranges of 500 - 700 meters, depending on their weapon and optic.
- __No deadzones in CQB__  
  Some weapons had minimum engagement ranges. If you were as close as 2 meters to an AAF soldier, he wouldn't open fire, because the AI couldn't find any valid fire mode for their weapon. AGM removes this behaviour mostly notable in CQB by adding a valid firing mode.
- __No scripting__  
  All changes of AGM AI are config based to ensure full compatibility with advanced AI modifications like ASR AI.


### AGM_Aircraft  
*Requires: AGM_Core*  

- __Adjusted flight behaviour__  
  Changes the flight behaviour of various aircraft.
- __Various adjustments to A2A, A2G and G2A munitions__  
  _- needs documentaion -_
- __Missile lock warnings__  
  Adds missile-lock warning systems to helicopters and planes based on the various real life capabilities.
- __Semi-automatic flare mode__  
  Adds the semi-automatic flare mode known from Arma 2. The key to switch the mode still exists in Arma 3's key settings, but is unused.
- __Ejecting from pilot and copilot seats__  
  Pilots and copilots of all helicopters can now eject.
- __Laser marker for wildcat__  
  Adds a laser marker to the copilot seat of the Wildcat.
- __HUD for AH-9__  
  Adds a HUD to the AH-9 based on the comanches HUD.


### AGM_Attach  
*Requires: AGM_Core, AGM_Interaction*

- __Attach items to uniform__  
  Enables player to attach IR grenades and chemlights to themselves.
- __IR Strobe__  
  Adds an attachable IR strobe, which is only visible using night vision devices and offers better visibility than IR grenades.


### AGM_Backblast  
*Requires: AGM_Core*  

- __AT weapon backblast__  
  Creates a backblast zone behind units firing AT weapons. The size and shape of the backblast zone depends on the launcher used.
- __120mm tank gun danger zone__  
  Creates an overpressure zone in front of tank cannons when firing.


### AGM_Backpacks  
*Requires: AGM_Core*  

- __Lock backpack__  
  Adds the ability to lock backpacks. Locked backpacks can't be accessed by others.


### AGM_Ballistics  
*Requires: AGM_Core*

- __Realistic rifle ammunition__  
  Changes include adjusted muzzle velocity, air friction and dispersion based on real life values.
- __Body armour nerf__  
  Nerfs protection values of vests, CSAT uniforms and various campaign only gear to more realistic levels comparable to Arma 2 levels.
- __Realistic silencers and sub-sonic ammunition__  
  Silencers no longer decrease the muzzle velocity and are generally less effective when used with normal ammunition. They now only remove the muzzle blast and flash. To prevent the crack caused by super sonic projectiles, AGM introduces sub sonic ammunition. This is also fully compatible with AI. Sub sonic ammunition is available for the calibers 5.56mm, 6.5mm and 7.62mm.
- __Armour piercing ammunition__  
  Armour piercing rounds have higher penetration values against light armoured targets or other obstacles on the battlefield. Their drawback is a slighly decreased man-stopping power. AP rounds are available for the calibers 5.56mm, 6.5mm and 7.62mm.
- __IR-Dim tracer ammunition__  
  IR-Dim ammunition is similar to tracer rounds, but their tracers are only visible using night vision devices.
- __M118 Long range ammunition__  
  The M14 EBR now uses ammunition with decreased muzzle velocity and air friction to improve precission on long ranges.
- __Flash suppressors__  
  Flash suppressors are similar to sound suppressors and prevent the muzzle flash reducing visibilty without decreasing combat effectiveness. Flash suppressors are available for the calibers 5.56mm, 6.5mm, 7.62mm, .45 ACP and 9mm.


### AGM_Captives
*Requires: AGM_Core, AGM_Interaction*

- __Take captives__  
  Introduces a captivity system for taking and moving prisoners.
- __Load and unload captives into / from vehicles__  
  _- needs documentaion -_
- __Frisk captives__  
  _- needs documentaion -_


### AGM_Core  
*Requires: CBA_A3*

- The heart and mind of AGM. Provides common functions used all over the mod. No gameplay changes.


### AGM_Difficulties  
*Requires: AGM_Core*

- __Elite mode adjustments__  
  Adjusts the default settings for the hardest difficulty to more closely resemble A2 settings. (No crosshair, stat screen, death messages, ...)


### AGM_Disposable
*Requires: AGM_Core*

- __NLAW disposable anti tank weapon__  
  Makes the NLAW disposable and provides the tools for other addons to do the same.


### AGM_Explosives  
*Requires: AGM_Core, AGM_Interaction*

- __Advanced explosives placement__  
  Enables more precise placement of explosives.
- __More trigger types__  
  Offers different trigger types, like clackers and dead man switches.
- __Attack explosives to vehicles__  
  Enables attaching explosives to vehicles.


### AGM_FireControlSystem  
*Requires: AGM_Core, AGM_Interaction*

- __Fire control system__  
  Offers a custom fire control system for tanks and helicopters. It enables engaging stationary and moving targets. To engage moving targets, place the crosshair on the enemy vehicle and press and hold tab. Follow the moving target with your crosshair for about 2 seconds and release tab. The optic will now be adjusted sideways to ensure a hit. (Tab - Key)
- __Manual lasing targets__  
  Changes the default rangefinders, including those in vehicles, to require manual lasing (Hold Tab - Key)
- __Air burst ammunition__  
  Anti air cannons can now use airburst ammunition. It will explode on the FCS' zeroed in range.


### AGM_GetIn  
*Requires: AGM_Core, AGM_Interaction*

- __Get in via interaction menu__  
  Enables the player to get into vehicles via the AGM interaction menu. An optional modules can be placed to enable the player to enter enemy vehicles.


### AGM_GForces  
*Requires: AGM_Core, (AGM_Medical)*

- __G forces simulation__  
  Introduces g-force simulation to jets and helicopters. Pilots, and to a lesser extent helicopter pilots, will be less vulnerable to G froces. Anti-G suits will reduce those effects aswell.  
  If _AGM_Medical_ is being used, supports GLOC (G-Force induced loss of consciousness).


### AGM_Goggles  
*Requires: AGM_Core*

- Provides colour effects for sunglasses
- Dust thrown up by helicopters, explosions and gunfire
- Other visual effects like raindrops


### AGM_Grenades  
*Requires: AGM_Core*

- __Throw modes__  
  Provides different modes for throwing grenades (high throw, precission throw and drop mode).
- __Hand flares__  
  Adds throwable hand flares in the colors white, red, green and yellow. Additionally buffs existing flares.
- __M84 stun grenade__  
  Adds stun grenade. This will also affect AI.


### AGM_Headless  
*Still WIP*


### AGM_Hearing  
*Requires: AGM_Core, AGM_Interaction*

- __Hearing damage simultaion__  
  Introduces hearing damage caused by nearby explosions and large-caliber weapons.
- __Earplugs__  
  Adds ear plugs to mitigate that effect. Soldiers with high caliber weapons or missile launchers will be equipped with those, but remember to put them in.


### AGM_Interaction  
*Requires: AGM_Core*

- __Interaction menu__  
  Adds a new interaction system for yourself and other units/vehicles. The users can choose between a command-rose menu, and a "Flow Menu".
- __Team management__
  Adds team and group management options. (Join fire teams, leave your group etc.)
- __Gestures and shoulder tapping__  
  Adds gestures, the option of tapping someone on the shoulder.
- __Interaction with civilians__  
  Provides interaction options with civilians. (sending them away etc.)
- __Incremental door opening__
  Introduces a hotkey for door opening and incremental door opening. (Hold Strg + Space and scroll mousewheel)


### AGM_Inventory  
*Requires: AGM_Core*

- __Resized inventory UI__  
  Makes the inventory dialog bigger and increases the number of items that can be seen in the list at once.

### AGM_Logistics  
*Requires: AGM_Core, AGM_Interaction*

- Overhauls the repair system
- Associates items with replacing tyres and tracks (cars come with a spare tyre)
- Provides more options for refueling (jerrycans, draining fuel from one vehicle for another one etc.)
- Enables cargo transport (load ammoboxes and static weapons into vehicles)
- Enables fortification placement.
- Advanced static weapons interaction (drag and rotate static weapons)
- Adds the option to cut fences using the toolkit
- Adds recharging UAVs with batteries


### AGM_MagazineRepack  
*Requires: AGM_Core, AGM_Interaction*

- __Repacking magazines__  
  Adds ability to repack magazines of the same type. An optional module provides options to adjust the repacking time of single rounds and whole magazines to the mission maker.


### AGM_Map  
*Requires: AGM_Core, AGM_Interaction*

- Increases size of coordinates and compass on the map
- Brings back the NATO symbols
- Adds a map tool for easier measuring of distances
- Enables players with map tools to draw lines on the map
- Adds a bluforce tracking module
- Displays coords on the map for players with a GPS


### AGM_Markers  
*Requires: AGM_Core*  

- __Improved marker placement__  
  Expands the "Insert Marker" menu and allows to rotate map markers. Show the currently selected channel to prevent misplacement.


### AGM_Medical  
*Requires: AGM_Core, AGM_Interaction*

- Introduces localized damage (head, torso, l. & r. leg, l. & r. arm)
- Adds pain and morphine simulation
- Introduces unconsciousness and bleeding
- Enables patient transport (dragging, carrying, loading into vehicles)
- Removes differences in armor for different units


### AGM_Movement  
*Requires: AGM_Core*  

- __Jumping__  
  Adds the ability to jump when pressing the vault key while moving. (V - key)
- __Minor animation tweaks__  
  Walking slowly with the weapon lowered now has a less silly looking animation.
- __Fatigue adjustments__  
  Soldiers get fatigued slower, but regain their stamina slower aswell. Fatigued soldiers have a faster walking speed and no longer turn into snails.
- __Weight display__  
  Adds a weight of the current loadout display in the inventory to estimate the fatigue gain while moving in combat. Can be adjusted to display lb. instead of kg in the AGM Options Menu.
- __Optics view in all stances__  
  The player can now use the sights of rifles and pistols in all prone stances.


### AGM_NameTags  
*Requires: AGM_Core*  

- __Nametag and rank display__  
  Adds nametags and soldier ranks to friendly players in multiplayer. This can be adjusted in the AGM Options Menu to not display the rank, display all nametags of nearby soldiers instead of those who are looked directly at, to require a button press to show the nametags or to disable them altogether.


### AGM_NightVision  
*Requires: AGM_Core*  

- __Image quality and FOV__  
  Adds different night vision devices with varying image quality and field of view.
  New Classnames for Generations 1,2,4 NVGs (default ArmA3 NVGs represents Generation 3) and a wide view NVG.
- __Blending effects__  
  Adds a blending effect depending on ammunition type when firing while using a night vision device. Especially tracer rounds are bright, but you can use the IR-dim tracers from AGM_Ballistics to reduce tis effect.
- __Brightness adjustment__  
  Enables the user to manually adjust NVG brightness. (Alt + PgUp, Alt + PgDn - key)


### AGM_NoRadio  
*Requires: AGM_Core*  

- __Silent avatar__  
  Mutes the player's automatic callouts (Enemy man - 100m - Front). This will no longer mute AI since version 0.95.


### AGM_Overheating  
*Requires: AGM_Core, AGM_Interaction*  

- __Weapon Jamming__  
  Adds a propability to jam a weapon when firing. Jams can be cleared by reloading or by using the clear jam-key. (shift + R key)
- __Temperature simulation__  
  Introduces weapon temperature simulation depending on weapon and bullet mass. Hot weapons are more prone to jamming. Depending on weapon type the accuracy and in extrem cases the muzzle velocity might be reduced on high temperatues. Adds smoke puff and heat refraction effects to indicate this.
- __Spare barrels__  
  Adds the ability to changes barrels on machine guns to compensate for those effects.


### AGM_Parachute
*Requires: AGM_Core*  

- __Altimeter__  
  Removes the altitude and descend speed UI elements when free-falling and parachuting on higher difficulties and instead adds an altimeter watch type item.
- __Non-steerable parachute__  
  Adds a non-steerable parachute variant for jet pilots. Model is still a place holder.
- __Landing animation__  
  Smoothens parachute landing animation.


### AGM_Ragdolls  
*Requires: AGM_Core*  

- __Adjusted Ragdolls__  
  Changes the ragdolls to react more to the force of shots and explosions.


### AGM_RealisticNames  
*Requires: AGM_Core*  

- __Real names__  
  Changes the names of vehicles, magazines, weapons, grenades, explosive charges and mines to their respective real-world counterparts whenever possible.


### AGM_Recoil  
*Requires: AGM_Core*  

- __Recoil adjustment__  
  Overhauls the recoil system reducing upwards recoil.
- __Advanced cam shake__  
  Introducing camshake when firing on foot or as vehicle gunner depending on stance and weapon type.
- __Burst dispersion__  
  Firing in longer burst (> 3 rounds per burst) slightly reduces the accuracy. Firing machine guns in bursts is now usefull.


### AGM_Reload  
*Requires: AGM_Core*  

- __Ammo count__  
  Hides the actual round count of magazines and removes the icon when the current magazine is emptied. The player can instead check the magazine weight, but that gives only estimated values for magazines with more than 10 rounds. (Strg + R key)


### AGM_Respawn  
*Requires: AGM_Core, AGM_Interaction*  

- __Respawn with same gear__  
  Requires the Respawn Gear module to be placed. Respawned soldiers now have their loadout when killed.
- __Friendly Fire messages__  
  Shows friendly fire warnings in system chat if the module is placed. Works even in higher difficulties where kill messages are normally disabled.
- __Rallypoints__  
  Adds rallypoints to all 3 sides to enable teleportation from base spawn to FOBs. Requires some setup from the mission maker.


### AGM_Resting  
*Requires: AGM_Core*  

- __Weapon resting__  
  Introduces weapon resting and bipod deployment. (Tab - key)


### AGM_SafeMode  
*Requires: AGM_Core*  

- __Safety__  
  You can now use the safety mode of any weapon. Switching weapon modes takes the safety off. (Strg + ~ key)


### AGM_Scopes
*Requires: AGM_Core*

- Enables snipers to adjust their scopes horizontally and vertically in mils.


### AGM_Smallarms  
*Requires: AGM_Core*  

- __Magazine Names__  
  Unifies the name formating of magazines similar to Arma 2 standards.
- __No tracers in non-tracer mags__  
  Assault rifles no longer have tracer rounds in their non-tracer magazines. This doesn't effect the additional tracers in the last rounds of machine gun magazines.
- __Real magazine round counts__  
  All pistol and sub machine gun magazines now have adjusted capacaties to match their real life counterparts.


### AGM_Thermals  
*Requires: AGM_Core*  

- __Body Warmth__  
  Adjusts the thermal properties of humans making them less like torches.


### AGM_TopDownAttack
*Requires: AGM_Core*  

- __Top Down Mode__  
  Adds a top-down attack mode for the compact Titan. (P key to toggle between direct and top down mode)


### AGM_Vector  
*Requires: AGM_Core*  

- Adds the Vector IV rangefinder, including all real-life usage modes (distance between two points, angle between two points etc.)

You need to know two shortcuts for the Vector: <kbd>R</kbd> as the "Distance" key and <kbd>Tab</kbd> as the "Azimuth" key. 

The Vector IV rangefinder has the following usage modes:
  1. Slope distance
  2. Azimuth
  3. Slope distance & Azimuth
  4. Horizontal distance and height difference
  5. Azimuth & Inclination
  6. Distance between two points
  7. Horizontal & vertical distance between two points
  8. Horizontal distance & azimuth between two points
  9. Fall of shot

#### 1. Slope distance
![1distance](https://cloud.githubusercontent.com/assets/1235520/5592161/95b75166-91ba-11e4-84ff-64bee31a7ce1.png)

Press and hold the "Distance" key until the red pointing circle appears. Sight the circle on the object and release the key.

#### 2. Azimuth
![2azimuth](https://cloud.githubusercontent.com/assets/1235520/5592163/e94171fe-91ba-11e4-9f07-fc7adcf6bdbc.png)

Press and hold the "Azimuth" key until the red pointing circle appears. Sight the circle on the object and release the key.

#### 3. Slope distance & Azimuth
![3](https://cloud.githubusercontent.com/assets/1235520/5592171/5c029646-91bb-11e4-8ae9-f1914680215e.png)

Press and hold both the "Distance" and "Azimuth" key until the red pointing circle appears. Sight the circle on the object and release both keys.

#### 4. Horizontal distance and height difference
![4](https://cloud.githubusercontent.com/assets/1235520/5592165/0f3f8418-91bb-11e4-846c-d773c2295464.png)

Tap the "Distance" key once then press and hold it until the red pointing circle appears. Sight the circle on the object and release the key.

#### 5. Azimuth & Inclination
![5](https://cloud.githubusercontent.com/assets/1235520/5592173/e76206f4-91bb-11e4-9d1b-ca20cc7d4a53.png)

Tap the "Azimuth" key once then press and hold it until the red pointing circle appears. Sight the circle on the object and release the key.

#### 6. Distance between two points
![6](https://cloud.githubusercontent.com/assets/1235520/5592176/1be37f70-91bc-11e4-89b2-7661724a60eb.png)

Press and hold the "Distance" key until the red pointing circle appears. Sight the circle on the first object and tap the "Azimuth" key while further holding the "Distance" key. The first measurement is confirmed ("1-P" = first point). Sight the second object and release the "Distance" key.

#### 7. Horizontal & vertical distance between two points
![7](https://cloud.githubusercontent.com/assets/1235520/5592180/b8a10e90-91bc-11e4-8b20-ea729f10b315.png)

Tap the "Distance" key once then press and hold it until the red pointing circle appears. Sight the circle on the object and tap the "Azimuth" key once. The first measurement is confirmed ("1-P" = first point). Sight the second object and release the "Distance" key.

#### 8. Horizontal distance & azimuth between two points
![8](https://cloud.githubusercontent.com/assets/1235520/5592192/81322b78-91bd-11e4-9e35-d3df7f9df311.png)

Press and hold the "Azimuth" key until the red pointing circle appears. Sight the circle on the first object and tap the "Distance" key while further holding the "Azimuth" key. The first measurement is confirmed ("1-P" = first point). Sight the second object and release the "Azimuth" key.

#### 9. Fall of shot
![9](https://cloud.githubusercontent.com/assets/1235520/5592195/a2b3c69e-91bd-11e4-94c1-981beec9be54.png)

Tap the "Azimuth" key once then press and hold it until the red pointing circle appears. Sight the circle on the object and tap the "Distance" key while further holding the "Azimuth" key. The first measurement is confirmed ("1-P" = first point). Sight the Fall of shot and release the "Azimuth" key. The left digits display the left (`L`)/right (`r`) correction value in meter and the right digits display the longer (`A` = add)/shorter (`d` = drop) correction value in meter. If the "Distance" key is tapped the height correction values will be displayed (`UP` and `dn`).

### AGM_VehicleLock  
*Requires: AGM_Core, AGM_Interaction*

  _- needs documentaion -_


### AGM_Vehicles  
*Requires: AGM_Core*  

- __Speedlimiter__  
  Adds ability to limit the max. speed of any vehicle. (Delete key)
- __Engine start deleay__  
  The engine has to be started before the vehicle can move. Starting the engine takes aprox. 1 to 2 seconds.
- __Fuel capacity__  
  The range of all vehicle gets siginificantly reduced to reflect ranges of their real life counterparts. Scaled down to match the relative short distances in Arma. A full vehicle on mission start should still most likely never need a refueling during a mission.
- __Main gun muzzles__  
  APCs and Tanks now share a muzzle for all ammunition types of their main guns. This prevents an exploit that skips the reloading time of a round or clip while changing the ammunition type. Also makes it possible to switch between ammunition types using the scroll wheel like in Arma 2.
- __Boat machine gun tracers__  
  NATO and AAF armed boats now use their respective tracer colours like any vehicle when they fire their rear gun. (Red for BluFor, yellow for Indep)
- __Improved smoke launcher of Fennek (Strider)__  
  Reduced smoke sheel count and launch angle of the AAF Fennek to match the models smoke launcher.
- __Stabilized optic of Fennek (Strider)__  
  Stabilizes the commander's view in the Fennek (Strider).
- __Vehicle mounted machine guns ROF__  
  The rate of fire of vehicle mounted miniguns and machine guns is adjusted to match real life values.
- __120mm gun and mortar behavior__  
  MBT main guns and mortars can no longer lock on enemies. The AT rounds of both now have raised cost values to encourage the AI to not use those rounds against foot soldiers over their machine guns or HE rounds.


### AGM_WeaponSelect  
*Requires: AGM_Core*  

- __Weapon select__  
  The number key can be used to quickly switch between weapons. (1 key - pistol, 2 key - rifle, 3 key - grenade launcher, 4 key - rocket launcher, 5 key - binocular)
- __Holster weapon__  
  Adds the ability to holster a weapon on the back. (0 key)
- __Engine select__  
  Quickly turn engine on and off (1 key - turn off, 2 key - turn on)
- __Weapon select__  
  Quickly switch between vehicle weapons (1-3 key)
- __Grenade select__  
  To prevent accidents a grenade has to be selected before it can be thrown. Toggles between explosive and non-explosive grenades. When spamming the throw key, the player won't automatically switch to frag grenades when all smokes are used up. Also shows an indicator to quickly see how many grenades are left when selecting and after throwing (6 key - switch between frag grenades, 7 key - switch between other grenades)


### AGM_Wind  
*Requires: AGM_Core, AGM_Interaction*

- Adds ballistic influences of wind, air density and temperature
- Introduces the Kestrel wind measuring device