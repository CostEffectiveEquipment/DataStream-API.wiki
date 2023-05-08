# User Profiles
User profiles allow various permissions to be assigned to user accounts, allowing tool admins to limit what functions an operator can access. The entire list of tool permissions are:
* sharedAccount
    * The shared account permission disables the ability for a non-user admin account from updating their profile (for example, changing password.)
* toolRecipeEditor
    * This permission enables the creation of basic recipes from the tool GUI. 
* toolAdvancedRecipeEditor
    * This permission enables the creation of advanced recipes from the tool GUI. 
* logExporting
    * This permission allows access to log files and log related API calls. 
* toolManualMode
    * This permission enables the user to access manual controls from the tool GUI.
* recipePrep
    * This permission allows for recipe preparation (currently bake-plate only). Recipe prep does not require local presence, so it is possible to heat up a bake-plate remotely for recipes to be run later.
* toolAdmin
    * The tool admin permission allows access to various tool configuration settings.
* userAdmin
    * The user admin permission allows access to user related API calls, such as create/deleting user accounts, and changing user permissions.

# Packet information
When interacting with the Users API, each account will be treated as a dictionary of various keys. It is highly recommended to not interact with the account currently being used when using the Users API, to prevent accidently rendering the tool with no user admins or no user accounts remaining. The keys used within the user accounts are:

* username
    * This is the primary key associated with the account, and the username used to login. 
* password
    * This key is used to update the password associated with the account, but is not included in the 'list' API call. If the password key is left as an empty string, the password will not be updated.
* email
    * This is the email associated with the account.
* phone
    * This is the email associated with the account.
* carrier
    * This is the email associated with the account.
* notes
    * Various notes saved 
* ui_preferences
    * This key is not currently used for anything, and can be ignored.
* accessControl
    * These are the permissions associated with the account, and consists of a list of all the permissions granted to the user account.

# Example User Profile Packet
``` python
{
   "username":"Jane",
   "email":"",
   "phone":"",
   "carrier":"",
   "notes":"Administrators may enter notes from the User Management activity.",
   "ui_preferences":null,
   "accessControl":[
      "sharedAccount",
      "toolRecipeEditor",
      "toolAdvancedRecipeEditor",
      "logExporting",
      "toolManualMode",
      "recipePrep",
      "toolAdmin",
      "userAdmin"
   ]
}
```