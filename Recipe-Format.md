Our recommended way to create a recipe is to use our tool's GUI to create an advanced recipe, then download the recipe and use that inside your code. The following details provide some guidance for manually creating your own recipe files, but may not completely cover all the intricacies of the recipe format. <br>

# Keys present in recipe json
* type (required for manual commands)
    * **String**: Should be 'recipe' or 'manual'. Its preferred to use 'recipe' in recipes and 'manual' in manual commands, but either function in both cases. Manual types will not generate logs, while recipe types will.
* steps (required for manual commands)
    * **List**: Actions to perform see [Step Format](#Step-Format) for more information
* name 
    * **String**: Recipe Name. Used when saving to tool, so make sure not to use a duplicate name, or recipes will be over-written.
* recipeType
    * **String**: Can be 'advanced' or 'basic', but should only use advanced since basic recipes are processed by the GUI, and so have different formats not described here. 
* toolType
    * **String**: Use 'spin' for Spin Coater and 'thermal' for bake/chill plate. 
* tolerances
    * **List**: Values that will create warnings if exceeded, and can be used to abort the recipe if conditions leave specified range. See [Tolerances](#Tolerances) for more information.
* preconditions
    * **List**: Values that must be satisfied before the recipe will begin. See [Preconditions](#Preconditions) for more information.
* notes
    * **String**: Recipes Notes, mostly for GUI display.
* schema
    * **String**: Internal tracking of recipe version, currently 'v2' is the only used value



# Step Format
Every step in an Apogee® Recipe consists of a primitive, a control, and an action. Some actions require parameters to be specified as well, which will change how the action is performed. The primitive informs what type of action is being performed, the control is which part of the system is being accessed, and the action decides what that particular subsystem will do. <br>

There is a set of recipe steps that are available to all Apogee® tools, namely the notification, delay, system message, and loop primitives. Each tool also has its own set of recipe steps related to the hardware available under the command primitive. <br>

If more examples of how to create recipes are desired, we recommend creating several recipes using the Apogee® GUI, then downloading the advanced recipe, and examining the format. <br>

## Universal Controls
These primitives are present on all Apogee® tools. Refer to [General Controls](https://github.com/CostEffectiveEquipment/DataStream-API/blob/main/Controls/GeneralControls.json) for more information.
* startLoop
    * Beings a loop. Only requires the primitive. Note that loops within loops are not supported.
* endLoop
    * Ends a loop. In addition to the primitive, the parameters key must contain a key 'count' with the value being an integer for how many times to loop.
* prompt
    * Tools for pausing the recipe with a prompt that must be cleared. Entire listing in the promptModules key of the GeneralControls.json
    * **command**: userNofications
    * **action**: userAcknowledge
    * **parameters**: body and title
* delay
    * Causing the recipe to wait for a specified time. Entire listing in the delayModules key of the GeneralControls.json
    * **command**: fixedTime
    * **action**: delay
    * **parameters**: time
* notify <br>
    * Allows for sending emails during a recipe. Entire listing in the notificationModules key of the GeneralControls.json
    * **command**: systemNotifications
    * **action**: sendEmail
    * **parameters**: to, subject, body

# Reading Control Jsons
Each Apogee® tool has a set of actions available under the "commands" primitive. A full list of commands for each tool type is available in this repository. The general breakdown is each module will have a "name" key which will be used as the step "command" key. There will also be a "supportedActions" key, which will contain several keys that can be used as the "action" of a step.<br>

Each of these will have a "parameters" key which are the parameters needed for that particular action, and indicates the acceptable values for that parameter. Note that the min and max values for some parameters may be different on your tool (example, a chill plate and bake plate will have different min and max temperatures). Below is an example from the Spin Controls json. <br>
## Example Control
```
{
    "name": "exhaust",  # This will be the "command" part of the step.
    "label": "Programmable Exhaust",
    "supportedActions": {
        "set": {  # This is one of the available actions you can use, action is "set"
            "settings": { # Settings generally aren't important to the user, and are more for GUI purposes.
                "label": "Set",
                "availableInRecipe": true,
                "descriptionFormat": "Set exhaust to <percent> %",
                "first": true
            },
            "parameters": [ # List of parameters, this action only takes a parameter with key percent, with a number between 0 and 100
                {
                "label": "Percent",
                "name": "percent", # This is the key that you use to specify this parameter.
                "type": "number", # The type of this parameter
                "units": "%",
                "min": 0, # Minimum value allowed
                "max": 100, # Maximum value allowed
                "precision": 0 # Precision indicates how many decimal points can be used
                }
            ]
        },
        "home": { # This is one of the available actions you can use, action is "home"
            "settings": {
                "label": "Go Home",
                "availableInRecipe": true,
                "descriptionFormat": "Have the exhaust re-home itself"
            },
            "parameters": { # This action requires no parameters
               
            }
        },
        "step": { # This is one of the available actions you can use, action is "step"
            "settings": {
                "label": "Step",
                "availableInRecipe": true,
                "descriptionFormat": "Step exhaust <stepDir> <stepSize> %"
            },
            "parameters": [ # List of parameters, this action takes 2 parameters
                {
                    "label": "Step Size",
                    "name": "stepSize", # stepSize parameter
                    "units": "%",
                    "type": "number",
                    "min": 0,
                    "max": 100,
                    "precision": 0
                },
                {
                    "label": "Direction",
                    "name": "stepDir", # stepDir parameter
                    "units": "",
                    "type": "list", # List type, measure you can choose from a set number of values
                    "choice": [ # Available choices for parameter
                    {
                        "label": "Up",
                        "value": "up" # up
                    },
                    {
                        "label": "Down",
                        "value": "down" # or down
                    }
                 ] # So if you wanted to move the exhaust percent up 5%... 
                 # "parameters": { "stepSize": "5", "stepDir": "up"}
              }
           ]
        }
    }
}
```
## Bake Controls
Refer to [Bake Controls](https://github.com/CostEffectiveEquipment/DataStream-API/blob/main/Controls/BakeControls.json) for a list of Bake Controls.

## Spin Controls
Refer to [Spin Controls](https://github.com/CostEffectiveEquipment/DataStream-API/blob/main/Controls/SpinControls.json) for a list of Spin Controls.

# Tolerances
Tolerances are limits on an indication that can provide warnings, or abort a recipe if conditions get out of range. An [Indication](#https://github.com/CostEffectiveEquipment/DataStream-API/tree/main/Indications) supports having a tolerance if the "settings" key has the parameter "availableAsRuntimeCondition" set as true. 

To set Tolerances in a recipe step, the key "tolerances" must contain a list of indications of which each item in the list has the indication name, the type of tolerance to be set, and a list of parameters noting the ranges of the tolerance.

# Preconditions
Preconditions are ranges that indications must be within before a recipe will begin running. An [Indication](#https://github.com/CostEffectiveEquipment/DataStream-API/tree/main/Indications) supports having a precondition if the "settings" key has the parameter "availableAsPrecondition" set as true. 