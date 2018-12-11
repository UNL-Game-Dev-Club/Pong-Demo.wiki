# Pong Demo Wiki

This wiki is designed to help new incoming club members walk through the basics of creating a Unity game by using Pong as an example game.

# Prerequisites

Please visit the [prerequisites page](https://github.com/UNL-Game-Dev-Club/Pong-Demo/wiki/Prerequisites) to verify that you've fulfilled all of the requirements to start the project. There should be no paid licenses on any software and everything is easy to start learning.

* Unity Engine
* Visual Studio Community
* C# Programming Language Knowledge

# Creating a New Project

Once you've installed all of the prerequisite software, run Unity and start a new project. You should see a screen such as the one below:

<img src="http://people.cs.ksu.edu/~rclafferty/UnityTutorial/Pong/CreateProject.png" style="width:10px">

# Basic Controls and Elements

This section will walk you through a few basic elements of Unity and the basic Unity controls that will be useful for developing games. It is recommended to use an external mouse with a mouse wheel as opposed to a laptop touchpad.

## Unity Editor

<img src="http://people.cs.ksu.edu/~rclafferty/UnityTutorial/Pong/SceneView.png" style="width:10px">

The basic default view shows the **Hierarchy** to the left, **Inspector** to the right, **Project** and **Console** at the bottom, and your **Scene** and **Game** windows in the center. These windows can be rearranged in any order and anchored to any edge, but this is the typical default view. By default, an empty scene will simply contain one **Main Camera** object and one **Directional Light** object.

* Left click to select
* Right click to change the orientation of the camera in the scene
* Middle click to translate the scene
* Scroll up to zoom in
* Scroll down to zoom out

To create an object in the scene, there are several ways to do this:

1. Right click within the Hierarchy window and select the object you wish to create.
2. Click the GameObject tab at the top of the window and select the object you wish to create.
3. Drag an existing object from the project window into the scene or Hierarchy to instantiate an object.

# Pong

Create a new cube object in the scene. When it appears, it should be selected and the Inspector should show it's values.

<img src="http://people.cs.ksu.edu/~rclafferty/UnityTutorial/Pong/CreateCube.png" style="width:10px">

Lets make this cube our paddle. Let's first start by renaming the cube to "LeftPaddle". You can rename an object a few different ways:

1. Change the name at the top of the Inspector and press Enter.
2. Right click on the object in the Hierarchy and click "Rename".

Now, we want to recenter the and re-orient the object. Go to the Inspector and make sure that the Transform values say that the Position is at (0,0,0), the Rotation is at (0,0,0), and the Scale is at (1,1,1).