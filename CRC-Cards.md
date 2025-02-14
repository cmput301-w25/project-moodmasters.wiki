## 1. Class: MoodEvent

| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for encapsulating all the necessary information required for a mood event, this would be things like mood, location, trigger, reason, date, time, and social situation | .Location (needed to represent where the mood event has taken place so the map can display it) |

## 2. Class: Participant
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for encapsulating all the necessary information associated to users, things like username, mood history, and following list | .MoodEventList (will be the class that will contain the mood history list for a participant) <br> .FollowingList (will be the class that implements a participant's following list, has methods to generate the participant's Mood Following List aswell)  |

## 3. Class: MoodEventList
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for storing and sorting/filtering MoodEvents, will have methods for sorting/filtering that will return a new MoodEventList with the MoodEvents in the original MoodEventList sorted/filtered | .MoodEvent (is an aggregate datatype for MoodEvent so MoodEventList requires it to provide its own services)

## 4. Class: FollowingList
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for storing the participants a given participant is following. When participant A follows a different participant called participant B participant B will be added to participant A's FollowingList. Will be used to determine whether participant A can see participant B's mood history (just by looking at participant A's FollowingList and seeing if participant B is in there). Will also be used to generate a participant's Mood Following List which is a list that contains the mood events of all the participants a participant is following | .Participant (contains list of them to represent following list, needed for generating Mood Following List for example) |

## 5. Class: Map
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for storing all the information necessary for the map that will be part of the app, will contain at least a MoodEventList that will have all the MoodEvents that will be shown on the map that we can filter using the MoodEventList methods | .MoodEventList (required so the map knows what MoodEvents it is supposed to display) |

## 6. Class: Location
| Responsibility | Collaboration |
| ------------- | ------------ |
| This class is responsible for representing a location of a MoodEvent, should be compatible with the Map class such that when the map looks at a instance of this class it should be able to put down a marker on the map for where this location represents | None (depends on no other class in this document, just needs to encapsulate a location on a map that the Map class recognizes) |



<!---
## X. Class: Template
| Responsibility | Collaboration |
| ------------- | ------------ |
| | |
-->

