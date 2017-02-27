#[Use Cases](#account_setup)
[AccountSetup](#account_setup)  
[Login](#Login)  
[CreateMoodEvent](#CreateMoodEvent)  
[ViewMoodEvent](#ViewMoodEvent)  
[EditMoodEvent](#EditMoodEvent)  
[DeleteMoodEvent](#DeleteMoodEvent)  
[FilterMoods](#FilterMoods)  
[RequestUserFollow](#RequestUserFollow)  
[RespondToFollow](#RespondToFollow)  
[ViewMyMoodEvents](#ViewMyMoodEvents)  
[ViewMyFollowedEvents](#ViewMyFollowedEvents)  
[ViewMap](#ViewMap)  


##AccountSetup<a name=“account_setup”/></a>:
|Use Case Name       |AccountSetup|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Setup a profile for the user with an unique username.|
|Trigger             |User opens app.|
|Preconditions       |None|
|Postconditions      |Create a profile and store it in a database.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User starts program for the first time.|
|2|User is greeted with a login page and a text field. User selects the 'new user' button.|
|3|User puts in a unique username into given text field.|
|4|Upon selecting the 'finish' option, profile is created and user is moved into the main screen.|

|   |Exceptions:|
|---|--------------------------------|
|3|Username is not unique|
|3.1|If phone was used to originally create the username, allow entry.|
|3.2|If phone was not used to originally create the username, prompt user to use another username.|
|4|If user is offline during account setup, they will be prompted to go online to complete setup.|

##Login<a name=“Login”/></a>:
|Use Case Name       |Login|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Log into a profile.|
|Trigger             |User opens app.|
|Preconditions       |User's account exists|
|Postconditions      |User is logged in and moved to the main screen.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User starts program.|
|2|User is greeted with a login page and a text field. User enters their username into the text field.|
|3|Upon selecting the 'login' option and correct username, user is moved into the main screen.|

|   |Exceptions:|
|---|--------------------------------|
|3|Username is not correct and/or not connected to internet.|
|3.1|If user is incorrect, tell user that their username was incorrect.|
|3.2|If user is not connected to the internet, prompt user to connect to internet.|
|3.3|For both cases, do not move to the main screen until both requirements are satisfied.|

##<a name=“CreateMoodEvent”/>CreateMoodEvent</a>:
|Use Case Name       |CreateMoodEvent|
|--------------------|----------------------------------|
|Participating Actors|User, User's follower(s)|
|Goal                |Write mood event to database and local mood history.|
|Trigger             |Add option is selected from the main screen.|
|Preconditions       |Has an account|
|Postconditions      |Mood event is stored in database and displayed in user's main screen.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User enters activity screen where many input fields are displayed.|
|2|User fills in the date/time; date is default to current date|
|3|User chooses a emotion in the emotional state field.|
|4|User (optionally) writes a trigger in the trigger field.|
|5|User (optionally) chooses a situation in the social situation field.|
|6|User (optionally) writes or attaches photo as a reason in the reason field.|
|7|User (optionally) attaches their current location by clicking on a checkbox.|
|8|User selects the 'create' option.|
|9|User is moved back to the main screen where the event can now be seen.|
|10|User's followers (if any) can now view the mood event on their devices.|

|   |Exceptions:|
|---|--------------------------------|
|3|User did not specify an emotion. Alerts the user to the missing field instead of creating event.|
|6|User's photo size exceeds the limit. Prompt user to decrease their photo size and do not attach to mood.|
|7|User must be connected to internet to attach map. Prompt user if they try to do so without internet connection.|
|8|If one of the required fields are empty, prompt user to go back and fix them. Do not move to step 9.|
|9|User is offline when 'create' option is selected.|
|9.1|Screen will display a symbol symbolising "offline change" on the mood event.|
|9.2|When user gets an internet connection, symbol will disappear once mood has been successfully saved in a database.|

##<a name=“ViewMoodEvent”/>ViewMoodEvent</a>:
|Use Case Name       |ViewMoodEvent|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Display the details of a mood event.|
|Trigger             |Mood event in list is selected.|
|Preconditions       |Account created, mood event exists|
|Postconditions      |None.|
|Exceptions          |None (yet).|

|   |Basic Flow:|
|---|--------------------------------|
|1|Mood event is viewed by either tapping on it in the list or selecting the 'view' option from holding down the mood event.|
|2|User can view the mood event's details including time, emotional state, etc.|
|3|After the user is finished viewing the mood event, the edit/view/back button is selected.|
|4|User moves out of the view mood event screen to another screen.|

##<a name=“EditMoodEvent”/>EditMoodEvent</a>:

|Use Case Name       |EditMoodEvent|
|--------------------|----------------------------------|
|Participating Actors|User, User's followers|
|Goal                |Edits a mood event and updates the database accordingly.|
|Trigger             |Mood Event's edit option is selected.|
|Preconditions       |Account created and mood event already exists.|
|Postconditions      |Mood event is changed locally and in the database.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User enters a screen to edit the mood event by either by tapping an edit option while viewing the mood event or selecting the edit option after holding down the mood event.|
|2|User can edit or add details to mood event via input fields. Refer to CreateMoodEvent use case for more details.|
|3|User selects the 'finish' option after they are finished with their edits.|
|4|User is sent back to the main display with the mood event edited.|
|5|User's followers (if any) receive the edits made to the mood event.|

|   |Exceptions:|
|---|--------------------------------|
|2|User adds photo over size limit or adds location without internet connection.|
|2.1|User attaches photo that exceeds size limit. Warn user and do not change/edit photo.|
|2.2|User tries to set mood location without internet connection. Warn user and do not edit mood's location.|
|3|If emotion field is empty, alert the user and do not go to step 4.|
|4|If user is offline, a symbol symbolizing that it's an offline change will appear on the edited mood event.|
|4.1|Once user regains internet connection, the symbol will disappear.|
|0|If the back option is selected, user is moved back to the main screen and no edits are saved.|

##<a name=“DeleteMoodEvent”/>DeleteMoodEvent</a>:

|Use Case Name       |DeleteMoodEvent|
|--------------------|----------------------------------|
|Participating Actors|User, User's followers|
|Goal                |Deletes the mood event on the database.|
|Trigger             |Delete option is selected on mood event.|
|Preconditions       |Account created, mood exists.|
|Postconditions      |Mood event is deleted from existence.|

|   |Basic Flow:|
|---|--------------------------------|
|1|Delete option is selected either by holding down the mood event and tapping its corresponding button or tapping the delete option while viewing the mood event.|
|2|A prompt is given to the user asking if they are sure they want to delete the mood event.|
|3|If the yes option is selected, mood event is deleted on user's mood history.|
|4|User's followers (if any) lose the mood event from their mood history.|

|   |Exceptions:|
|---|--------------------------------|
|3.0|If the no option is selected, prompt disappears.|
|3.1|If yes option is selected while offline, a symbol symbolising that the deletion was an offline change will display on the mood event instead of being deleted on the user's mood history.|
|3.2|Once user regains connectivity, mood event will disappear from mood history as intended to after deletion in database is successful.|

##<a name=“FilterMoods”/>FilterMoods</a>:
|Use Case Name       |FilterMoods|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Filter the mood event list based on options that the user chose.|
|Trigger             |Sort option is selected.|
|Preconditions       |Account created.|
|Postconditions      |Mood event list is filtered appropriately.|

|   |Basic Flow:|
|---|--------------------------------|
|1|Sort option is selected via button on main screen.|
|2|A menu is displayed to user showing several options.|
|3|User can filter by only mood events from recent week by selecting the appropriate option. User can verify if filter is on by a floating checkmark.|
|4|User can filter by only mood events with a particular emotional state by choosing an emotion in a field. User can verify if filter is on by a floating checkmark.|
|5|User can filter by only mood events whose reason why contains a word inputted by the user by selecting the option.|
|6|A prompt is given to the user with an input field after option is selected. User types in words to filter.|
|7|After user is finished with the filter prompt, list is filtered according to applied filter(s).|

|   |Exceptions:|
|---|--------------------------------|
|3|If filter is already applied, selecting the same filter will remove the filter. User can verify by seeing that the floating checkmark has disappeared afterwards.|
|4|If filter is already applied, selecting the same filter will remove the filter just like in exception 3.|
|5|If filter is already applied, simply removing the words in the input field will remove the filter.|

## <a name=“RequestUserFollow”/>RequestUserFollow</a>
|Use Case Name       |RequestUserFollow|
|--------------------|----------------------------------|
|Participating Actors|User, Another user|
|Goal                |Send a follow request from one user and have the other receive it.|
|Trigger             |In map screen.|
|Preconditions       |Account created, profile with friend's username exists.|
|Postconditions      |The other user receives the user's follow request.|

|   |Basic Flow:|
|---|--------------------------------|
|1|While user is in map screen, the user can click on any pin to access the mood event.|
|2|User taps on a mood event. They are moved into a view mood screen.|
|3|User may view the mood event's creator profile from a 'profile' option.|
|4|After user is moved into the profile screen, they may send a follow request by selecting the 'follow' option.|
|5|User receives a message saying the request was successfully sent.|

|   |Exceptions:|
|---|--------------------------------|
|3|If user is not currently online, user receives a message that says "profile failed to show."|
|5|If user is not currently online, user receives a message that says "request failed to send."|

## <a name=“RespondToFollow”/>RespondToFollow</a>
|Use Case Name       |RespondToFollow|
|--------------------|----------------------------------|
|Participating Actors|User, Requester|
|Goal                |User accepts (responds to) follow request.|
|Trigger             |User receives an alert/notification that they received a follow request from another user.|
|Preconditions       |Account created, follow request exists.|
|Postconditions      |Follow request disappears and a new follower is added.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User sees that they have a follower request through a UI change.|
|2|User selects the follower option from the main screen and is moved into the follower menu.|
|3|User taps on the requests option.|
|4|Screen displays all follow requests sent to user's account. Each request is adorned with an accept and decline option.|
|5|User selects accept option.|
|6|Request disappears.|
|7|Requester receives the user's most recent mood events.|

|   |Exceptions:|
|---|--------------------------------|
|4|If user has received more than one request from the same user, only one request is shown.|
|5|User selects decline option.|
|5.1|The request disappears from user's screen.|
|5.2|Requester receives a declined notification|
|5.3|User selects an option but does not have internet connection. Prompt user to regain internet connection.|

## <a name=“ViewMyMoodEvents”/>ViewMyMoodEvents</a>
|Use Case Name       |ViewMyMoodEvents|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Change from viewing following history to own mood history.|
|Trigger             |"Change views" option is selected.|
|Preconditions       |Account created, currently viewing following emotion list.|
|Postconditions      |Viewing own mood history.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User is currently displaying mood following list.|
|2|User selects the "change view" option.|
|3|User's displayed list changes to their own mood history.|

|   |Exceptions:|
|---|--------------------------------|
|3|If user is offline, prompt tells user that they are offline.|
|3.1|Do not change displayed list until user regains internet connection|

## <a name=“ViewMyFollowedEvents”/>ViewMyFollowedEvents</a>
|Use Case Name       |ViewMyFollowedEvents|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Change from viewing own mood history to mood following list.|
|Trigger             |"Change views" option is selected.|
|Preconditions       |Account created, currently viewing own mood history.|
|Postconditions      |Viewing mood following list.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User is currently displaying their own mood history.|
|2|User selects the "change view" option.|
|3|User's displayed list changes to their mood following list.|

|   |Exceptions:|
|---|--------------------------------|
|3|If user is offline, prompt tells user that they are offline.|
|3.1|Do not change displayed list until user regains internet connection|

## <a name=“ViewMap”/>ViewMap</a>
|Use Case Name       |ViewMap|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Allow user to view map based on filter settings and/or own mood history or following mood list.|
|Trigger             |'Map' option is selected.|
|Preconditions       |Account created, mood events with attached map location exist in list.|
|Postconditions      |None.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User presses 'map' option from main screen.|
|2|User is shown a map that displays mood event's location. A pin with a bubble on top points to the mood event's location, and the bubble is colored based on which emotion it is.|
|3|User may filter map by a 5km distance from current location by selecting a filter option on the side.|
|4|After the user is finished viewing the map, the user returns to the main screen by using the back button.|

|   |Exceptions:|
|---|--------------------------------|
|1|User has no internet connection.|
|1.1|If user does not have internet connection, warn user that they have no internet.|\
|1.2|Do not move to map screen until condition satisfied.|