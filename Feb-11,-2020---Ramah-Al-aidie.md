# Ramah Al aidie
For this week my task was to find out how to send data between pages updating the players position on a map.

# Challenges
There were various challenges throughout the week. Initially I was having difficulty updating the location information, I knew that I needed an update function to be able to send the data, but through research, I came across a stackOverflow which mentioned a setInterval function, which will update 60/second

           ###  setInterval(function() {}, 1000 / 60);

The second challenge was finding out how to map the values from the game world to the values of the game map, again, using [stackOverflow](https://stackoverflow.com/questions/10756313/javascript-jquery-map-a-range-of-numbers-to-another-range-of-numbers) I came across a method

           ###  Number.prototype.map = function (in_min, in_max, out_min, out_max) {
###                 return (this - in_min) * (out_max - out_min) / (in_max - in_min) + out_min;
###             }

The final and biggest challenge was manipulating the location of the red dot using Javascript instead of CSS. I used various methods to try and manipulate the location by setting 
                   ex 1.  dot.x = data
                   ex 2.  dot.setAttribute("translateX",data)
                   ex 3.  dot.style.transform = "translateX(" + data + "px)";

In the end, I realized that in CSS I must set the class to position: absolute; in order to manipulate the position

# Successes
I was successful in manipulating an items position within a certain range

### Hours spent this week: 4.0 - 5.0 hours individual time

# Media
https://gyazo.com/e75951ca5de2fd94c5645c2f63cd8ec8