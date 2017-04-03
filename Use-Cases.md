# Use Cases
* [AccountSetup](#accountsetup)  
* [Login](#login)  
* [CreateMoodEvent](#createmoodevent)  
* [ViewMoodEvent](#viewmoodevent)  
* [EditMoodEvent](#editmoodevent)  
* [DeleteMoodEvent](#deletemoodevent)  
* [SortMoods](#sortmoods)
* [FilterMoods](#filtermoods)
* [FilterFollowedMoods](#filterfollowedmoods)
* [RequestUserFollow](#requestuserfollow)
* [RespondToFollow](#respondtofollow)
* [ViewMyMoodEvents](#viewmymoodevents)  
* [ViewMyFollowedEvents](#viewmyfollowedevents)  
* [ViewMap](#viewmap)
* [ViewNearbyMoods](#viewnearbymoods)
* [ViewMapMoods](#viewmapmoods)
* [ViewProfile](#viewprofile)
* [TweetMood](#tweetmood)

# **AccountSetup**:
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
|2|User is greeted with a login page and a text field.|
|3|User puts in a unique username into given text field.|
|4|Upon selecting the 'finish' option, profile is created and user is moved into the main screen.|

|   |Exceptions:|
|---|--------------------------------|
|4|If user is offline during account setup, a prompt will appear saying that they must have connectivity to connect.|

# **Login**:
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
|2|User is greeted with a login page and a text field. |
|3|User enters their username into the text field that they have entered at least once before.|
|4|Upon selecting the 'login' option and correct username, user is moved into the main screen.|

|   |Exceptions:|
|---|--------------------------------|
|4|Username is not connected to internet.|
|4.1|If user is not connected to the internet, prompt user to connect to internet.|

# **CreateMoodEvent**:
|Use Case Name       |CreateMoodEvent|
|--------------------|----------------------------------|
|Participating Actors|User, User's follower(s)|
|Goal                |Post a new mood event to database and local mood history.|
|Trigger             |User is in main activity.|
|Preconditions       |Has an account|
|Postconditions      |Mood event is stored in database and displayed in user's main screen.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User opens floating action menu and presses on add button.|
|2|User enters activity screen where many input fields are displayed.|
|3|User fills in the date; date is default to current date|
|4|User chooses a emotion in the emotional state field.|
|5|User (optionally) writes a trigger in the trigger field.|
|6|User (optionally) chooses a situation in the social situation field.|
|7|User (optionally) attaches a photo.|
|8|User (optionally) attaches their current location by pressing on a checkbox.|
|9|User selects the 'create' option.|
|10|User is moved back to the main screen where the event can now be seen.|
|11|User's followers (if any) can now view the mood event on their devices.|

|   |Exceptions:|
|---|--------------------------------|
|4|User did not specify an emotion. Alerts the user to the missing field instead of creating event.|
|7|User's photo size exceeds the limit. User's photo will be compressed to lower quality image.|
|8|User must be connected to internet to attach map. Prompt user if they try to do so without internet connection.|
|9|If emotion field is empty, prompt user to enter an emotion. Do not move to step 10.|
|10|User is offline when 'create' option is selected.|
|10.1|User's main activity will still show the mood.|
|10.2|When user obtains internet connectivity, mood will automatically be uploaded to the database.|

# **ViewMoodEvent**:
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
|1|Mood event is tapped on while it's the main activity list.|
|2|User can view the mood event's details including time, emotional state, etc.|
|3|After the user is finished viewing the mood event, the edit/view/back button is selected.|
|4|User moves out of the view mood event screen to another screen.|

# **EditMoodEvent**:
|Use Case Name       |EditMoodEvent|
|--------------------|----------------------------------|
|Participating Actors|User, User's followers|
|Goal                |Edits a mood event and updates the database accordingly.|
|Trigger             |User is viewing main activity.|
|Preconditions       |Account created and mood event already exists.|
|Postconditions      |Mood event is changed locally and in the database.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User enters a screen to edit the mood event by selecting the edit option after holding down the mood event.|
|2|User can edit or add details to mood event via input fields. Refer to CreateMoodEvent use case for more details.|
|3|User selects the 'finish' option after they are finished with their edits.|
|4|User is sent back to the main display with the mood event edited.|
|5|User's followers (if any) receive the edits made to the mood event.|

|   |Exceptions:|
|---|--------------------------------|
|2|User adds photo over size limit or adds location without internet connection.|
|2.1|User attaches photo that exceeds size limit. Image is compressed to a lower image quality.|
|2.2|User tries to set mood location without location connectivity. Location is unchanged.|
|3|If emotion field is empty, alert the user and do not go to step 4.|
|4|If user is offline, the mood event will still appear locally on the user's screen.|
|4.1|Once user regains internet connection, the database will be updated with the corresponding mood changes.|
|0|If the back option is selected, user is moved back to the main screen and no edits are saved.|

# **DeleteMoodEvent**:
|Use Case Name       |DeleteMoodEvent|
|--------------------|----------------------------------|
|Participating Actors|User, User's followers|
|Goal                |Deletes the mood event on the database.|
|Trigger             |User is in main activity.|
|Preconditions       |Account created, mood exists.|
|Postconditions      |Mood event is deleted from existence.|

|   |Basic Flow:|
|---|--------------------------------|
|1|Delete option is selected by holding down the mood event and tapping the delete button in context menu.|
|2|mood event is deleted on user's mood history.|
|3|User's followers (if any) lose the mood event from their mood history.|

|   |Exceptions:|
|---|--------------------------------|
|2.0|User is offline while deleting mood event.|
|2.1|Mood will be deleted locally.|
|2.2|Once user regains connectivity, mood event will be removed in database as well.|

# **SortMoods**:
|Use Case Name       |SortMoods|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Sort the mood event list based on options that the user chose.|
|Trigger             |User is in the main activity.|
|Preconditions       |Account created.|
|Postconditions      |Mood event list is sorted appropriately.|

|   |Basic Flow:|
|---|--------------------------------|
|1|Sort/filter button is selected on main screen.|
|2|A popup menu appears.|
|3|Amongst other options, there are two menu items that correspond to sorting moods in reverse chronological order based on time and one in chronological order based on time.|
|4|User presses on the reverse chronological order option (Sort).|
|5|Moods in the main list are sorted in reverse chronological order based on its date.|

|   |Exceptions:|
|---|--------------------------------|
|4|User presses on the chronological order option (Reverse Sort).|
|4.1|Moods in the main list are sorted in chronological order based on its date.|
|5|If moods in the main list are displaying user's moods, those moods will be the ones sorted and displayed. Vice versa if moods in the main list are displaying followed moods.|

# **FilterMoods**:
|Use Case Name       |FilterMoods|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Filter the mood event list based on options that the user chose.|
|Trigger             |User is in main activity.|
|Preconditions       |Account created.|
|Postconditions      |Mood event list is filtered appropriately.|

|   |Basic Flow:|
|---|--------------------------------|
|1|Sort/filter option is selected via button on main screen.|
|2|A menu is displayed to user showing several options.|
|3|User presses on the filter by time option.|
|4|Another popup menu displays options for filtering by day, week, month, and year.|
|5|User taps on the day option. In the main list, only moods that have dates within 24 hours of the current time are displayed.|
|6|User presses on sort/filter option again. User selects the filter by emotion option.|
|7|Another popup menu displays options for filtering by any emotion (e.g. anger, confusion, etc.)|
|8|User taps on the anger option. In the main list, only moods that have the emotion state 'Anger'.
|9|User types in a word in the trigger search bar. User presses the search button.|
|10|The main list only displays moods that have contain the word in the search bar within their trigger field.|
|11|After all that filtering, the main list only displays moods with the following conditions: dates within 24 hours of the current time, the angry emotion state, includes word from search bar in their trigger field.
|12|User presses on sort/filter option again. User selects the clear filter option.|
|13|All moods are displayed again since every filter has been removed.|

|   |Exceptions:|
|---|--------------------------------|
|5|If filter is already applied, selecting the same filter will remove the filter. User can verify by seeing that the floating checkmark beside the filter has disappeared afterwards.|
|5.1|Selecting another filter by time option will remove the current time filter and replace it with the new option.|
|8|If filter is already applied, selecting the same filter will remove the filter. User can verify by seeing that the floating checkmark beside the filter has disappeared afterwards.|
|8.1|Selecting another filter by emotion option will remove the current emotion filter and replace it with the new option.|
|10|If filter is already applied, selecting the same filter will remove the filter. User can verify by seeing that the floating checkmark beside the filter has disappeared afterwards.|
|10.1|To remove only this filter, the cross button beside the search button can be pressed.|
|11|If main list is displaying user's moods, those will be moods that are filtered. Vice versa for if the main list is displaying followed users' moods.

# **RequestUserFollow**:
|Use Case Name       |RequestUserFollow|
|--------------------|----------------------------------|
|Participating Actors|User, Another user|
|Goal                |Send a follow request from one user and have the other receive it.|
|Trigger             |In user's own profile page.|
|Preconditions       |Account created, another user with an unique username exists.|
|Postconditions      |The other user receives the user's follow request.|

|   |Basic Flow:|
|---|--------------------------------|
|1|While user is in the profile screen, they can enter into an input field.|
|2|User enters a username into input field.|
|3|User presses on add user button.|
|4|Upon success, User receives a message saying the request was successfully sent.|

|   |Exceptions:|
|---|--------------------------------|
|3.1|If user is not currently online, user receives a message that says "request failed to send."|
|3.2|If there is no user with the username in the input field, user receives a message that says "invalid user."|
|3.3|If user tries to add themselves, user receives a message that says "You cannot ever be friends with yourself. Ever."|
|3.4|If user tries to request to the same user twice, user receives a message that says "request already exists."|

# **RespondToFollow**:
|Use Case Name       |RespondToFollow|
|--------------------|----------------------------------|
|Participating Actors|User, Requester|
|Goal                |User accepts (responds to) follow request.|
|Trigger             |User is in main screen.|
|Preconditions       |Account created, follow request exists.|
|Postconditions      |Follow request disappears and a new follower is added to user's followed list.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User presses on the floating action menu.|
|2|From this menu, user presses on the notification option.|
|3|Screen displays all follow requests sent to user's account. Each request is adorned with an accept and decline option.|
|4|User selects accept option for one of the follow requests.|
|5|Request disappears, and the original requester gets added to user's followed list on their profile.|
|6|Requesting user will now receive the user's most recent mood event.|

|   |Exceptions:|
|---|--------------------------------|
|5.0|User selects decline option. The request disappears from user's screen.|
|5.1|User selects an option but does not have internet connection. Prompt user to regain internet connection. Request is not removed.|

# **ViewMyMoodEvents**:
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
|2|User selects the "change view" option in main activity.|
|3|User's displayed list changes to their own mood history.|

|   |Exceptions:|
|---|--------------------------------|
|3|Any sorting/filtering active is now applied to their own moods (in a list).|

# **ViewMyFollowedEvents**:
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
|3|Any sorting/filtering active is now applied to the followed moods (in a list).|
|3.1|If online connectivity is available, followed lists are updated.|

# **ViewMap**:
|Use Case Name       |ViewMap|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Allow user to view map based on filter settings and/or own mood history or following mood list.|
|Trigger             |User is in main activity.|
|Preconditions       |Account created, mood events with attached map location exist in list.|
|Postconditions      |None.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User presses on floating action menu, then user presses 'map' option in the menu.|
|2|User is shown a map that centers on user's current location.|
|3|Any mood event with a location is displayed on the map by an emoticon symbolizing which emotion state the mood is in.|
|4|User presses on a mood event. The creator of the mood event and its emotion state is displayed in a popup bubble.|
|6|After the user is finished viewing the map, the user returns to the main screen by using the back button.|

|   |Exceptions:|
|---|--------------------------------|
|1|User has no internet connection or current location.|
|1.1|If user does not have internet connection, warn user that they have no internet.|
|1.2|If user has no current location, center view on the middle of the planet.|
|3|If filters are on in the main activity screen, only moods that satisfy the conditions of the filters will be displayed (on top of having a location saved).|
|3.1|If viewing own moods in main activity, only moods displayed will be user's own moods. Vice versa for viewing followed moods in main activity.|

# **ViewNearbyMoods**:
|Use Case Name       |ViewNearbyMoods|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Allow user to view moods in a 5km distance within user on a map.|
|Trigger             |User is in main activity.|
|Preconditions       |Account created, mood events with attached map location within 5 km distance to user exist in database.|
|Postconditions      |None.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User presses on floating action menu, then user presses 'map' option in the menu.|
|2|User is shown a map that centers on user's current location.|
|3|Any mood event with a location within 5km of the user currently is displayed on the map by an emoticon symbolizing which emotion state the mood is in.|
|4|User presses on a mood event. The creator of the mood event and its emotion state is displayed in a popup bubble.|
|5|After the user is finished viewing the map, the user returns to the main screen by using the back button.|

|   |Exceptions:|
|---|--------------------------------|
|1|User has no internet connection or current location.|
|1.1|If user does not have internet connection, warn user that they have no internet.|
|1.2|User cannot move to map screen until they regain internet connection.|
|1.3|If user has no current location, center view on the middle of the planet.|

# **ViewMapMoods**:
|Use Case Name       |ViewMapMoods|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Allow user to view moods in detail on the map.|
|Trigger             |User is in one of the map screens.|
|Preconditions       |Account created, mood events with attached map location exist.|
|Postconditions      |None.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User presses on a mood event. The creator of the mood event and its emotion state is displayed in a popup bubble.|
|2|User presses on the popup bubble.|
|3|User is lead to a screen that displays all of the mood's details. User may also press the view profile button to view the creator's profile.|
|4|After the user is finished viewing the mood, the user returns to the map screen by using the back button.|

|   |Exceptions:|
|---|--------------------------------|
|3|User has no internet connection. User may not view another user's profile until they regain internet connection.|

# **ViewProfile**:
|Use Case Name       |ViewProfile|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Allow user to view their own profile.|
|Trigger             |User is in main activity.|
|Preconditions       |Account created.|
|Postconditions      |None.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User presses on the floating action menu.|
|2|Within the menu, user selects the profile option.|
|3|User is taken to profile screen. Within profile, user may see their profile picture, their unique username, their most recent mood, users they're following, and users that follow them.|
|4|User taps on the profile picture. They are brought to their picture gallery to change their profile picture.|
|5|User may return to the main activity by pressing the back button. Their new profile picture will be saved.|

|   |Exceptions:|
|---|--------------------------------|
|2|If user does not have online connectivity, message will prompt them for internet connection. Do not move to profile screen until connectivity is regained.|
|4|If app does not have photo permissions, user is prompted with a request for photo permission.|
|4.1|If accepts, user can add photo from their gallery.|
|4.2|If denied, user cannot change their profile picture.|

# **TweetMood**:
|Use Case Name       |TweetMood|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Allow user to tweet their moods on twitter.|
|Trigger             |User is in main activity.|
|Preconditions       |Account created, user has created a mood event.|
|Postconditions      |Tweet is created and shown in twitter.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User holds their finger on a mood event. A context menu appears.|
|2|Within context menu, user presses on the "tweet mood" option.|
|3|User is lead to twitter which has already entered the details of the mood.|
|4|After user has selected the 'post' button, user is brought back to main activity.|
|5|On twitter, user's twitter followers can see this tweet.|

|   |Exceptions:|
|---|--------------------------------|
|2|User has no internet connection. User may not access twitter until internet connectivity is regained.|