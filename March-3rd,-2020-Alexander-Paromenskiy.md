### Brief Overview/Introduction
For this week I wanted to add visual feedback when the player is in danger (near the guard) and do something when he gets caught by the guard. I also wanted to rotate the character so the model isn't just facing in one direction. 

### Challenges
I had lots of difficulties rotating the object, I tried both with animations and with code. I believe it didn't work with animations because when I manually tried rotating the model it would rotate around a different pivot point which might of messed up other animations that come after (I need more time to trouble shoot this). My other method was to find the angle between two vectors (Current guard position, previous guard position). However, When the object moved in a straight line  the angle was showing up as (NaN), but when the object was turning it went between 0 to 90 (which I expected), but when I tried to add that angle to the rotation attribute it just span my object around and gave me very weird interaction. 

### Successes
I was able to create nice visual feedback when the player walks close the guard

### Number of hours spent on project
4-5 hours (for this week)

### At least one piece of media (Images, video, and/or code snippets must be used when applicable).
Visual feedback: https://gyazo.com/51dad987885007381337931089322e33

