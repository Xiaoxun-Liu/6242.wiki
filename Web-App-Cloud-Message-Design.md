# Function
## > saveMessage
(Currently) save the user input message into our firebase database with info of 
* name: User name
* text: input message
* profileURL: getProfilePicUrl()
* timestamp: the time when the message is entered
## > loadMessage
load the input message from database order by time
number of messages on screen limited to a given number in .limit()  (currently 2)
## > saveMessagingDeviceToken
get the users' current device token and saved into database
## > requestNotificationPermissions
grant permission to the device 
## > onMessageFormSubmit
Triggered when the send new message form is submitted
## > displayMessage
Display UI settings and options (e.g. scroll)
