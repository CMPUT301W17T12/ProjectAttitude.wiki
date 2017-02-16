#Use Cases
[AccountSetup](#AccountSetup)  
[CreateMoodEvent](#CreateMoodEvent)  
[ViewMoodEvent](#ViewMoodEvent)  
[EditMoodEvent](#EditMoodEvent)  
[DeleteMoodEvent](#DeleteMoodEvent)  
[FilterMoods](#FilterMoods)  
BELOW ARE TODOs
[RequestFollow](#RequestFollow)  
[AcceptFollow](#AcceptFollow)  
[ViewMyMoodEvents](#ViewMyMoodEvents)  
[ViewMyFollowedEvents](#ViewMyFollowedEvents)  
[ViewMap](#ViewMap)  

***

## <a name=“AccountSetup”/>AccountSetup</a>
|Use Case Name       |AccountSetup|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Setup a profile for the user with an unique username.|
|Trigger             |User opens app for the first time.|
|Preconditions       |None|
|Postconditions      |Create a profile and store it in a database.|

|   |Basic Flow:|
|---|--------------------------------|
|1|User starts program for the first time.|
|2|User is greeted with a login page and a text field. User enters username into the text field.|
|3|Upon selecting the 'finish' option, profile is created and user is moved into the main screen.|

|   |Exceptions:|
|---|--------------------------------|
|2|Username is not unique|
|2.1|If phone was used to originally create the username, allow entry.|
|2.2|If phone was not used to originally create the username, prompt user to use another username.|

***

## <a name=“CreateMoodEvent”/>CreateMoodEvent</a>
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
|6|User selects the 'create' option.|
|7|User is moved back to the main screen where the event can now be seen.|
|8|User's followers (if any) can now view the mood event on their devices.|

|   |Exceptions:|
|---|--------------------------------|
|6|User did not specify an emotion. Alerts the user to the missing field instead of creating event.|
|0|If user selects the back option, user is moved back to the main screen and no mood event is created.|

***

## <a name=“ViewMoodEvent”/>ViewMoodEvent</a>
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

***

## <a name=“EditMoodEvent”/>EditMoodEvent</a>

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
|2|User can edit or add details to mood event via input fields. Refer to CreateMoodEvent use case for more detail.|
|3|User selects the 'finish' option after finished with their edits.|
|4|User is sent back to the main display with the mood event edited.|
|5|User's followers (if any) receive the edits made to the mood event.

|   |Exceptions:|
|---|--------------------------------|
|3|If emotion field is empty, alert the user and do not go to step 4.|
|0|If the back option is selected, user is moved back to the main screen and no edits are made.|
|0.1|Should the back option prompt user to save changes?|

***

## <a name=“DeleteMoodEvent”/>DeleteMoodEvent</a>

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
|3|If the no option is selected, prompt disappears.|

***

## <a name=“FilterMoods”/>FilterMoods</a>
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
|2|A prompt is displayed to user showing several boxes and input fields.|
|3|User can filter by only mood events from recent week by checking the appropriate box.|
|4|User can filter by only mood events with a particular emotional state by choosing an emotion in a field.|
|5|User can filter by only mood events whose reason why contains a word inputted by the user via input field.|
|6|After user is finished with the filter prompt, list is filtered according to applied filter(s).

|   |Exceptions:|
|---|--------------------------------|
|2|If user selects the 'cancel' option in prompt, no filter is applied.



Template
## <a name=“”/></a>
|Use Case Name       |Nothing|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                ||
|Trigger             ||
|Preconditions       ||
|Postconditions      ||

|   |Basic Flow:|
|---|--------------------------------|
|1||
|2||
|3||
|4||

|   |Exceptions:|
|---|--------------------------------|
|2||
|2.1||
|2.2||