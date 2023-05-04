# Notifications
At times a notification is sent to the user, requiring additional input before the recipe continues. These notifications range from messages programmed into recipe steps (such as informing an operator to manually dispense), to end of process messages, to errors occurring such as not reaching the required vacuum level during a process.

A Notification will show up in the status packet under the key 'pendingAction'. If the pending action is not empty, then it will have an 'action' key that can take on the values of:

* processAlert
    * These alerts are for hardware conditions, such as vacuum level, and will be cleared when conditions are met. Alternatively you can abort, but acknowledgements have no effect.
* processComplete
    * These alerts are for end of process, and simply require the recipe step to be acknowledged to put the tool back into the ready state.
* processAbort
    * These alerts are for a process being aborted, either by a hardware fault or an abort request from a user. Acknowledging the abort puts the tool back into the ready state. 
* userAcknowledge
    * These alerts are either created by a recipe to prompt the user, or from the hardware layer to get acknowledgement from the user before continuing. An example userAckowledge packet is a spin coater detecting the waste bottle is full. Acknowledging the recipe step will continue the recipe.
* runtimeControl
    * These alerts are for allowing interaction with the tool before putting the tool into use. Currently this is limited to spin coater centering steps. Acknowledging the step has the recipe continue, while a list of actions that can be run are listed until the key 'userControls'

To Acknowledge a Notification, a [[response|https://github.com/CostEffectiveEquipment/DataStream-API/wiki/API-Endpoints#response]] API call needs to be POST to the tool, with the packet containing a key "id" which is equal to the process step, a key "type" set to "userResponse", and a key "payload" with a dictionary containing key "responseType" that is equal to "ack". 

See the end of [[QuickStart|https://github.com/CostEffectiveEquipment/DataStream-API/wiki/Quick-Start#step-4-running-a-recipe-saved-on-the-tool]] for an example of how to acknowledge a step.