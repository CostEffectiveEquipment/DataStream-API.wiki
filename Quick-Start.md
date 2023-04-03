This quick-start assumes some coding experience and familiarity with HTTP requests. The goal is to provide an easy route to start controlling the tool remotely, and familiarize yourself with the process. Examples used here will use python 3, with the requests package installed. 

# Step 1 Logging Into The Tool.
To access most commands on a tool, you must be logged in to the tool. When submitting a login, the tool will reply with a session ID cookie that will validate your status going forward. The requests package in python automatically handles the cookies for us.
``` python
import json # json library to handle json formats when needed
import requests # requests library to send http requests to the tool
import time # time library to slow down requests

ip = input("Enter the machine ip address\n") # prompts the users for their tool IP address
ip = 'http://' + ip # formats the ip address to make sure it uses the http protocol

# Sending the default admin username and password. 
# If you have changed tool users, change this to match.
payload = { 
  'username': 'admin',
  'password': 'admin2'
}

# Create a session using the requests library.
httpSess = requests.Session() 

# Submit a post request to the login interface.
postResponse = httpSess.post(ip + '/auth/login', data=payload) 

if(postResponse.status_code == 403): # Check to see if login was successful
  print("Error logging in.") # Print a message if login failed.
  
```
# Step 2 Gaining Local Presence
To run recipes and other commands on your tool, you will need to gain local presence. This is achieved by requesting control, then pressing the local presence button on the front of the tool. You will retain local presence until someone else takes it, or the tool is power cycled.
``` python
response = httpSess.get(ip + '/api/control/query') # Getting the current status of the tool
responseJson = response.json() # Converting the recieved json text into a python dictionary

if(responseJson['inControl']): # Check the current control status
  print("Already controlling the tool")

else:
  print("Not in control of the tool, requesting control.")
  print("Please press the flashing local pressence button.")
  response = httpSess.get(ip + '/api/control/presence')  # Request for local presence
  
  while( not responseJson['inControl']): # While I don't have control
    time.sleep(5) # Wait a little while
    response = httpSess.get(ip + '/api/control/query') # Repeat checking tool status
    responseJson = response.json()
    
  print("Control of the tool gained")
```
# Step 3 Running A Manual Recipe
Having gained control of the tool, you can now command the tool to perform different actions. Please see [[Recipe Format]] for more details on how to format a recipe. This particular code assumes you are using a Spin Coater.
``` python
#define a recipe that spins the servo at 100 RPM, waits 30 seconds, then stops the servo.
payload={ 
    "type":"manual", # manual command
    "steps":[ #The recipe steps
        {
        "description":"",
        "primitive":"command", # define what we are doing, a command
        "control":"servo", # define what we commanding, the servo
        "action":"set", # define we are commanding the servo to do, set parameters to 
        "parameters":{"speed":100,"accel":6000,"osc":0} # parameters for a servo set action
        },
        {
        "description":"",
        "primitive":"delay", # define what we are doing, a delay
        "control":"fixedTime", # delay only has 1 control, a fixed time delay
        "action":"delay", # the action is to delay
        "parameters":{"time": 30} # parameters is how long to delay, 30 seconds
        },
        {
        "description":"",
        "primitive":"command", # same as previous servo set
        "control":"servo",
        "action":"set",
        "parameters":{"speed":0,"accel":6000,"osc":0}
        }
    ]
}

# Send the recipe to be run as a manual command.
postResponse = httpSess.post(ip + '/api/control/manual',json=payload) 
time.sleep(2) # wait a little bit
response = httpSess.get(ip + '/api/control/query') # get the current process state
responseJson = response.json() # convert to python dictionary

while(responseJson['processState'] == 'running'):
    # Print approximate time remaining
    print("Process Running, Time Remaining is " + str(responseJson['timeRemaining']))
    time.sleep(5) #wait a few seconds
    response = httpSess.get(ip + '/api/control/query') # Get a fresh status packet.
    responseJson = response.json()
print("Process Done")
```
# Step 4 Running A Recipe Saved On The Tool
This code lists all recipes saved on the tool, and then runs the recipe at the top of the list. Note, this only works for advanced recipes. There is a process notification after the recipe finishes, which needs to be acknowledged before the recipe will end. 
``` python
response = httpSess.get(ip + '/api/recipe/search') # get a list of all recipes
responseJson = response.json() # convert to python dictionary

for recipe in responseJson: # iterate thru all recipes
    print(recipe['uid']) # and print their unique id, aka name

# Print the name of the first recipe returned
print("Running Recipe " + responseJson[0]['uid'])
# Tell the tool to set the recipe as the active/selected recipe
postResponse = httpSess.post(ip + '/api/control/select', json = responseJson[0]['recipe']) 
# Start the recipe
postResponse = httpSess.post(ip + '/api/control/run', json = []) 
# Print the response
print(postResponse.text) 

response = httpSess.get(ip + '/api/control/query') # get the current process state
responseJson = response.json() #convert to python dictionary

while(responseJson['processState'] == 'running'): # While in the running state
    
    time.sleep(5) # Wait a few seconds
    
    response = httpSess.get(ip + '/api/control/query') # Refresh Status Information
    responseJson = response.json()
    
    # Check for actions needed to be performed (in this case, the end of process acknowledgement)
    if(responseJson['pendingAction']): 
        print(responseJson['pendingAction']) # print the pending action
        
         # If a process complete action
        if(responseJson['pendingAction']['action'] == 'processComplete'):
            
            # Acknowledge the end of the process
            postResponse = httpSess.post(ip + '/api/control/response', json = {
                #id must equal the processStep, so you acknowledge the message of that step.
                'id': responseJson['processStep'],
                'type': 'userResponse', # type of response is a userResponse
                'payload': { # responseType is acknowledge
                    'responseType': 'ack',
                    }
                }
            )
```