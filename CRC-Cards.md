## 1. Class: MoodEvent

| Responsibility | Collaboration |
| ------------- | ------------ |
| Store the event's date, time, emotional state, trigger, and the social situation where the event was experienced. | Collaborates with MoodHistory for storage. |

## 2. Class: UserProfile
| Responsibility | Collaboration |
| ------------- | ------------ |
| Stores mood history and list of followed profiles. Has a username. | Collaborates with MoodHistory by storing it.  |

## 3. Class: MoodHistory
| Responsibility | Collaboration |
| ------------- | ------------ |
| Store list of mood events. Create new mood events. Delete mood events. | Collaborates with MoodEvent for creating mood events. Collaborates with UserProfile to save a user's mood history to their profile.|

## 4. Class: FollowerList
| Responsibility | Collaboration |
| ------------- | ------------ |
| Store list of a given user's followers. Allow users to follow new users. Allow a users to see their followed users' mood histories. | Collaborates with UserProfile for following a user. Collaborates with MoodHistory for showing a followed user's mood history. |


## X. Class: Template
| Responsibility | Collaboration |
| ------------- | ------------ |
| | |


