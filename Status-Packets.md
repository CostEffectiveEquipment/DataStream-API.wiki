# Import Keys
* processState
    * String: the current process state
    * Values: Note that a new process can't be started while in the 'running' state
        * running
            * Process Actively Running
        * aborted
            * Process Aborted
        * complete
            * Process Complete
        * ready
            * Finished Process Acknowledged
* percentComplete
    * Number: Percentage of current process complete
* timeRemaining
    * Number: Estimated time (s) remaining for current process
* timeElapsed
    * Number: Elapsed time (s) of current process
* processStep
    * Number: Current process step
* iterationNumber
    * Number: Current iteration for loops
* activeRecipe
    * Dictionary: The currently selected recipe
* waitingOnPreconditions
    * Boolean: true if waiting for recipe preconditions to be satisfied
* currentValues
    * Dictionary: See [[Indications | #indications]]
* inControl
    * Boolean: true if current session has local control
* controlChanging
    * Boolean: true if anyone is requesting local control
* requestingControl
    * Boolean: true if current session is requesting local control
* pendingAction
    * Dictionary: contains info on current pending action (verify format, and such)
* secondsWaitingOnAction
    * Number: time waiting for response
* mediaInstalled
    * Boolean: true if a usb with datastream folder is inserted, allowing recipes and logs to be copied to USB
* odometer
    * List of Dictionaries: Contains several machine metrics, such as lifetime processes run.
* hwDisconnected
    * Boolean: true if connection to hardware process is lost
* processStateDebug
    * String: System level debugging
* processStateDebugReason
    * String: description of state

# Indications
Certain hardware values are included in each status packet, depending on tool type. These values are included as a list in the status packet under the key 'currentValues'. All indications can easily be seen from the home page on the tool's GUI.<br> Each list entry is formatted as a dictionary with the following keys...<br>

* current
    * Variable type: The current value of the indication
* tolerance
    * Dictionary: containing values indicating if the value is within tolerance (not all keys may be present for every indication).
        * dangerHighTime
        * dangerLowTime
        * state
        * warnHighTime
        * warnLowTime
* setpoint (may not be present for every indication)
    * Variable type: The value this component is attempting to move to.
* enable (only present for a few indications, namely bake plate platens)
    * Boolean: If the device is enabled.

## Example Indication
Below is an example indication in json format. A complete list for a specific tool type can be found in the GitHub repository.
```
{
     # The key used in current values to access the value
    "name": "lowerTemp",
    # More readable label used by our web GUI
    "label": "Lower Platen Temp", 
     # Units the value represents
    "units": "°C",
     # type of value, can be number, multiselect, boolean, or string
    "type": "number",
    # default tolerance values
    "tolerance": {
      # Type of tolerance, can be absolute, relative, boolean, or shouldNotInclude
      "type": "relative",
      "warnRangeHigh": 10.0,
      "inRangeHigh": 5.0,
      "inRangeLow": 5.0,
      "warnRangeLow": 10.0
    },
    # Values that can be queried 
    "queries": ["enable", "current", "setpoint", "tolerance"],
    # Additional settings
    "settings": {
      # If the indication can be used as a precondition
      "availableAsPrecondition": true,
      # If the indication can be used as a condition to abort a recipe.
      "availableAsRuntimeCondition": true,
      # The number of decimal points for number precision. 
      "precision" : 1
    }
  }
  
```
A couple of the 'type' values can lead to somewhat unique interactions. A multiselect type means active values will be in a list, with the "map" key of the indication mapping the values to a human friendly name (dispenses for spinners are an example of this), but are generally a numeric list of multiple interfaces. As well, a string type will have a map with keys that map to more human-friendly labels (see bake plate "plate" indication)<br>

A shouldNotInclude tolerance means to generate a warning/error if the given value is in the list.
## Spin Coater Indications 
Refer to [Spin Coater Indications](https://github.com/CostEffectiveEquipment/DataStream-API/blob/main/Indications/Spin%20Coater%20Indications.json) for indications. 
## Bake Plate Indications
Refer to [Bake Plate Indications](https://github.com/CostEffectiveEquipment/DataStream-API/blob/main/Indications/Bake%20Plate%20Indications.json) for indications) for indications. 

## Example Packet
```
{
    "settings": {
        "localTimeZoneOffset": 0,
        "safetyTemp": 0.0
    },
    "percentComplete": 100,
    "timeRemaining": 0,
    "timeElapsed": 0,
    "processStateDebug": "Idle",
    "processStateDebugReason": "Starting Up",
    "processState": "ready",
    "processStep": 0,
    "iterationNumber": 1,
    "runtimeCommandCounts": {
        "start": 0,
        "manual": 0,
        "abort": 0,
        "prep": 0
    },
    "activeRecipe": null,
    "activeRecipePrep": null,
    "waitingOnPreconditions": false,
    "currentValues": {
        "accel": {
            "tolerance": {
                "dangerHighTime": 0,
                "dangerLowTime": 0,
                "state": "inRange",
                "warnHighTime": 0,
                "warnLowTime": 0
            },
            "current": 500.0,
            "setpoint": 500.0
        },
        "ambientTemp": {
            "tolerance": {
                "dangerHighTime": 0,
                "dangerLowTime": 0,
                "state": "inRange",
                "warnHighTime": 0,
                "warnLowTime": 0
            },
            "current": 42.2325
        },
        "chuckVac": {
            "tolerance": {
                "dangerHighTime": 0,
                "dangerLowTime": 0,
                "state": "inRange",
                "warnHighTime": 0,
                "warnLowTime": 0
            },
            "current": 62.4865,
            "setpoint": 101.3
        },
        "dispense": {
            "tolerance": {
                "state": "inRange"
            },
            "current": [],
            "setpoint": []
        },
        "dispenseEmpties": {
            "tolerance": {
                "state": "inRange"
            },
            "current": [
                "1",
                "2",
                "3",
                "4"
            ]
        },
        "exhaust": {
            "tolerance": {
                "dangerHighTime": 0,
                "dangerLowTime": 0,
                "state": "inRange",
                "warnHighTime": 0,
                "warnLowTime": 0
            },
            "current": 100.0,
            "setpoint": 100.0
        },
        "humidity": {
            "tolerance": {
                "dangerHighTime": 0,
                "dangerLowTime": 0,
                "state": "inRange",
                "warnHighTime": 0,
                "warnLowTime": 0
            },
            "current": -1.1
        },
        "speed": {
            "tolerance": {
                "dangerHighTime": 0,
                "dangerLowTime": 0,
                "state": "inRange",
                "warnHighTime": 0,
                "warnLowTime": 0
            },
            "current": 0.0,
            "setpoint": 0.0
        },
        "vibration": {
            "tolerance": {
                "dangerHighTime": 0,
                "dangerLowTime": 0,
                "state": "inRange",
                "warnHighTime": 0,
                "warnLowTime": 0
            },
            "current": -1.1
        },
        "wasteFull": {
            "tolerance": {
                "dangerHighTime": 0,
                "dangerLowTime": 0,
                "state": "inRange",
                "warnHighTime": 0,
                "warnLowTime": 0
            },
            "current": false
        }
    },
    "inControl": false,
    "controlChanging": false,
    "requestingControl": false,
    "odometer": [
        {
            "name": "Processes Run",
            "units": "",
            "value": 6,
            "since": "2022-07-27"
        },
        {
            "name": "Manual Operations",
            "units": "",
            "value": 16,
            "since": "2022-07-27"
        },
        {
            "name": "User Aborts",
            "units": "",
            "value": 12,
            "since": "2022-07-27"
        },
        {
            "name": "System Aborts",
            "units": "",
            "value": 96,
            "since": "2022-09-02"
        },
        {
            "name": "Uptime",
            "units": "hrs",
            "value": 143.3,
            "since": ""
        },
        {
            "name": "Last Downtime",
            "units": "hrs",
            "value": 0.0,
            "since": ""
        }
    ],
    "pendingAction": {},
    "secondsWaitingOnAction": 0,
    "hwDisconnected": true,
    "toolAddress": "10.0.1.128",
    "toolMACAddress": "00:19:b8:09:48:88",
    "systemTime": "2023-03-21 18:01",
    "localTime": "2023-03-21 18:01",
    "mediaInstalled": false
}
```