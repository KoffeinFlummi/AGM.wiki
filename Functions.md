### AGM_Core_fnc_addActionEventHandler

Author: commy2

Description:
Add an addAction event to a unit. Used to handle multiple addAction events. Global arguments, local effects. Does only work for player controlled units.

Argument:
 * 0: Unit the action should be assigned to (Object)
 * 1: Name of the action, e.g. "DefaultAction" (String)
 * 2: Condition (Code or String)
 * 3: Code to execute (Code or String)

Return value:
 * ID of the action (used to remove it later).

Example:
 * tbd

---

### AGM_Core_fnc_removeActionEventHandler

Author: commy2

Description:
Remove an addAction event from a unit.

Argument:
 * 0: Unit the action is assigned to (Object)
 * 1: Name of the action, e.g. "DefaultAction" (String)
 * 2: ID of the action (Number)

Return value:
 * None.

Example:
 * tbd

---


