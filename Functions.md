### AGM_Core_fnc_addActionEventHandler

Author: commy2

Description:
 * Add an addAction event to a unit. Used to handle multiple addAction events. Global arguments, local effects. Does only work for player controlled units.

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
 * Remove an addAction event from a unit.

Argument:
 * 0: Unit the action is assigned to (Object)
 * 1: Name of the action, e.g. "DefaultAction" (String)
 * 2: ID of the action (Number)

Return value:
 * None.

Example:
 * tbd

---

### AGM_Core_fnc_addCameraEventHandler

Author: commy2

Description:
 * Add a camera view event handler. The event script is called when the camera view changes.
The argument of the called function is stored in the _this variable and has as first element the new camera mode. Possible arguments are ["INTERNAL"], ["EXTERNAL"], ["GUNNER"] and ["GROUP"].

Argument:
 * 0: Code to execute (Code or String)

Return value:
 * ID of the event script (used to remove it later).

Example:
 * tbd

---

### AGM_Core_fnc_removeCameraEventHandler

Author: commy2

Description:
 * Remove a camera view event handler.

Argument:
 * 0: ID of the event handler (Number)

Return value:
 * None.

Example:
 * tbd

---

### AGM_Core_fnc_addCustomEventHandler

Author: commy2

Description:
 * Add a custom event to a unit. The event scripts are called by AGM_Core_fnc_callCustomEventHandlers.

Argument:
 * 0: Object the event should be assigned to (Object)
 * 1: Name of the event (String)
 * 2: Code to execute (Code or String)

Return value:
 * ID of the event script (used to remove it later).

Example: 
 * tbd

---

### AGM_Core_fnc_callCustomEventHandlers

Author: commy2

Description:
 * Execute all custom event script assigned to this object.

Argument:
 * 0: Object the event handlers are assigned to (Object)
 * 1: Name of the event (String)

Return value:
 * ID of the event script (used to remove it later).

Example:
 * tbd

---

### AGM_Core_fnc_removeCustomEventHandler

Author: commy2

Description:
 * Remove a custom event handler from an object.

Argument:
 * 0: Unit the event handler is assigned to (Object)
 * 1: Name of the event (String)
 * 2: ID of the event handler (Number)

Return value:
 * None.

Example:
 * tbd

---

### AGM_Core_fnc_addScrollWheelEventHandler

Author: commy2

Description:
 * Add an event handler that executes every time the scroll wheel is used. This is needed, because adding a MouseZ display event handler to display 46 will break in save games. Argument will be [Interval] where 'Interval' is a number.

Argument:
 * 0: Code to execute (Code or String)

Return value:
 * ID of the event script (used to remove it later).

Example:
 * tbd

---

### AGM_Core_fnc_removeScrollWheelEventHandler

Author: commy2

Decription:
 * Remove a scroll wheel event handler.

Argument:
 * 0: ID of the event handler (Number)

Return value:
 * None.

Example:
 * tbd

---

### AGM_Interaction_fnc_addInteraction

Author: commy2

Description:
 * Add an AGM action to an object. Note: This function is global.

Argument:
 * 0: Object the action should be assigned to (Object)
 * 1: Name of the action shown in the menu (String)
 * 2: Distance the player can be away from the object (Number)
 * 3: Condition (Code or String)
 * 4: Statement (Code or String)
 * 5: Show the action even if the conditon is not met (Bool or Number)
 * 6: Priority (Number, optional default: 0)

Return value:
 * ID of the action (used to remove it later).

Example:
 * tbd

---

### AGM_Interaction_fnc_removeInteraction

Author: commy2

Description:
 * Remove an AGM action from an object. Note: This function is global.

Argument:
 * 0: Object (Object)
 * 1: ID of the action (Number)

Return value:
 * None.

Example:
 * tbd

---

### AGM_Interaction_fnc_addInteractionSelf

Author: commy2

Description:
 * Add an AGM self action to the player. Execute this on the local machine of the player.

Argument:
 * 0: Name of the action shown in the menu (String)
 * 1: Condition (Code or String)
 * 2: Statement (Code or String)
 * 3: Show the action even if the conditon is not met (Bool or Number)
 * 4: Priority (Number, optional default: 0)

Return value:
 * ID of the action (used to remove it later).

Example:
 * tbd

---

### AGM_Interaction_fnc_removeInteractionSelf

Author: commy2

Decription:
 * Remove an AGM self action from the player.

Argument:
 * 0: ID of the action (Number)

Return value:
 * None.

Description:
 * tbd

---

### 

