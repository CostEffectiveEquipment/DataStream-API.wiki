# A Note on the API and Recommendations:
When trying to debug programs using this API, we recommend using a browser with network debugging capabilities (such as [[https://developer.chrome.com/docs/devtools/network/]]) to inspect the network activity used by our web interface. This should provide many examples of how data is being sent and how to format responses sent to and from the interface.<br>

When doing error checking, it is worth noting that most of our endpoints redirect to the login page if permissions for your session aren't sufficient (or you aren't logged in). In some cases it may not be sufficient to simply check the status code for 200 for success, especially if your library automatically redirects. 

# Authentication API 
This API handles user authentication, and using the session cookie provided by logging in is required to access most of the other tool functions. To log in, post a json named 'data' with username and password keys to /auth/login<br>
## Login
Logs in the the specified user. Will return a 403 response code if login fails.<br>
**Endpoint**: /auth/login<br>
**Request Type**: POST<br>
**Required Permission**: None<br>
**Required Submission Data**: data = {'username' = username, 'password' = password}<br>

## Logout
Logs out the client that sends this command.<br>
**Endpoint**: /auth/logout<br>
**Request Type**: GET<br>
**Required Permission**: None<br>
**Required Submission Data**: None<br>
# Control API
This API handles gaining control of the tool, monitor current status, and running commands/recipes on the tool. 
## presence
Requests local presence on the tool. Required to send commands to the hardware layer. <br>
**Endpoint**: /api/control/presence<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: None<br>

## release
Releases local presence of the tool back to the local display. Must have local presence to release control. <br>
**Endpoint**: /api/control/release<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: None<br>

## cancelPresence
Cancels a request for local presence.<br>
**Endpoint**: /api/control/cancelPresence<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: None<br>

## query
Returns the current status of the tool. See [[Status Packets]] for more information on the format of the response. <br>
**Endpoint**: /api/control/query<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: None<br>

## response
Responds to a GUI prompt from the tool, such as process complete. See [[Notifications]] for more details. <br>
**Endpoint**: /api/control/response<br>
**Request Type**: POST<br>
**Required Permission**: logged in<br>
**Required Submission Data**: json = {Response Packet (see [[Notifications]] for more details)}<br>

## abort
Tells the hardware layer to abort the currently running process. <br>
**Endpoint**: /api/control/abort<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: None<br>

## run
Starts running the active recipe (last recipe posted to [select](#select)). Requires local presence, an active recipe, and the tool to not be already running a recipe. (processState != running see [[Status Packets]])<br>
**Endpoint**: /api/control/run<br>
**Request Type**: POST<br>
**Required Permission**: logged in<br>
**Required Submission Data**: json = {}<br>

## select
Loads a recipe into memory and prepares for running. Requires local presence, and the tool to not be already running a recipe. (processState != running see [[Status Packets]])<br>
**Endpoint**: /api/control/select<br>
**Request Type**: POST<br>
**Required Permission**: logged in<br>
**Required Submission Data**: json = {Recipe(see [[Recipe Format]] for format)}<br>

## manual
Runs a recipe as a manual command, which does not log the process while running, or overwrite the current active recipe. Requires local presence, and the tool to not be already running a recipe. (processState != running see [[Status Packets]])<br>
**Endpoint**: /api/control/manual<br>
**Request Type**: POST<br>
**Required Permission**: logged in<br>
**Required Submission Data**: json = {Recipe(see [[Recipe Format]] for format)}<br>

# Recipe API
This API handles the storage and retrieval of recipes stored on the tool's USB.<br>
## index
This endpoint allows you to get, delete, or post a recipe. <br>
**Endpoint**: /api/recipe/<br>
**Request Type**: GET,POST,DELETE<br>
**Required Permission**: logged in<br>
**Required Submission Data**: 

* for GET and DELETE: recipeID = RecipeName
* For POST Commands: json = {Recipe(see [[Recipe Format]] for format)}<br>

## search
This endpoint allows you to search for all recipes that contains the specified string.<br>
**Endpoint**: /api/recipe/search<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: nameContains = search string (defaults to '' if no value supplied)<br>

## upload
This endpoint allows you to upload a recipe file directly.<br>
**Endpoint**: /api/recipe/upload<br>
**Request Type**: POST<br>
**Required Permission**: logged in<br>
**Required Submission Data**: files = {'package': file binary contents (see Upload Recipe example)}<br>

## download
This endpoint allows you to download a recipe file directly.<br>
**Endpoint**: /api/recipe/download<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: recipeID = RecipeName<br>

## download2
This endpoint downloads all recipes on the tool, as a zip file.<br>
**Endpoint**: /api/recipe/download2<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: None<br>

# Users API
This API handles user accounts.

## profile
This endpoint allows for the currently logged in user to edit their email, phone number/carrier, and password.<br>
**Endpoint**: /api/users/profile<br>
**Request Type**: POST<br>
**Required Permission**: logged in<br>
**Required Submission Data**: json = {current user profile with edited values (see [[User Profiles]] for formatting details)}<br>

## list
This endpoint returns a list of all user profiles.<br>
**Endpoint**: /api/users/list<br>
**Request Type**: GET<br>
**Required Permission**: logged in with User Admin permissions<br>
**Required Submission Data**: None<br>

## create
This endpoint allows for a new user to be created.<br>
**Endpoint**: /api/users/create<br>
**Request Type**: POST<br>
**Required Permission**: logged in with User Admin permissions<br>
**Required Submission Data**: json = {user profile (see [[User Profiles]] for formatting details)}<br>

## update
This endpoint allows for a user profile to be updated.<br>
**Endpoint**: /api/users/update<br>
**Request Type**: POST<br>
**Required Permission**: logged in with User Admin permissions<br>
**Required Submission Data**: json = {user profile (see [[User Profiles]] for formatting details)}<br>

## delete
This endpoint allows for a user profile to be deleted.<br>
**Endpoint**: /api/users/delete<br>
**Request Type**: DELETE<br>
**Required Permission**: logged in with User Admin permissions<br>
**Required Submission Data**: username = name of account to be deleted<br>

# Logging API
This API allows interactions with the logging data recorded by the tool.<br>

## query
This endpoint returns a list of all logs between the specified dates. Each element in the list is another list with the first element being a formatted string used when displaying the logs on the Web GUI, and the second element being the iso8601 format / uid which can be used to download the log. Summary logs will have the tool name pre-pended.<br>
**Endpoint**: /api/logging/query<br>
**Request Type**: GET<br>
**Required Permission**: logged in<br>
**Required Submission Data**: start = start date in "MM/DD/YYYY hh:mm" format, stop = stop date in "MM/DD/YYYY hh:mm" format<br>

## deleteAll
This endpoint allows for all logs before a given date to be deleted.<br>
**Endpoint**: /api/user/deleteAll<br>
**Request Type**: DELETE<br>
**Required Permission**: logged in with Log Exporting permissions<br>
**Required Submission Data**: stop = date for which all earlier logs will be deleted in "MM/DD/YYYY hh:mm" format<br>

## download
This endpoint returns a log file in the specified format.<br>
**Endpoint**: /api/logging/download<br>
**Request Type**: GET<br>
**Required Permission**: logged in with Log Exporting permissions<br>
**Required Submission Data**: timestamp = iso8601 date format of the log, aka the second element in the log records retrieved by [query](#query), format = format to download, generally 'json' or 'xlsx'<br>

## downloadAll
This endpoint returns a zip file with all logs in the specified format.<br>
**Endpoint**: /api/logging/downloadAll<br>
**Request Type**: GET<br>
**Required Permission**: logged in with Log Exporting permissions<br>
**Required Submission Data**: format = format to download, generally 'json' or 'xlsx'<br>

## downloadDay
This endpoint returns a zip file with all logs from a day in the specified format.<br>
**Endpoint**: /api/logging/downloadDay<br>
**Request Type**: GET<br>
**Required Permission**: logged in with Log Exporting permissions<br>
**Required Submission Data**: timestamp = "MM/DD/YYYY hh:mm" formatted date, format = format to download, generally 'json' or 'xlsx'<br>

## screenshot
This endpoint captures the current local display and returns it as a png file. <br>
**Endpoint**: /api/logging/screenshot<br>
**Request Type**: GET<br>
**Required Permission**: logged in with Log Exporting permissions<br>
**Required Submission Data**: none<br>
