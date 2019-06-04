# Models
I used the following models in my scene:

Tree

![Tree model](https://puu.sh/DBBQo/ae791f53e4.png)

***

Bush

![Bush model](https://puu.sh/DBBSf/13d373c0e3.png)

***

Flower

![Flower model](https://puu.sh/DBBTO/c375bfe7b1.png)

Since I wanted to make a forest, I needed to have many of these models in my scene. I decided to generate and place them **procedurally**.

## Init
When the scene would load for the first time, I assign **random positions** and **random angles** to the models.
Since they won't move in the scene, only calculating them in the beginning is necessary.

### Instancing
Drawing the same model multiple times can be a pain for the GPU. There is a way to transfer all the positions and rotations in a single operation.

```cpp
glBindVertexArray(VAO);

// set attribute pointers for vec3
glEnableVertexAttribArray(5);
glBindBuffer(GL_ARRAY_BUFFER, treePositionBuffer);
glBufferData(GL_ARRAY_BUFFER, numTrees * sizeof(glm::vec3), &treePositions, GL_STREAM_DRAW);
glVertexAttribPointer(5, 3, GL_FLOAT, GL_FALSE, sizeof(glm::vec3), (void*)0);
glVertexAttribDivisor(5, 1);

// set attribute pointers for vec3
glEnableVertexAttribArray(6);
glBindBuffer(GL_ARRAY_BUFFER, treeRotationBuffer);
glBufferData(GL_ARRAY_BUFFER, numTrees * sizeof(glm::vec3), &treeRotations, GL_STREAM_DRAW);
glVertexAttribPointer(6, 3, GL_FLOAT, GL_FALSE, sizeof(glm::vec3), (void*)0);
glVertexAttribDivisor(6, 1);

glBindBuffer(GL_ARRAY_BUFFER, 0);
glBindVertexArray(0);
```

We need to do this once per models, since the GL_ARRAY_BUFFER are bound to their VAO (Vertex array object).

## Draw
A simple draw is good, but drawing every models, every time, even the ones not showed in the screen can be a pain. I then implemented a culling of my models :

### Culling

Each frame, I check if the model is inside of the camera view or not. I proceed as the follow :
Once : For each model,
1. Find the center of the object (sum of all the positions of the vertices, divided by the number of vertices)
2. From the center, find the vertice that is the most away from the center. Register it as its radius.

Every frame :
1. Calculate the normals of the camera (left, right, up, down)
2. Check if it fits in 
  * Near culling
  * Far culling
  * Left culling
  * Up culling
  * Down culling
3. If every tests passes, we count it as "to draw" and calculate their distance from the camera.
4. We sort the models (to draw the ones in front first)
5. Update the position and rotation buffers (so they fit from the culling)
6. Draw the models

Part 5 could be done in a more optimized way, using a geometryshader for example. 

For now, I pass 2 vec3 per model drawn to the GPU. 
