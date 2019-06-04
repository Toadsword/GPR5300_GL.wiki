# Particle system (Fireflies)
I absolutely wanted to have a lot of fireflies in my scene. 

So I implemented a particle system, which looks like this in the end !

![Fireflies gif](https://puu.sh/DBDoZ/c2b3f61c40.gif)

## Init
Same principle than the models : I used instancing to draw once all the particle on the screen.

## Draw
The drawing method is a bit different.

I implemented a billboard shader, allowing a texture to always face the camera. (from [this tutorial (http://www.opengl-tutorial.org/)](http://www.opengl-tutorial.org/intermediate-tutorials/billboards-particles/billboards/))

```
vec3 calculated_pos = 
	offset + 
	CameraRight * aPos.x * scale + 
	CameraUp * aPos.y * scale;
```

![Billboard schema](http://www.opengl-tutorial.org/assets/images/tuto-billboard/principle.png)