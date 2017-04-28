## Assignment PCA1
I have been in couple of game projects before. My first prjects was copy of classic bomberman game 
made with java. Game was made as an assignment for object oriented programming course. The second game was
also a school project but this time made with Unity. I didn't use Unity much myself but I did assets from voxels
and animations using Blender. In this project I want to be programmer and animator.

## Assignment PCA2
**_1. What is GameObject? Where is it used?_**

GameObjects are the fundamental objects in Unity that represent characters, props and scenery. They do not accomplish much in themselves but they act as containers for Components, which implement the real functionality.

**_2. What is Prefab for and how do you make one?_**

Unity has a Prefab asset type that allows you to store a GameObject object complete with components and properties. The prefab acts as a template from which you can create new object instances in the scene. Any edits made to a prefab asset are immediately reflected in all instances produced from it but you can also override components and settings for each instance individually.

You can create a prefab by selecting Asset > Create Prefab and then dragging an object from the scene onto the “empty” prefab asset that appears. If you then drag a different GameObject onto the prefab you will be asked if you want to replace your current gameobject with the new one. Simply dragging the prefab asset from the project view to the scene view will then create instances of the prefab. Objects created as prefab instances will be shown in the hierarchy view in blue text. (Normal objects are shown in black text.)

**_3. What are some main differences and similarities between Hierarchy and Scene view?_**

The Hierarchy window contains a list of every GameObject in the current Scene.

The Scene View is your interactive view into the world you are creating. You will use the Scene View to select and position scenery, characters, cameras, lights, and all other types of Game Object

As objects are added and removed in the Scene, they will appear and disappear from the 
Hierarchy as well.

**_4. While moving a GameObject on scene view, what difference does Global and Local axis have? When would you need to change the axis?_**

When moving object on global axis you are moving it relative to world origin.

When moving object on local axis you are moving it relative to its own origin.

**_5. All GameObjects have one default component, what is it?_**

A GameObject always has a Transform component attached (to represent position and orientation) and it is not possible to remove this

**_6. How can you make a variable to be adjustable from the Unity Editor in a script?_**

You can adjust a variable from Unity Editor by making the variable public.

**_7. What is Rigidbody?_**

Adding a Rigidbody component to an object will put its motion under the control of Unity's physics engine.

**_8. Find out what does Time.deltaTime do in a script?_**

The time in seconds it took to complete the last frame.

## Assignment PCA3
[Roll-a-Ball](http://student.labranet.jamk.fi/~H4193/roll-a-ball/)

## Assignment PCA4
1. Castle Crashers like rpg. The difference is that characters are pirates.
2. Co-op game where players are helping each other to get through puzzles. One character is a humanoid and the other is something that can change its form into e.g. cloud/wind/light source
3. Two player game where one player drives a vehicle and the other player draws a road for the player driving.
4. Two player qwop
5. Shooter where everything starts going faster when player is hurt

![castle-crashers-like-game](http://student.labranet.jamk.fi/~H4193/delete/pirategame.jpg)
![](http://student.labranet.jamk.fi/~H4193/delete/pirategame.jpg)