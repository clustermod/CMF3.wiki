# Getting Started
This chapter introduces some core concepts of EMF, including function annotations.
## Contents
* [Installing and using the framework](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Getting-Started#installing-and-using-the-framework)
* [Functions](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Getting-Started#functions)
## Installing and using the framework
The framework requires the mods listed in CC Core to function, to install it clone this repository into your mission root directory:

`git clone https://github.com/Tapawingo/Eric-s-Mission-Framework.git`

Or just download the zip file and extract to your mission root directory.

## Functions
### EMF_fnc_EMFRoleSet(_obj, _role, _team[0])
Sets a units role and team in mission context. _obj is unit to affect, _role is the squad role of given unit and _team is the team of given unit.

This function is required for all player units in EMF.

### EMF_fnc_chemical(_unit, _level, _safeStart)
> Makes wearing a mask mandatory, the _level var specifies the MOPP posture required and the _safeStart var specifies if the _unit will be affected at mission start or not.

This function currently doesn't work.

### EMF_fnc_countDown(_time, _text, _blocking[false])
> Fairly self explanatory, creates a countdown visible to all players, _time is time in seconds, _text is text that will be shown next to the countdown and _blocking defines if it should block further script execution until countdown is finished (default false).

### EMF_fnc_enhancedAttachTo()
> Simplifies sling loading with helicopters by removing some of the conditions required, takes no variables.

### EMF_fnc_kosherArsenal(_arsenalLight[false], _forcedPrimary[true])
> Initiates kosherArsenal, _arsenalLight defines whether there arsenal should emit light or not and _forcedPrimary will force the player to select a primary firearm before leaving the arsenal.

Must be called locally on client.

### EMF_fnc_kosherArsenalLoad(_loadout)
> Loads an array of loadouts to be used.

Must be called locally on client.

### EMF_fnc_kosherAmmoBox(_obj)
> Creates a "Rearm arsenal" were players can restock on ammunition and grenades or save their loadout. _obj is the object it affects.

### EMF_fnc_kosherArsenalForce(_obj)
> Force opens an arsenal similar to the one at initial spawn, _obj is the unit to affect.

This function currently doesn't work.

### EMF_fnc_limitedRespawns(_respawns)
> Gvies the unit a limited amount of respawns, when the unit has consumed it's remaining respawns it will be booted to spectator. _respawns sets the amount of respawns a unit has. Zeus units will also get a 3D resource stating the remaining respawns of a unit.

Must be called locally on client.

### EMF_fnc_limitedRespawnsSet(_obj, _respawns)
> A function to set the remaining respawns on a unit, _obj is the unit to affect and _respawns sets the amount of respawns left (not additive).

This function currently doesn't work.

### EMF_fnc_preventProne(_all, _mixed)
> Prevents AI units from going prone, _all sets if it should affect a group of units or only the unit supplied, _mixed is the unit to affect or units to affect. 

### EMF_fnc_rallyPoint(_unit, _cooldown[10])
> gives the supplied unit the ability to deploy respawn points ala squad, _unit is the unit affected and _cooldown is the cooldown between rallypoints.

This function is currently very buggy.

### EMF_fnc_repairRearmTrigger(_thisTriggerList, _allowDamage[true])
> Repairs/Rearms any vehicle within a trigger, _thisTriggerList supply an array of units to affect(can be thisList) and _allowDamage sets if the vehicle should be invincible or not.

Recommended to be use from a trigger.

### EMF_fnc_restrictedVehicle(_obj, _varName, _failText)
> Restricts access to vehicle operation seats(driver, gunner and commander) to units with the supplied varName set. _obj is the vehicle to affect, _varName is the varName in unitNamespace and _failText is the text to display upon failing.

### EMF_fnc_safeStart()
> Disables the ability for players to fire their weapons upon mission start until zeus starts the game. requires no extra variables.

Must be called server side, in the current version grenades can still be thrown and ace drag/carry will not allow you to drop items. Sometimes the zeus will be missing the "start game" option but you can set: missionNamespace setVariable ["EMF_missionSafeStart", true, true]; to simulate it.

### EMF_fnc_setDate()
> Freezes time completely. Requires to extra variables.

### EMF_fnc_zeusFPS()
> Creates a 3D resource stating the playerunit's FPS for zeus units.

Must be called locally on client.