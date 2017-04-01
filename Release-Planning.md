# **Release Planning**
Release plan of major use cases and user stories for project parts 4 and 5. This will be used to help track progress and completion of project requirements.

**Overview:**
* [Part 3](#part-3)
* [Part 4](#part-4)
* [Part 5](#part-5)
* [Wow Factor](#wow-factor)

# **Part 3**
Due by February 27, 2017 at 4pm
## **Address TA feedback**
* Requirements Specification
  * ~~Not all preconditions are present, e.g. map won’t work without internet.~~
  * ~~Not all exceptions are present, e.g. internet connection is lost.~~
  * ~~There is also size limit for images.~~
* User Interface Mockup and Storyboard
  * ~~Add descriptions to mockup and storyboard~~
  * ~~Add profile editing page and ability to add images~~
* Release Planning
  * ~~Included several separate sub-tasks. This will help you to better estimate work required.~~

## **Object-Oriented Analysis and Design**
* ~~initial object-oriented analysis~~
* ~~Clean UML~~

## **Unit test**
* ~~Write runnable unit tests, implementation of code not yet required.~~

# **Part 4** 
Due by March 13, 2017 at 4pm

Should support about half of all the project requirements by this time. 

## **Use cases to complete:**
### 1. **AccountSetup**
  * [US 03.01.01](#us-030101)
  * Syncing account to database
  * Keep track of unique usernames
  * Allowing 1 phone to allow multiple users

### 2. **Login**
  * Syncing user to their data
  * User can only access account from phone it was created on

### 3.**CreateMoodEvent**
  * [US 01.01.01](#us-010101)
  * [US 01.02.01](#us-010201)
  * [US 02.01.01](#us-020101)
  * [US 02.02.01](#us-020201)
  * [US 02.03.01](#us-020301)
  * [US 02.04.01](#us-020401)
  * [US 06.01.01](#us-060101)
  * [US 07.01.01](#us-070101)
  * Syncing, update database with new moods
  * Store local changes if offline and manage to Sync once online
  * Array adapter for updating the main screen listview
  * If user selects geo location, ask user for permission to access gps to get their current location if it is turned off. 

### 4. **ViewMoodEvent**
  * [US 01.03.01](#us-010301)
  * [US 01.04.01](#us-010401)
  * Relies on having already created Moods
  * Syncing, have most up to date moods
  * Array adapter for accessing moods to view from the main screen listview

### 5. **EditMoodEvent**
  * [US 01.04.01](#us-010401)
  * [US 01.05.01](#us-010501)
  * [US 07.01.01](#us-070101)
  * Syncing, most up to date information of a mood
  * Array adapter for accessing moods to edit from the main screen listview and updating view
  * Relies on having already created Moods
  * Store local changes if offline and manage to Sync once online

### 6. **DeleteMoodEvent**
  * [US 01.06.01](#us-010601)
  * [US 07.01.01](#us-070101)
  * Relies on having already created Moods
  * Array adapter for accessing moods to delete from the main screen listview and updating view
  * Store local changes if offline and manage to Sync once online

### 7. **FilterMoods**
  * [US 04.01.01](#us-040101)
  * [US 04.02.01](#us-040201)
  * [US 04.03.01](#us-040301)
  * [US 04.04.01](#us-040401)
  * [US 06.02.01](#us-060201)
  * Moods must be up to date with most recent local changes

### 8. **ViewMap (Partial, only current users information to display)**
  * [US 06.02.01](#us-060201)
  * Moods must be up to date with most recent local changes so locations can be placed onto map, only if geo location is specified in the mood creation event

## **User stories to complete:**

### **US 01.01.01**
* As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation.

### **US 01.02.01**
* As a participant, I want the emotional states to include at least: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise.

### **US 01.03.01**
* As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view.

### **US 01.04.01**
* As a participant, I want to view a given mood event and all its available details.

### **US 01.05.01**
* As a participant, I want to edit the details of a given mood event of mine.

### **US 01.06.01**
* As a participant, I want to delete a given mood event of mine.

### **US 02.01.01**
* As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words).

### **US 02.02.01**
* As a participant, I want to express the reason why for a mood event using a photograph.

### **US 02.03.01**
* As a system administrator, I want the storage for each photographic image to be under 65536 bytes.

### **US 02.04.01**
* As a participant, I want to specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd.

### **US 03.01.01**
* As a user, I want a profile with a unique username.

### **US 04.01.01**
* As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first).

### **US 04.02.01**
* As a participant, I want to filter my mood history list to show only mood events that occurred in the most recent week.

### **US 04.03.01**
* As a participant, I want to filter my mood history list to show only mood events with a particular emotional state.

### **US 04.04.01**
* As a participant, I want to filter my mood history list to show only mood events whose reason why text contains a given word.

### **US 06.01.01**
* As a participant, I want to optionally attach my current location to a mood event.

### **US 06.02.01**
* As a participant, I want to see a map of the mood events (showing their emotional states) from my filtered mood history list (that have locations).

### **US 07.01.01**
* As a participant, I want to add, edit, or delete a mood event while offline, and have any of these changes synchronized once I get connectivity.

**If time permits:** Any user stories in project part 5.

## Release plan for part 4:

**February 23 - February 27**
* ~~US 01.01.01~~ - Vuk
* ~~US 01.04.01~~ - Chris
* ~~US 01.05.01~~ - Chris
* ~~US 01.06.01~~ - Chris
* ~~US 03.01.01~~ - Fred
* ~~US 07.01.01~~ - Vuk and Henry

**February 28 - March 6**
* ~~US 01.02.01~~ - Vuk
* ~~US 01.03.01~~ - Vuk and Chris (Colors to differentiate) Fred (Emoticons)
* ~~US 02.04.01~~ - Chris
* ~~US 02.01.01~~ - Vuk
* ~~US 02.02.01~~ - Vuk
* ~~US 02.03.01~~ - Vuk

**March 6 - March 13**
* ~~US 04.01.01~~ - Henry
* ~~US 04.02.01~~ - Henry
* ~~US 04.03.01~~ - Henry
* ~~US 04.04.01~~ - Henry
* ~~US 06.01.01~~ - Vuk
* ~~US 06.02.01~~ - Vuk, Fred, Boris, Henry(needs to be fixed to only show filtered moods)

# **Part 5**
Due by April 3, 2017 at 4pm.

All projects requirements should be met by this time. 

## **Use cases to complete:**
1. RequestUserFollow
  * US 05.01.01
  * Must be online and map viewable to request follows
  * Most up to date synced information of all users and information
2. RespondToFollow
  * US 05.02.01
  * Requesting followers must work beforehand
  * Must be online to receive and respond to follow requests
  * Queue requests from other users when offline, so that when online you can receive all the requests
3. ViewMyMoodEvents
  * US 01.01.01
  * US 01.03.01
  * US 04.01.01
  * US 04.03.01
  * US 04.04.01
  * Will display all user events when filtered or displayed
4. ViewMyFollowedEvents
  * US 05.03.01
  * US 05.04.01
  * US 05.05.01
  * US 05.06.01
  * US 06.03.01
  * Must be online
  * Synced with most up to date information
5. ViewMap (full, view other users information)
  * US 06.03.01
  * US 06.04.01
  * Must be online to view other peoples mood locations.
  * Must be online to filter through other people mood locations.
  * Syncing with most up to date information from all users

## **User stories to complete:**
**US 05.01.01**
* As a participant, I want to ask another participant to follow their most recent mood event.

**US 05.02.01**
* As a participant, I want to grant another participant permission to follow my most recent mood event.

**US 05.03.01**
* As a participant, I want to view as a list the most recent mood events of the participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first).

**US 05.04.01**
* As a participant, I want to filter my mood following list to show only mood events that occurred in the most recent week.

**US 05.05.01**
* As a participant, I want to filter my mood following list to show only mood events with a particular emotional state.

**US 05.06.01**
* As a participant, I want to filter my mood following list to show only mood events whose reason why text contains a given word.

**US 06.03.01**
* As a participant, I want to see a map of the mood events (showing their emotional states and the username) from my filtered mood following list (that have locations).

**US 06.04.01**
* As a participant, I want to see a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of my current location.

## Release plan for part 5:

**March 13 - March 20**
* ~~US 05.01.01~~ - Henry, Boris
* ~~US 05.02.01~~ - Henry, Chris

**March 20 - March 27**
* ~~US 05.03.01~~ - Chris, Boris, Henry
* ~~US 05.04.01~~ - Henry
* ~~US 05.05.01~~ - Henry
* ~~US 05.06.01~~ - Henry

**March 27 - April 3**
* ~~US 06.03.01~~ - Vuk
* ~~US 06.04.01~~ - Boris, Vuk

# **Wow Factor**
Extra specifications that go beyond the requirements of the assignment. Only if time permits and allowed by TA.
* Tweeting of your own moods.
* Notification popup to display when people you follow make a new mood.   
* Search for users.
* View profile of other users.
* Upload photos from phones photo roll
* Legend for markers on maps
* Exporting user moods to CSV file