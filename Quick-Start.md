# SimplyLeaderBoards Quick Start Guide

**Adding the Leaderboard Component:**
1. Create a SimplyLeaderboards account
2. Create a new Game
3. Add the _SimplyLeaderboards_ package from the Unity Asset store, or download this folder: <Link TBD> and add it to your assets folder by Right clicking in your project explorer and selecting "Import new Asset"
4. Add a new empty Game object and add the LeaderBoard component
5. Edit the configuration values to match those displayed on your game in the SimplyBoards web application.
  

**Submitting new game scores:**
Set the values on the `LeaderBoardService.Instance` singleton, and call `SubmitPlayerScore` to submit the score.

```
   // Set player name
   LeaderBoardService.Instance.displayName = "Player Name";
   LeaderBoardService.Instance.gamePlayerScore = 100;
   
   // Submit the score saved as `gamePlayerScore` to your SimplyLeaderboard game 
   LeaderBoardService.Instance.SubmitPlayerScore();
```