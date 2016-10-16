### Data Retrieval:
Data is pulled through the **match v2.2** api call. Requires that you know the matchId for the game. 

For training data, it is also necessary to know the username of the player, and possibly the KDA (or some other defining metric) to figure out which data we want.

### Data Cleaning:
**Rationale:** Sometimes the data we collect is in a format that we cannot use, or sometimes the data is just incomplete or broken! So it is important to process the data, reformat it, and remove any bad data. 

**Reformatting:**    
- remove "teams"
- remove "participantIdentities"
- remove "participants" data for everyone else
- remove "masteries", "runes", "participantId" for the player we care about
- add "rating": "RATING", to the "stats" section
- rename "participants" to "player"

### Data Validation
We need to make sure that the data we get is valid (even after cleaning!). Some things we need to make sure:

- rating field exists, and has a value between "S+" and "D-"
- matchMode = "CLASSIC"
- queueType (possibly)