## Assignment PCA2
1: What is GameObject? Where is it used?
GameObjects are the fundamental objects in Unity that represent characters, props and scenery. 
They do not accomplish much in themselves but they act as containers for Components, which 
implement the real functionality.

2: What is Prefab for and how do you make one?
Unity has a Prefab asset type that allows you to store a GameObject object complete with 
components and properties. The prefab acts as a template from which you can create new object 
instances in the scene. Any edits made to a prefab asset are immediately reflected in all 
instances produced from it but you can also override components and settings for each instance 
individually.

You can create a prefab by selecting Asset > Create Prefab and then dragging an object from 
the scene onto the “empty” prefab asset that appears. If you then drag a different GameObject 
onto the prefab you will be asked if you want to replace your current gameobject with the new 
one. Simply dragging the prefab asset from the project view to the scene view will then 
create instances of the prefab. Objects created as prefab instances will be shown in the 
hierarchy view in blue text. (Normal objects are shown in black text.)

3: What are some main differences and similarities between Hierarchy and Scene view
The Hierarchy window contains a list of every GameObject in the current Scene.

The Scene View is your interactive view into the world you are creating. 
You will use the Scene View to select and position scenery, characters, cameras, lights, 
and all other types of Game Object

As objects are added and removed in the Scene, they will appear and disappear from the 
Hierarchy as well.

4: While moving a GameObject on scene view, what difference does Global and Local axis have? 
When would you need to change the axis?
When moving object on global axis you are moving it relative to world origin.
When moving object on local axis you are moving it relative to its own origin.

5: All GameObjects have one default component, what is it?
A GameObject always has a Transform component attached (to represent position and orientation) 
and it is not possible to remove this

6: How can you make a variable to be adjustable from the Unity Editor in a script?
You can adjust a variable from Unity Editor by making the variable public.

7: What is Rigidbody?
Adding a Rigidbody component to an object will put its motion under the control of Unity's physics engine.

8: Find out what does Time.deltaTime do in a script?
The time in seconds it took to complete the last frame.

## Assignment PCA4
1. Castle Crashers like rpg. The difference is that characters are pirates.
2. Co-op game where players are helping each other to get through puzzles. One character is a humanoid and the other is something that can change its form into e.g. cloud/wind/light source
3. Two player game where one player drives a vehicle and the other player draws a road for the player driving.
4. Two player qwop
5. Shooter where everything starts going faster when player is hurt