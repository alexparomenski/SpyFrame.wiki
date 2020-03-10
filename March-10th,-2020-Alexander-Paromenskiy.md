### Brief Overview/Introduction
For this week I made it so that the guard rotates based on where he is moving. Created a death screen, and added and implemented the demo into the master branch. 

### Challenges
One of the challenges for this week was with the animation component. After I added rotation it was looping that animation despite me specifying loop: false; I was wondering why it would be looping and it was because it started after the first animation completed "animationcomplete" is the default animation component function which checks whether an animation has completed, however the rotation animation kept restarting because it kept treating animationcomplete as its own animation as well. I changed it by remaining the first animation from "animation" to animation__1 then I specified that rotation will start only when "animationcomplete__1" and that seemed to work. 

### Successes
I was able to create nice pop up screen when the player gets caught by the guard. I also successfully imported all of my code and models into the master branch.

### Number of hours spent on project
7-8 hours (for this week)

### At least one piece of media (Images, video, and/or code snippets must be used when applicable).
Visual feedback: https://gyazo.com/5a5cc7ccde52b71d34cf2695579bd5b1