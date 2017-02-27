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

## **Object-Oriented Analysis and Design**
* initial object-oriented analysis
* Clean UML

## **Unit test**
* Write runnable unit tests, implementation of code not yet required. 

# **Part 4** 
Due by March 13, 2017 at 4pm

Should support about half of all the project requirements by this time. 

## **Use cases to complete:**
1. AccountSetup
  * Setup a profile for the user with an unique username that connects to that specific device only
  * Syncing
2. Login
  * Verify user exists on that specific phone
  * Syncing
3. CreateMoodEvent
  * Create all input fields: date, emotional state, trigger, situation, photo, location checkbox
  * Error check the mandatory fields date, emotional state
  * Update view of added Mood in the main screen
  * Syncing
4. ViewMoodEvent
  * View all available details of mood after longclick from the main screen
5. EditMoodEvent
6. DeleteMoodEvent
7. FilterMoods
8. ViewMap

## **User stories to complete:**

**US 01.01.01**
* As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation.

**US 01.02.01**
* As a participant, I want the emotional states to include at least: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise.

**US 01.03.01**
* As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view.

**US 01.04.01**
* As a participant, I want to view a given mood event and all its available details.

**US 01.05.01**
* As a participant, I want to edit the details of a given mood event of mine.

**US 01.06.01**
* As a participant, I want to delete a given mood event of mine.

**US 02.01.01**
* As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words).

**US 02.02.01**
* As a participant, I want to express the reason why for a mood event using a photograph.

**US 02.03.01**
* As a system administrator, I want the storage for each photographic image to be under 65536 bytes.

**US 02.04.01**
* As a participant, I want to specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd.

**US 03.01.01**
* As a user, I want a profile with a unique username.

**US 04.01.01**
* As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first).

**US 04.02.01**
* As a participant, I want to filter my mood history list to show only mood events that occurred in the most recent week.

**US 04.03.01**
* As a participant, I want to filter my mood history list to show only mood events with a particular emotional state.

**US 04.04.01**
* As a participant, I want to filter my mood history list to show only mood events whose reason why text contains a given word.

**US 06.01.01**
* As a participant, I want to optionally attach my current location to a mood event.

**US 06.02.01**
* As a participant, I want to see a map of the mood events (showing their emotional states) from my filtered mood history list (that have locations).

**US 07.01.01**
* As a participant, I want to add, edit, or delete a mood event while offline, and have any of these changes synchronized once I get connectivity.

**If time permits:** Any user stories in project part 5.

## Release plan for part 4:

**February 23 - February 27**
* US 01.01.01
* US 01.04.01
* US 01.05.01
* US 01.06.01
* US 03.01.01
* US 07.01.01

**February 28 - March 6**
* US 01.02.01
* US 01.03.01
* US 02.04.01
* US 02.01.01
* US 02.02.01
* US 02.03.01

**March 6 - March 13**
* US 04.01.01
* US 04.02.01
* US 04.03.01
* US 04.04.01
* US 06.01.01
* US 06.02.01

# **Part 5**
Due by April 3, 2017 at 4pm.

All projects requirements should be met by this time. 

## **Use cases to complete:**
1. RequestUserFollow
2. RespondToFollow
3. ViewMyMoodEvents
4. ViewMyFollowedEvents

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
* US 05.01.01
* US 05.02.01

**March 20 - March 27**
* US 05.03.01
* US 05.04.01
* US 05.05.01
* US 05.06.01

**March 27 - April 3**
* US 06.03.01
* US 06.04.01

# **Wow Factor**
Extra specifications that go beyond the requirements of the assignment. Only if time permits and allowed by TA.
* Tweeting of your own moods.
* Notification popup to display when people you follow make a new mood.   
* Search for users.
* View profile of other users.