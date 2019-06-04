# Particle system (Fireflies)
I absolutely wanted to have a lot of fireflies in my scene. 

So I implemented a particle system, which looks like this in the end !

[Gif](https://puu.sh/DBEiy/f5f759d701.gif)
![Firefly image](https://puu.sh/DBEkY/c6a998ab7d.jpg)

## Init
Same principle than the models : I used instancing to draw once all the particle on the screen.

## Draw
The drawing method is a bit different.

I implemented a billboard shader, allowing a 2d texture to always face the camera. (from [this tutorial (http://www.opengl-tutorial.org/)](http://www.opengl-tutorial.org/intermediate-tutorials/billboards-particles/billboards/))

![Billboard schema](http://www.opengl-tutorial.org/assets/images/tuto-billboard/principle.png)

By passing CameryRight and CameraUp to the vertex shader, we can calculate the shift to make to make the right display of the texture.
```
vec3 calculated_pos = 
	offset + 
	CameraRight * aPos.x * scale + 
	CameraUp * aPos.y * scale;
```

The texture used is the following : 

![Firefly sprite](https://puu.sh/DBDPX/4d56f0f3a8.png)

### Update of the firefly
Each firefly have a destination point to fly to. It is calculated in a range of position (picking a random x, y and z).
Using a Lerp makes the firefly going straight, without any movement speed alteration, making it boring. Using a parametric function (such as [this one](https://www.wolframalpha.com/input/?i=t%5E2(3-2t), alias ease-in-out, commonly used in HTML animations) makes the movement more fluid and with a glimpse of speed.

Implementation : 
```cpp
float t = 1 - p.timeSinceBegin / p.timeToEnd;
float change = pow(t, 2) / (2.0f * (pow(t, 2) - t) + 1.0f);
```

To avoid fast traveling fireflies, I simply take the difference of position between the starting point and the destination point and divides it by 4 (it makes it fast enough to make it noticeable).

```cpp
//Find a new location to go !
p.startPos = p.destPos;
p.destPos = glm::vec3(
	rand() % range[0] + botRightLimit[0],
	rand() % range[1] + botRightLimit[1],
	rand() % range[2] + botRightLimit[2]
);
p.diffPos = p.destPos - p.startPos;

//Calculate its speed to destination
p.timeToEnd = glm::length(p.diffPos) / (rand() % 4 + 1); // + 1 to avoid a division by 0 !
p.timeSinceBegin = p.timeToEnd;
```
### Culling
To stay simple, I would simply check if the firefly is behind the camera. If so, we don't draw it.

```cpp
p.cameraDistance = glm::dot(p.position, camera.Front) - glm::dot(camera.Position, camera.Front);
if (p.cameraDistance > 0.0f)
	ParticlesCount++;
```

## Bloom and Post processing 
I wanted my firefly to **bloom** around the scene. So I added some post-processing bloom to my fireflies. To make them look "shiny".

I draw the fireflies in a framebuffer, which I pass them into a blur shader, 10 times

(Before blur pass)
![Blur from](https://puu.sh/DBF2O/2f8ea94815.png)
(After blur pass)
![Blur to](https://puu.sh/DBF3B/2a7d5cf773.png)

Using the two images (Additionning) them, makes them the shiny way :

![Bloom finished](https://puu.sh/DBFc4/7ac2edbd72.png)
```
vec4 hdrColor = texture(hdrBuffer, TexCoords).rgba;	
vec3 bloomColor = texture(bloomBlur, TexCoords).rgb;
hdrColor += vec4(bloomColor, 0.0f); // additive blending
```

However, when combining them to the already drawn scene, everything turns black : The back of the frame buffer doesn't register the previous colour of the window. 
I tried using the following :
* Stencil (Not possible, since the buffer isn't passed to the framebuffer)
* Depth buffer (Again, not possible to pass it directly.)
* Discard instruction

The depth method would have been possible if I store the previous depth buffer to a texture, and pass it to the bloom shader, but I went for the third method.

I set the background of the buffer to full white
```cpp
glClearColor(1, 1, 1, 1);
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
```
Once everything drawn, I would simply check if something haven't changed :

```cpp
if(bloomColor.r > 0.99 && bloomColor.g > 0.99 && bloomColor.b > 0.99)
	discard; 
```
Discarding the pixel results in _not drawing_ the pixel. If we don't change the pixel, there is no need to draw  it, right? But that's not enough : the alpha wouldn't take the back of the already drawn pixel.

So I tried to add some alpha to the calculation of the pixel as follow :
```cpp
float a = 3 - bloomColor.r - bloomColor.g - bloomColor.b;

// tone mapping
vec3 result = vec3(1.0) - exp(-hdrColor.rgb * exposure);
// also gamma correct while we're at it       
result = pow(result, vec3(1.0 / gamma));
	
FragColor = gl_FragColor + vec4(result, a);
```

And it works ! We can see on the edge of the firefly that the previous color is taken and added.
I still need to do the discard operation, else all the screen would be a little more **bright**, which is not what I want.

![Zoomed particle, to see the little difference of alpha.](https://puu.sh/DBFEm/8ee9c20d97.png)
