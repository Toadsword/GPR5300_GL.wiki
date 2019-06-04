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
I wanted my firefly to **bloom** around the scene

