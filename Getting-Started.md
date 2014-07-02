Downloaded AGM and have no idea where to start? This page serves as a document to help new players get started with things like the medical or fire control system.

#### Table Of Contents
- [Introduction](#introduction)
- [Backblast](#backblast)
- [Fire Control System](#fire-control-system)
  - [Stationary Targets](#stationary-targets)
  - [Moving Targets](#moving-targets)
- [Grenade Throw Modes](#grenade-throw-modes)
- [Medical System](#medical-system)
  - [How It Works](#how-it-works)
  - [Treatment Procedure](#treatment-procedure)
  - [Customization](#customization)

---

## Introduction

Most functions that AGM adds can be accessed either over one of the two interaction menus or with a custom keybinds.

There are two interaction menus. One for yourself, and one for other players, units, vehicles, and everything else. The self-interaction menu can be opened using (by default) `Ctrl + App Menu`, while the regular interaction menu can be accessed with just `App Menu`, when looking at an object that can be interacted with.

Those key bindings, and all other ones as well, can be changed using AGM's option menu, which can be found in the top left corner of the pause menu, together with some other options, like turning the name tags on/off.

All the different functions will be explained below, in alphabetical order.


## Backblast

With AGM, AT weapons like the Titan or RPG create a backblast area behind them, wounding and even killing units standing behind the AT weapon at the moment of firing. The shooter himself can also be wounded if he is standing with his back too close to a wall.

The backblast area is a cone-shaped area behind the rear end of the AT weapon, with the damage caused being dependent on the distance and angle to the shooter. The same also applies to the cone-shaped overpressure area in front of tank cannons.

To avoid it, simply make sure that no one is behind you and that you have enough distance from any objects that might be behind you before firing.


## Fire Control System

AGM's fire control system allows gunners in tanks, heavy APCs and helicopters to easily engage stationary and moving targets.

For most vehicles, the minimum range for the FCS ranging system is 200m, the maximum distance 9990m and the interval of the measurement is 5m.


### Stationary Targets

To engage a stationary target, press the `Lase Target` key (this is `Tab` by default) while looking directly at it. A hint message will pop up telling you the distance to the target. Now you are free to take the shot.

The FCS also calculates solutions for the other weapons and ammo types of your vehicle, so you can switch to another weapon and directly fire, without lasing again. This means that you can lase an enemy tank, fire your main gun and then switch to your MG to finish off the disembarking crew.


### Moving Targets

To engage moving targets, aim at the target, press down the `Lase Target` key and hold it while keeping your reticle on the target. After about 1s, release the key while still aiming at the target. You are then free to take the shot.

**The FCS does not calculate the offset for moving targets for all ammo types**. It will adjust all weapons to the range to the target, but only the currently selected weapon will have the offset to the side needed to hit the target. This means that if you change weapons while the target is still moving, you will need to lase again.

Keep in mind that in order to hit a moving vehicle, it needs to have a constant speed and direction. If your target is driving in circles or constantly stopping, you might be better off manually leading the target.


## Grenade Throw Modes

To change grenade throwing modes, use `Alt + G` (by default). There are 4 options:
- **Normal Throw**  
Just like normal Arma.
- **High Throw**  
Throws the grenade in a high arc, to allow lobbing grenades over walls right in front of you etc.
- **Drop Grenade**  
...
- **Precise Throw**  
In this mode, the arc of the grenade starts in a straight line instead of an arbitrary upwards arc. This makes it easier to predict where the grenade is going to go.


## Medical System

AGM's medical system is quite a bit more complex than Arma's default system, but not really difficult to grasp.

The four main elements that AGM's medical introduces are:
- damage divided into different zones (head, body, left & right arm, left & right leg)
- bleeding
- unconsciousness
- pain

All interactions in the medical system are done with the interaction menu. Non-medics cannot - by default - not perform all actions, and take slower than trained medics.

### How It Works

When hit, units start to lose blood depending on the severity of their wounds. Once the level of blood falls below a certain treshold, the unit will fall unconscious and eventually die. Units will also fall unconscious when sustaining large amounts of damage at once.

To stop the bleeding, the combat life saver needs to bandage every wounded limb. Unconscious units can be "woken up" with Epipens. Should a unit have lost a lot of blood, it might be necessary to replace the lost blood with a blood bag before being able to wake unconscious units up.
There is also a random chance that a unit will wake up by himself after a while.

Should a unit be in pain, materializing itself with a chromatic aberration screen effect, can be given morphine.

### Treatment Procedure

The standard procedure for an unconscious casualty:

- **Get the unit out of harms way.**  
This can either be done using a fireman's carry, or simply dragging the unit. Units can also be loaded into vehicles with free passenger seats by interacting with the vehicle while carrying/dragging a unit. If you load a bleeding unit into a medical vehicle, they will not lose blood while they remain in the vehicle.

- **Diagnose the unit.**  
Find out what is wrong with the patient using the diagnose function.

- **Bandage.**  
Bandage any wounds, prioritizing heavy injuries over lighter ones, to stop the bloodloss.

- **Compensate for bloodloss.**  
This is rarely necessary, but if the unit has lost a lot of blood, replace it with a blood bag. This usually can only be done by medics.

- **Apply epinephrine.**  
Use an epipen on the unit to wake him up. This usually can only be done by medics.

- **Administer morphine.**  
Should the unit still be in pain, administer an injection of morphine. More than 3 injections in a short time could potentially cause the patient to overdose and die.

### Customization

As the mission designer, you can place the medical module (Modules > AGM > Medical System) to customize a variety of things, like the bleeding speed, or whether or not non-medics should be allowed to use everything.

You can also set individual units as medics by using the following init line:  
`this setVariable ["AGM_IsMedic", true];`

You can also use this on vehicles, to turn them into medical vehicles.
