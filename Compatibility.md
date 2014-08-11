Want to make sure that your mod works with AGM features, or want to prevent it from colliding with an addon of yours? Read on.


### Backblast & Cannon Overpressure Zone

The backblast of a launcher is handled by these 3 values:
```
AGM_Backblast_Angle = 60; // angle of the backblast area
AGM_Backblast_Range = 10; // maximum range of the backblast
AGM_Backblast_Damage = 1; // maximum damage of the backblast
```
The values above are the default values for any launcher properly inherited off of the right base class `Launcher_Base_F`. To disable backblast for your launcher alltogether, simply set `AGM_Backblast_Range` or `AGM_Backblast_Damage` to 0. The damage of the backblast decreases with range and angle.

The overpressure zone created by tank cannons work similarly:
```
AGM_DangerZone_Angle = 90;
AGM_DangerZone_Range = 50;
AGM_DangerZone_Damage = 2;
```
There are no default values here (unless you use `cannon_120mm`), so you need to enter these manually.


### Fire Control System

By default, the FCS is enabled for all tracked vehicles. For wheeled vehicles it needs to be enabled manually. These are the values available:
```
AGM_FCSEnabled = 0; // bool; 1 = FCS on; 0 = FCS off
AGM_FCSMinDistance = 0; // minimum distance of the vehicles' range finder (in meters)
AGM_FCSMaxDistance = 5000; // maximum distance of the vehicles' range finder (in meters)
AGM_FCSDistanceInterval = 1; // precision of the vehicles' range finder (in meters)
```
When lasing a target out of range, the closest possible value is used. The Fire Control System is only available for the primary Gunner of a vehicle.


### setCaptive

Q: I am told setCaptive is not working because of AGM. Is this true and what pbo do I need to remove to fix this?

A: https://github.com/KoffeinFlummi/AGM/issues/542 (requires AGM v0.93)

more coming soon.


more coming soon.