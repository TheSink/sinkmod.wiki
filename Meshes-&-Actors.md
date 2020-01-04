Here is a reference of all functions related to imported meshes and actors.

The actor target system used here is similar to how audio channels work in the audio part of the Lua API, but in this case only one actor can be targeted at a time.

### ``SpawnActorFromFile(string Filename)``

Generates a procedural mesh from the specified file in /models, and sets it as the target actor.

### ``GetActorByName(string ActorName)``

Sets the target actor to an actor in-game with the specified name. Use the Learn tool to get the name of an actor.

### ``MoveActor(float X, float Y, float Z[, bool Teleport])``

Moves the target actor to the specified X,Y,Z world coordinates. If Teleport is true, the physics velocity of the object will be unchanged during the move process.

### ``RotateActor(float X, float Y, float Z[, bool Teleport])``

Same as MoveActor. X = Roll, Y = Pitch, Z = Yaw.

### ``ScaleActor(float X, float Y, float Z)``

Sets the object scale to the specified X,Y,Z vector.

### ``GetActorTransform()``

**Returns:** Transform data on the target actor:

``GetActorTransform().Location.(X/Y/Z)``

``GetActorTransform().Rotation.(X/Y/Z)``

``GetActorTransform().Scale.(X/Y/Z)``

### ``DestroyActor()``

Destroys the target actor. This action is irreversible.