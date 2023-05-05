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
    * These alerts are for allowing interaction with the tool before putting the tool into use. Currently this is limited to spin coater centering steps. Acknowledging the step has the recipe continue, while a list of actions that can be run are listed in [[controls | https://github.com/CostEffectiveEquipment/DataStream-API/tree/main/Controls]] of the recipe step, under ['supportedActions']['runtimeControl']['settings']['userControls']

In addition to the action, a key 'parameters' will contain a 'title' key and 'body' key will be present each containing a string, which are the actual notifications to the user. 

Below is an example notification.
```
"pendingAction": {
    "action": "processAlert",
    "control": "processControls",
    "parameters": {
        "body": "Waiting for sufficient chuck vacuum",
        "title": "Current chuck vacuum: <chuckVac>"
    },
    "primitive": "command"
}
```

# Acknowledging a Notification
To Acknowledge a Notification, a [[response|https://github.com/CostEffectiveEquipment/DataStream-API/wiki/API-Endpoints#response]] API call needs to be POST to the tool, with the packet containing a key "id" which is equal to the process step, a key "type" set to "userResponse", and a key "payload" with a dictionary containing key "responseType" that is equal to "ack". 
``` python
POST request to /api/control/response with
json = {
    "id": StepNum,
    "type": "userResponse",
    "payload": { "responseType": "ack" }
}
```
See the end of [[QuickStart|https://github.com/CostEffectiveEquipment/DataStream-API/wiki/Quick-Start#step-4-running-a-recipe-saved-on-the-tool]] for an example of how to acknowledge a step.

# Runtime Controls
The only runtime control currently used is the centering step for spin coaters. Runtime controls can be acknowledged to advance to the next recipe step, or the 'responseType' key can be set to one of the actions listed in the 'userControls' of the 'pendingAction'. For a centering step, the possible actions are 'center', 'vacOn', or 'vacOff', which each run a short hardware command to spin the wafer for 1 rev at low speed, turn on vacuum, and turn off vacuum respectively. 

Below is an example of a pending action status packet and turning the vacuum on during a centering step
``` python
"pendingAction": {
    "action": "runtimeControl",
    "control": "center",
    "description": "Homebrew Prompt",
    "parameters": {
        "body": "<chuckVac>",
        "title": "<speed>"
    },
    "primitive": "command"
}

POST request to /api/control/response with
json = {
    "id": StepNum,
    "type": "userResponse",
    "payload": { "responseType": "vacOn" }
}
```