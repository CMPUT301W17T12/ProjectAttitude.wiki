#Use Cases

***

## AccountSetup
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
|3|Upon success, profile is created and user is moved into the main screen.|

|   |Exceptions:|
|---|--------------------------------|
|2|Username is not unique|
|2.1|If phone was used to originally create the username, allow entry.|
|2.2|If phone was not used to originally create the username, prompt user to use another username.|

***

## CreateMoodEvent
|Use Case Name       |CreateMoodEvent|
|--------------------|----------------------------------|
|Participating Actors|User|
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
|5|User (optionally) writes a situation in the social situation field.|
|6|User selects the 'create' option.|
|7|User is moved back to the main screen where the event can now be seen.|

|   |Exceptions:|
|---|--------------------------------|
|6|Missing an emotion. Alerts the user to the missing field.|

Template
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