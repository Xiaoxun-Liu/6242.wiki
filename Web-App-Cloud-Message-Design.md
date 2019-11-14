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
