# Lights
I wanted to implement shadows! But the dark side wasn't with me.

## What I tried to do
I tried to implement the example used in 21_hello_shadow. However, I had to take count of multiple things : 
* I need to do a light pass, once per object. That includes the terrain and the models, which means a restructuration of the code
* I stumbled on normal rendering problem with the terrain
* Sometimes, the models didn't draw. I had a hard doubt on "how to pass 4x4 matrices to the graphic card, but it wasn't the case.
* So make a light pass, make a colour pass, and then combine both of them
  * The light pass worked fine, however, not the color pass

I believe I messed up on the shader at some point, and gave up to another solution: If I can't make darkness come to me, I will make my light come to them!

## Lights
Using a simple point light where the fireflies flies, add a small toon shadowing to it (non-progressive lights)