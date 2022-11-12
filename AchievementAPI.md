# AchievemenetAPI

## Functions

### _static_ addAchievement
* Args: (achievementID, achievementName, requires = [])
> **achievementID**, **achievementName** - *string*, **requires** - *Array*
* Returns: boolean


### _static_ grantAchievement
* Args: (player, achievementID)
> **player** - *class instanceof [[Player]]*, **achievementID**
* Returns: boolean
* Give an achievement to player

### _static_ hasAchievement
* Args: (player, achievementID)
> **player** - *class instanceof [[Player]]*, **achievementID**
* Returns: boolean
* Check did the player earned achievement

### _static_ broadcastAchievement
* Args: (player, achievementID)
> **player** - *class instanceof [[Player]]*, **achievementID** 
* Returns: boolean
* Send a message that player earned achievement. Executed by **grantAchievement** method

### _static removeAchievement
* Args: (player, achievementID)
> **player** - *class instanceof [[Player]]*, **achievementID** 
* Returns: boolean
* Remove achievement from player
