# History
 * Early 2000' I decided to break into the xeen ".cc" file format, got the basics sorted out, but didn't get the graphics files unpacked.
 * Created a facebook page for people who play WoX
 * Discovered some other guys had done a *LOT* better job getting into xeen ".cc" format than I did.
 * Watched the other guys develop http://xeen.wikia.com/ **This monuments work, by other people, is the real hero;** openXeen just stands on its shoulders.
 * I created a c# application that was the foundation of a xeenEngine. It never saw a public release.

![Old C# Platform](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/historical_csharp.png)
 * Development stopped (I think I became interested In arduinos or something).


# Current (prior to github)  
 * Late April 2016, I Moved to Canberra. Decided to do some hobby code.  
 * Picked up xeen and extracted a sprite...  
![First Sprite](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/000_MON.png)
  
 * May 2016, game infrastructure is evolving, sprites are animated, a vision for the architecture now exists.  
![Animated Sprite](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen.png)
  
 * June 2016, Starting to think in java again! (maybe that's not a good thing). Got a hud up and going, because the frontend was lacking due to developing the backend.  
![HUD](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen2.png)

# Current (since joining github)    
 * June 2016, sky in place, Commit to GIT; hopefully making the code public forces me to keep the code base presentable.  
![Sky](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen3.png)
  
 * June 2016, Map support is a focus, Sprites are being organised, MM4 now supported.
![MM4](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen4.png)
  
 * June 2016, Some map support is working, mini-map is now renderable.
![MM4](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen5.png)

 * June (19th) 2016, Screen buddies and other important things.
![MM4](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen6.png)

 * June (21st) 2016, Hello Adventurers.
![MM4](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen7.png)
  
 * June (23rd) 2016, Able to render a ground surface tile.
![MM4](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen8.png)

 * June (30th) 2016, Able to move around a map.
![Map](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen9.png)

 * July (2nd) 2016, Able to walk around the whole darkside map.
![Map](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen10.png)

# First release - v0.1.0 alpha  
 * __July (2nd) First release - v0.1.0 alpha.__  
![Chart](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/loc_chart_v0_1_small.png)
See full [full size version](https://raw.githubusercontent.com/busyDuckman/OpenXeen/master/doco/Dev%20History/loc_chart_v0_1.png)  
    
With this first release I wanted to take stock of where the code is at, where I am heading and what my time is being spent on. I have a job and a family, so openXeen is largely coded in at night or when I can grab 5 minutes. This forces me to code in a manor 'resistant to interruptions' (finish one logical area at a time, use a fully thought out architecture). 
  
What I also need to do Is audit how much time I spend on what. Which is where this line of code by package breakdown comes into play. It breaks my 8.8k lines of code down, telling me where my effort has been spent. I aim to update this graph at every delivery milestone.
What I learnt:
 - 1/3 of the code is concerned with reading and loading files contained in the .cc archives (reds)
 - 1/3 of the code is 'toolbox code' (oranges), stuff that is not relevant to xeen, and ideally would have been provided by java or a 3rd party library.
 - 1/6 is in game mechanics (blues), arguably this is an over investment in mechanics early on. But I am prioritising having a 'game' by the end of the year, not a tech demo.
 - 1/6 is in rendering (greens). The rendering code has been kept as simple as possible. I love to write rendering engines, and know this is a trap. You spend far too much time on rendering 'goodies', then your engine was built without respect to the actual game (because the game did not exist yet) and you have nothing to show in your render. Your'e exhausted, and sometimes coded into a corner.

***

 * July (16th) 2016, Basic support for MM3.
![Map](https://github.com/busyDuckman/OpenXeen/blob/master/doco/Dev%20History/openXeen11.png)
