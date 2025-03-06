## 1. Class: MoodEvent

| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for encapsulating all the necessary information required for a mood event, this would be things like mood, location, trigger, reason, date, time, and social situation | .Location |

## 2. Class: Participant
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for encapsulating all the necessary information associated to users, things like username, mood history, and following list | .MoodHistoryList <br> .FollowingList  |

## 3. Class: MoodEventList
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for storing MoodEvents, will have methods for sorting/filtering (will get the help of the FilterMoodEventList for this) that will return a new MoodEventList with the MoodEvents in the original MoodEventList sorted/filtered | .MoodEvent <br> .FilterMoodEventList 

## 4. Class: FollowingList
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for storing the participants a given participant is following. When participant A follows a different participant called participant B participant B will be added to participant A's FollowingList. Will be used to determine whether participant A can see participant B's mood history. Will also be used to generate a participant's Mood Following List which is a list that contains the mood events of all the participants a participant is following | .Participant |

## 5. Class: Map
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for storing all the information necessary for the map that will be part of the app, will contain at least a MoodEventList that will have all the MoodEvents that will be shown on the map that we can filter using the MoodEventList methods | .MoodEventList |

## 6. Class: Location
| Responsibility | Collaboration |
| ------------- | ------------ |
| This class is responsible for representing a location of a MoodEvent, should be compatible with the Map class such that when the map looks at a instance of this class it should be able to put down a marker on the map for where this location represents | .None |

## 7. Class: MoodHistoryList
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that is responsible for storing the Moodevents for a certain user, will inherit from MoodEventList which will contain basic methods that are required for all MoodEventLists (example sorting and filtering methods) | .MoodEventList |

## 8. Class: MoodFollowingList
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that is responsible for storing the Moodevents for each participant that a user follows, will inherit from MoodEventList which will contain basic methods that are required for all MoodEventLists (example sorting and filtering methods)  | .MoodEventList |

## 9. Class: Mood
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that is responsible for storing the Moods for the app, there will be 8 of these objects for each possible emotion and each emotion in this class will be associated with a color and a emoticon that will also be stored in this class | .Emotion |

## 10. Class: Emotion
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will represent each of the emotions that are possible in the app (happy, sad, angry, disgusted, surprised, ashamed, confused, and scared) and give operations that can be done on these emotions to produce useful data (example methods to convert each emotion to the string data type) | .None |

## 11. Class: SocialSituation
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will represent each of the social situations that are possible in the app (alone, pair, several, and crowd) and give operations that can be done on these social situations to produce useful data (example methods to convert each social situations to the string data type) | .None |

## 12. Class: FilterMoodEventList
| Responsibility | Collaboration |
| ------------- | ------------ |
| Class that will be responsible for doing all the necessary filtering of MoodEventLists that are needed, stuff like filtering only the recent MoodEvents, filtering only ones with a particular mood associated to them, words that occur in the reason why text | .MoodEventList |

<!---
## X. Class: Template
| Responsibility | Collaboration |
| ------------- | ------------ |
| | |
-->

