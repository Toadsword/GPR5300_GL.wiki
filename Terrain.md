# Terrain

I created a basic terrain with [World Machine](https://www.world-machine.com/), a simple and easy way to procedurally generate terrain.

I generated a terrain with it and, with simple parameters (such as height, width, resolution, elevator factor), looks like this.

![Terrain alone](https://puu.sh/DBBpe/a71948f979.jpg)

(sample scene : 99_hello_terrain)

I used basic textures World machine proposed me to generate the textures.

## Draw
The shader needs the following : 
* DiffuseMap (color of the terrain)
* NormalMap (Shape of the terrain)
* HeightMap (Elevation of the terrain)

I exported them all from my World Machine settings. 

The calculations of the height is made in the vertex shader
```
vec4 modelPos = vec4(aPos, 1.0);
float height = texture(heightMap, aTexCoords).r * heightResolution + heightOrigin;
modelPos.y = height;
```