# Authentic Gameplay Modification

The AGM mod tries to achieve the maximum amount of authenticity possible in Arma 3 without sacrificing playability. The mod is modular, so you can disable features that you don't want or are incompatible with other mods.
All the code is open-source, so everyone can contribute, or fork this repo and customize it to their own needs.

You can already download the code and binarize it yourself if you want to try something out. We will offer binarized .pbos for download once we reach a level of features we feel is appropriate for a release.

Below you can find lists with both the features that are already done, and those still WIP.

[Features (finished)](#wiki-features-finished)  
[Features (WIP/planned)](#wiki-features-wip--planned)  


***


## Features (finished)

### Medical
* **More Detailed Damage Model**  
The damage a unit receives is now divided into head, torso, left & right arm and left & right leg.  
* **Pain Effect**  
Units receive pain (http://www.youtube.com/watch?v=MjnuO7O1ZIE). Pain decreases over time and can be reduced with morphine. Too much morphine, however, will kill the patient.  
* **Bloodloss**  
Units with untreated wounds lose blood until they are bandaged.  
* **Unconsciousness**  
When receiving alot of damage at once or losing too much blood, a unit falls unconscious. Unconscious unit can be "woken up" with epinephrine.  
* **Patient Transport**  
Unconscious units can be dragged and carried, and loaded into vehicles for transport.  

### Movement
* **Jumping**  
When running or sprinting, the standard vaulting animation is replaced with a jump.  
* **Better Slow Walking Animation**  
The default animation with the left arm stupidly dangling around was replaced with one with the hand on the weapon.  

### Map Changes
* **Bigger Coordinates & Compass**  
Grid coordinates and compass bearings on the map are now actually readable. Compass scaling is also instant now, since some could find the bigger compass distracting.  
* **Deactivated "Jump to current position" - Button**  
This button worked even when showing the current position on the map was disabled in the difficulty settings.  

### Aircraft
* **Everyone Can Eject**  
You can now eject from every seat in every vehicle.  
* **Flare Modes**  
Just like in Arma 2, you can now switch between burst and single mode for flares, the latter one only firing 1 pair each.  
* **Better Radar Warnings**  
You now get warnings when a missile is trying to lock onto your vehicle, and not just when the missile is already in flight.  
* **Realistic Names**  
Wherever possible, aircraft now have their real-world names.  

### Ground Vehicles
* **Realistic Names**  
Wherever possible, vehicles now have their real-world names. For some fictional vehicles, like the Sandstorm and the Cheetah, more fitting (in this case, Hebrew) names were chosen.  
* **Fire Control System**  
Tanks and APCs are equipped with a fire control system allowing the gunner to engage both stationary and moving targets by lazing them using `Tab`.  
* **Speed limiter**  
Drivers of Cars and Tanks can limit their maximum speed to the vehicles current speed to simulate an easier handling of the gas pedal.

### Rockets/Missiles
* **Backblast**  
All launchers now create a backblast area, wounding units standing behind you. You will also be injured when firing launchers too close to a wall. The actual values are dependent on the weapon.  

### Interaction
* **Show Names**  
Show the names of the player you're looking at.  
* **Interaction Menu**  
Use the new command rose style interaction menu to interact with others or yourself.
* **Send Civilians Away**  
You can now tell civilians to get away, or go prone.  
* **Gestures**  
Use hand signals to communicate silently.  

### Weapons
* **Realistic Names**  
Whenever possible, weapons now have their real-world names. (taken from TMR)  
* **Realistic Stats**  
Realistic fire rates and dispersions based on RL values (taken from TMR)  
* **Wind & Humidity Ballistics**  
Wind and humidity now affect bullets in flight. AI are, to improve performance, exempt from this and instead have their aiming skill reduced based on the strength of the wind to imitate the effects.  
* **Weapon Resting**  
Rest your weapon (or deploy your bipod) on the ground, against walls etc.  
* **Weapon Jamming and Overheating**  
All weapons have a specific chance to jam. A jammed weapon cannot be fired until the jam is cleared manually or a new magazine is loaded.
Weapons will overheat if you fire a lot of bullets in a short amount of time. Overheated weapons will be less accurate and create a smoke puff effect depending on their temperature.
Also, overheated weapons have a greatly increased chance to jam. To prevent jamming of weapons you will be firing a lot of bullets like machine guns, you can change their barrels if you have a spare barrel in your inventory.

### Misc
* **Attachable IR Strobes**  
You can now attach IR strobes to your helmet.  
* **Wind Readout**  
Check wind direction and strength whenever you open your compass.  
* **Adjustable NVG Contrast**  
You can now adjust the contrast of your NVGs yourself.  
* **Glasses**  
Sunglasses etc. actually have an ingame effect now.  


***


## Features (WIP / planned)
_WIP_ planned

### Movement
* _better fatigue system_

### Logistics
* bolt cutters
* vehicle magazine management
* more detailed repair system
* _fuel cannisters_
* towing
* cargo system

### Aircraft
* fast roping

### Ground Vehicles
* better destruction effects (no explosions due to small arms fire etc.)
* realistic damage system; no deaths by tree (seriously BIS, why?)
* realistic armament and ammo count
* always select ammo types over action menu, not using your `Select Weapon` key (as is the case in the vanilla APCs)
* _softkill system_

### Rockets/Missiles
* _disposable weapons_
* make AI launchers actually unguided
* NLAW modes
* various missile modes (Hellfire, Fire-&-Forget-Plus)

### Interaction
* take captives
* search captives
* dog tags

### Weapons
* make magazine count unclear
* 2D - optics

### Misc
* faster door opening
* tweak stance indicator
* ventral position backpacks
* _better laser range finding_