# Week 2 Alexander Paromenskiy:
### Brief Overview/Introduction
For this week I was tasked with creating a small demo of how a guard would potentially walk through the level. I also worked on creating a level and story outline. 
### Challenges 
I had some difficulties figuring out the animation component and I'm still trying to figure out how to sequentially play animations (I will ask you in class). What I'm trying to achieve is for the guard to have a specialized path like is scene in the level outline (the path is shaped like an L), so I'm trying to emit another animation when the guard is around the corner which will move him in a different direction, but I have yet to figure out how to do that. 
### Successes 
I was able to figure out how to create a moving block that goes back and fourth around the same area. Now I just have to figure out the turning!
### Number of hours spent on project
3-4 hours (for this week) 
### At least one piece of media (Images, video, and/or code snippets must be used when applicable).

`<a-entity id = "guard"
          class = 'clickable'
          position = "-10 0.5 0"
          geometry = "primitive: box; width: 0.5; height: 1; depth: 0.5"
          material = "color:rgb(70,130,180);" 
          animation = "property:position; from: -10 0.5 0; to:0 0.5 0; dur:5000; easing:easeInOutSine	; dir:alternate; loop:true;";
          animation-component =""
        ></a-entity>`

Media: https://gyazo.com/1bbf91ca3a99432a75d16ffb3737d2a3