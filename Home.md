# Pong Demo Wiki

This wiki is designed to help new incoming club members walk through the basics of creating a Unity game by using Pong as an example game.

Created by Casey Lafferty, Masters student in Computer Science
Contact via rclafferty AT huskers DOT unl DOT edu

# Prerequisites

Please visit the [prerequisites page](https://github.com/UNL-Game-Dev-Club/Pong-Demo/wiki/Prerequisites) to verify that you've fulfilled all of the requirements to start the project. There should be no paid licenses on any software and everything is easy to start learning.

* Unity Engine
* Visual Studio Community
* C# Programming Language Knowledge

# Creating a New Project

Once you've installed all of the prerequisite software, run Unity and start a new project. You should see a screen such as the one below:

![](http://people.cs.ksu.edu/~rclafferty/UnityTutorial/Pong/CreateProject.png???)

# Basic Controls and Elements

This section will walk you through a few basic elements of Unity and the basic Unity controls that will be useful for developing games. It is recommended to use an external mouse with a mouse wheel as opposed to a laptop touchpad.

## Unity Editor

![](http://people.cs.ksu.edu/~rclafferty/UnityTutorial/Pong/SceneView.png???)

The basic default view shows the **Hierarchy** to the left, **Inspector** to the right, **Project** and **Console** at the bottom, and your **Scene** and **Game** windows in the center. These windows can be rearranged in any order and anchored to any edge, but this is the typical default view. By default, an empty scene will simply contain one **Main Camera** object.

* Left click to select
* Right click to change the orientation of the camera in the scene
* Middle click to translate the scene
* Scroll up to zoom in
* Scroll down to zoom out

To create an object in the scene, there are several ways to do this:

1. Right click within the Hierarchy window and select the object you wish to create.
2. Click the GameObject tab at the top of the window and select the object you wish to create.
3. Drag an existing object from the project window into the scene or Hierarchy to instantiate an object.

### Child Objects

It can be helpful to structurally organize the objects within the scene. If multiple children make the foundation for the parent object (such as hands, feet, arms, legs, etc making up a human), then it would make sense that some objects are structurally within (i.e. children of) another object.

To make an object a child of another object, you may either 1) select the object in the Hierarchy that you wish to be the parent and then create the child object or 2) click and drag an existing object (child object) within the Hierarchy onto the desired parent object.

### 2D vs 3D View

It can be helpful for 2D or 2.5D (which is a 2D game with 3D objects/effects) game development to be done in 2D mode. Switch to 2D mode by simply clicking the "2D" button in your Scene window. It may also help to have your Camera in Orthographic view. Do this by selecting the Main Camera, go to Camera under the Inspector window, and click on the Projection option. The default is Orthographic in 2D games and Perspective in 3D games. However, it can be changed at will in either mode.

For this demo, let's leave our scene in 2D view, but we can swap to 3D view at some parts to help manage layers.

The default object selector tool (in the top left of the editor) in 2D is the Rect Tool, often useful for UI and sprite manipulation. Since we won't be doing much of that in this tutorial, let's switch that to the Move tool. This will allow us to move objects in the scene a little smoother.

# Pong

Now we are ready to get started on making the Pong game! In case you're not familiar with the game, there are simply 2 paddles and 1 ball on the screen. The left paddle is the player and the right paddle is the AI or a second player. We will start by coding this as AI, but then explore how to implement multiplayer functionality. The goal of the game is to hit the ball past the opposing player to their goal. Effectively, it's a 2D table tennis game.

### Controls:

* Up and Down arrows : Move the player up and down
* Spacebar : Start the game

There aren't a whole lot of controls to implement, so this will prove to be an easy introduction to game development.

## Creating the Prefabs

Create a new cube object in the scene. When it appears, it should be selected and the Inspector should show it's values.

![](http://people.cs.ksu.edu/~rclafferty/UnityTutorial/Pong/CreateCube.png???)

Lets make this cube our paddle. Let's first start by renaming the cube to "Paddle". You can rename an object a few different ways:

1. Change the name at the top of the Inspector and press Enter.
2. Right click on the object in the Hierarchy and click "Rename".

Now, we want to recenter the and re-orient the object. Go to the Inspector and make sure that the Transform values say that the Position is at (0,0,0), the Rotation is at (0,0,0), and the Scale is at (1,1,1).

Before doing anything else, select the Paddle object in the Hierarchy and drag it into the Project window to create a Paddle prefab. Prefabs allow you to design a blueprint of sorts for the type of gameobject, which can be instantiated later. Let's make this paddle longer to match the Pong style. **NOTE: _MAKE SURE YOU HAVE THE OBJECT SELECTED IN THE PROJECT VIEW!_** Otherwise, you'll be editing the instantiated object, not the blueprint. To scale the prefab, use the **Scale** values in the transform. Let's scale it 3 in the Y direction, everything else stays as 1, so the resulting vector should be (1,3,1). To check if you've done this correctly, delete the Paddle object from the scene and then click and drag the prefab from the Project window to the Hierarchy. The Paddle object should reappear with the same size and scaling as it had before.

Let's make this first prefab our Left Paddle object. Let's rename the object to "Left Paddle" and, using the arrows in the scene view or the Transform values, move the left paddle to the left side of the play space. The **play space** is that which will be shown in-play. If you've done it correctly, switch to the Game window and you should see the cube on the left side of the screen.

Now, repeat these last few steps to create the "Right Paddle" object. Click and drag the Paddle prefab into the Hierarchy and move it to the right side of the screen. Then rename it to be "Right Paddle".

For the last object, we need a ball in the scene. Let's create a Sphere object in the scene and rename it to be "Ball". Keep the ball at position (0,0,0) and scale (1,1,1) for the time being. Then, let's make the Ball object a prefab by dragging it into the Project window.

**Note:** It is recommended to keep your assets organized within your Project window. In the screenshot, you will see all prefabs have been moved to a Prefabs folder.

![](http://people.cs.ksu.edu/~rclafferty/UnityTutorial/Pong/CreateBall.png)

## Creating the Code

We first need to create the scripts within Unity so that we may link them to their respective objects. There are several ways to create scripts within Unity:

1. Right click within the Project window, go to Create, and click C# Script.
2. Click on the object which you want to attach the script, go to the Inspector window, click Add Component, and click New Script.
3. In the menu at the top of the editor, click Assets, go to Create, and click C# Script.

To attach a script to an object, simply drag it from the Project window onto the object in the Hierarchy which you'd like to attach it to.

Create a script called PlayerMovement and attach it to the Left Paddle object. Now, double-click the new PlayerMovement script within the Project window to open it in Visual Studio.

**Note:** It is recommended to keep your assets organized within your Project window. In the screenshot, you will see all scripts have been moved to the Scripts folder.

### What is PlayerMovement doing?

The PlayerMovement script is defining actions and capturing input related to moving the main player. These include the player movement controls listed above in the introduction.

When the code opens, we will see an empty script that looks like the following:

```csharp
using UnityEngine;
public class PlayerMovement : MonoBehaviour {
    // Use this for initialization
    void Start() {

    }
    // Update is called once per frame
    void Update() {

    }
}
```

Since the only thing we have to worry about right now is moving the paddle, we will start with the Update method. We want to say if we are pressing down an up arrow, we want to move the paddle up. We will do this by checking the input from the user.

```csharp
float verticalInput = Input.GetAxis("Vertical");
```

Well, what does this mean? We are checking if the user has pressed a button (or other form of input) that lines up with our Vertical axis. The vertical axis is already pre-defined in Unity, but you can verify this by going to Edit -> Project Settings -> Input. There, you'll see the list of axis entries (20 by default) and see which buttons map to which axis.

**NOTE:** As of Unity 2018.3.0f2, the input settings have been changed to Edit -> Project Settings -> Input.

For now, we will be using the default axis set, which maps W and Up Arrow as positive on the Vertical axis and S and Down Arrow as negative.

Once we've stored the verticalInput variable, we need to check it to see if we need to move the player. There's three checks we need to make:

1. Move upwards

2.  Move downwards

3. Stay still

Now, how do we use verticalInput to implement that?

```csharp
if (verticalInput > 0.0f) {
    // Move Up
}
else if (verticalInput < 0.0f) {
    // Move Down
}
else {
    // Stay still
}
```

### Dead Values

Will this work? Short answer: kind of. If you're familiar with floats, you'll know there's never really such a thing as 0.0f exactly. This may cause your player to drift when you're not holding a button down. Another thing is that your keyboard or controller may be reading a 0.01f input or such, which could also cause your player to drift. Therefore, we need to set a dead value. **Dead values** are thresholds that limit input to prevent drifting or unintended input as stated before. This dead value can be set either in the code or in the Input settings that were mentioned before. For now, this tutorial will work with dead values in the code.

```csharp
float deadValue = 0.5f;
```

With a dead value of 0.5f, the player will not accidentally be drifting. Therefore, we need to change the if statements to check against the dead value, not against 0.0f.

```csharp
using UnityEngine;
public class PlayerMovement : MonoBehaviour {

    float deadValue;

    // Use this for initialization
    void Start() {
        deadValue = 0.5f;
    }
    // Update is called once per frame
    void Update() {
        float verticalInput = Input.GetAxis("Vertical");
	if (verticalInput > deadValue) {
	    // Move Up
	}
	else if (verticalInput < deadValue) {
	    // Move Down
	}
	else {
	    // Stay still
	}
    }
}
```

Is this right? Not quite. Negative input should be checked against a negative dead value. Therefore, it should look like this:

```csharp
    using UnityEngine;
    public class PlayerMovement : MonoBehaviour {

    float deadValue;

    // Use this for initialization
    void Start() {
        deadValue = 0.5f;
    }
    // Update is called once per frame
    void Update() {
        float verticalInput = Input.GetAxis("Vertical");
        if (verticalInput > deadValue) {
            // Move Up
        }
        else if (verticalInput < 0 - deadValue) {
            // Move Down
        }
        else {
    	    // Stay still
        }
    }
}
```

If you so choose, you can change 0 - deadValue to a negativeDeadValue declared up top, but it won't make much of a difference.

### How do we move up and down?

We move up and down by using the Translate() function:

```csharp
this.transform.Translate(...);
```

We first need to tell it what direction and how far to translate. It takes in a Vector object, so we need to create one.

```csharp
Vector2 translationVector = new Vector2();
```

How far are we moving in each direction? Well, we're simply moving up and down, which is the Y axis. Therefore, there is no movement in the X axis.

```csharp
translationVector.x = 0.0f;
```

How far in the Y axis are we going? Let's start with 0.5f.

```csharp
float speed = 0.5f;
```

Let's treat the speed value here as a rate (meters per second). On every frame, we want to move the distance that would've been traveled if going at a constant 0.5 meter per second (m/s). To find that, we do the following:

```csharp
translationVector.y = speed * Time.deltaTime;
```

Now we call the Translate function:

```csharp
this.transform.Translate(translationVector);
```

Another way to do this process is to call the translate function with a new Vector2 object in the parameter:

```csharp
this.transform.Translate(new Vector2(0.0f, speed));
```
	
To move down, we use the negative values:

```csharp
Vector2 translationVector = new Vector2();
translationVector.x = 0.0f;
translationVector.y = -1 * speed * Time.deltaTime;
this.transform.Translate(translationVector);
```

What do we do for staying still? Nothing. Don't put any code there:

```csharp
if (verticalInput > deadValue) {
    // Move Up
    Vector2 translationVector = new Vector2();
    translationVector.x = 0.0f;
    translationVector.y = speed * Time.deltaTime;
    this.transform.Translate(translationVector);
}
else if (verticalInput < 0 - deadValue) {
    // Move Down
    Vector2 translationVector = new Vector2();
    translationVector.x = 0.0f;
    translationVector.y = -1 * speed * Time.deltaTime;
    this.transform.Translate(translationVector);
}
else {
    // Stay still
}
```

Great! Now we have a player that moves up and down. The paddle is able to travel outside of the play space, but we will fix that later. For now, we need the ball to move back and forth horizontally (no vertical movement yet). How do we do this?

We need to create a BallMovement script and attach it to the Ball **prefab**. This will allow us to attach the script to the blueprint of the Ball so that if we choose to instantiate multiple Ball objects, they will already have the script attached.

Again, we have our empty script. We need to have the Ball store a speed.

```csharp
float speed = 5.0f;
```

Let's treat the speed value here as a rate (meters per second). On every frame, we want to move the distance that would've been traveled if going at a constant 5 meter per second (m/s). To find that, we do the following:

```csharp
float distanceTraveled = speed * Time.deltaTime;
```

Then we use the Translate function like we did for the Paddle object.

```csharp
Vector2 translationVector = new Vector2();
translationVector.x = distanceTraveled;
translationVector.y = 0.0f;
this.transform.Translate(translationVector);
```

To change directions, we want to declare a method for that:

```csharp
void ChangeHorizontalDirection() {
    speed = -1 * speed;
}
```

Finally, we have this code:

```csharp
using UnityEngine;
public class BallMovement : MonoBehaviour {
		
    float speed;

    // Use this for initialization
    void Start() {
        speed = 5.0f;
    }

    // Update is called once per frame
    void Update() {
        float distanceTraveled = speed * Time.deltaTime;
        Vector2 translationVector = new Vector2();
        translationVector.x = distanceTraveled;
        translationVector.y = 0.0f;
    }

    // To be used when collision occurs
    void ChangeHorizontalDirection() {
        speed = -1 * speed;
    }
}
```

When the Ball collides with a Paddle, we want the ball to change directions. If you were to try it right now, you'll see that the Ball will glide straight through the Paddle objects because we don't _actually_ have collision working right now. Let's fix that.

## Collision Detection - Background

Collision Detection is a fancy term for detecting and dealing with objects running into each other. This can be done with the use of Collider objects, which we can attach to objects such as the Ball and the Paddle.

Since we are using 3D objects, there are some important distinctions that need to be clarified:

* 3D colliders are required for 3D objects
	* "Sphere Collider"
	* "Box Collider"
	* Have names without "2D" at the end
* 3D rigidbodies are required for 3D objects
	* Simply called "Rigidbody"

* 2D colliders are used for 2D objects
	* "Circle Collider 2D"
	* "Box Collider 2D"
	* Have "2D" at the end of the name
* 2D rigidbodies are used for 2D objects
	* "Rigidbody 2D"

Hopefully this will help clarify any confusion going forward.

## Collision Detection - Unity

In Unity, go to the Ball prefab and add a component called Rigidbody (3D rigidbody). Make sure to **uncheck gravity** or else the ball will fall off of the play space. Then go to your Ball object in the scene and verify if it has been updated. If not, click "Revert" at the top of the Inspector window. Also verify that both the Left Paddle and Right Paddle have Box Colliders (3D box colliders) on them. If not, go to the Paddle prefab and add them and update like you did with the Ball.

After this, we need to add the bit of code to **BallMovement** to tell the Ball to flip directions:

```csharp
private void OnCollisionEnter(Collision collision) {
    if (collision.collider.name.Contains("Paddle")) {
        ChangeDirections();
    }
}
```

Once all of this is done, we should be good to go. Our ball will go horizontally back and forth, while our main player paddle can move up and down. 

## Angled Ball Movement
A Pong game is pretty boring if all the Ball is doing is going back and forth. There's no challenge there. Let's fix that.

### How do we want to determine the angle?

The Ball has to move at an angle somehow, right? Let's make it a random angle between 45 degrees upward and -45 degrees downward for now, with 0 being straight horizontal.

```csharp
float verticalStep = Random.value;
```

This statement retrieves a random value between 0 (inclusive) and 1 (inclusive). This value can be used as the step in the vertical direction. This would cause the ball to travel (at most) 1 world unit in the X direction and 1 world unit in the Y direction, resulting in a Y = X type of line.

Now, add that verticalStep line to the ChangeHorizontalDirection() method:

```csharp
void ChangeHorizontalDirection() {
    speed = -1 * speed;
    verticalStep = Random.value;
}
```

And make that affect the Y value in the translationVector:

```csharp
translationVector.y = verticalStep;
```
	
Great, but what happens if it hits the roof? Well, let's create another ChangeHorizontalDirection() method, but this time it will change the vertical step direction.

```csharp
void ChangeVerticalStepDirection() {
    verticalStep = -1 * verticalStep;
}
```

The resulting code should be as follows:

```csharp
using UnityEngine;
public class BallMovement : MonoBehaviour {

    float speed;
    float verticalStep;

    // Use this for initialization
    void Start() {
        speed = 1.0f;
        verticalStep = 0.0f;
    }

    // Update is called once per frame
    void Update() {
        float distanceTraveled = speed * Time.deltaTime;
        Vector2 translationVector = new Vector2();
        translationVector.x = distanceTraveled;
        translationVector.y = 0.0f;
    }

    // To be used when collision occurs
    void ChangeHorizontalDirection() {
        speed = -1 * speed;
        verticalStep = Random.value;
    }

    private void OnCollisionEnter(Collision collision) {
        if (collision.collider.name.Contains("Paddle")) {
            ChangeDirections();
        }
    }

    void ChangeVerticalStepDirection() {
        verticalStep = -1 * verticalStep;
    }
}
```

## Boundary Collision

Now how do we _actually_ get it to bounce off the roof? We create boundaries on the play space using colliders.

Go to Unity and make an empty object called "Play Space". Reset the new object's Transform to be position (0,0,0), rotation (0,0,0), and scale (1,1,1). Now create 2 more empty objects and call them "Wall" and "Goal". Reset these objects' transforms as well. Make the Play Space object the parent of the 2 objects. It should look like this in the Hierarchy:

Play Space
-> Wall
-> Goal

 The order of the listing does not matter, just the fact that the 2 objects are underneath the Play Space.

Now, drag Wall into the Project window to create a prefab. This will allow you to create the blueprint for the walls, which will be the floor and the ceiling. With the Wall **prefab** selected, add a Box Collider to the prefab and make it expand the width of your play space (scale x = widthOfPlaySpace). For example, the screenshot will show that the play space has a width of 20 units (scale x = width of 20). Once that is done, take the Goal **prefab**, add a Box Collider to it, and expand it to be the height of your play space (scale y = heightOfPlaceSpace). Once again, the screenshot will show that the play space has a height of 10 units (scale y = 10).

After this, we will want two Wall objects in the scene: one for the floor and one for the ceiling. Rename the Wall **object** in the scene to be "Wall - Floor" and create another one called "Wall - Ceiling". Wall - Ceiling will need to rest at the top of the play space with it's bottom border aligning with the top of the camera view. Likewise with the floor, Wall - Floor will need to rest at the bottom of the play space with it's top border aligning with the bottom of the camera view. This is so it looks like the ball is bouncing off the screen, not an invisible box.

![](http://people.cs.ksu.edu/~rclafferty/UnityTutorial/Pong/PlaySpace.png)

Now, add the following bit to BallMovement.cs :

```csharp
private void OnCollisionEnter(Collision collision) {
    if (collision.collider.name.Contains("Paddle")) {
        ChangeHorizontalDirection();
    }
    else if (collision.collider.name.Contains("Wall")) {
        ChangeVerticalStepDirection();
    }
}
```

Now, collisions should work. Hooray!

## Scoring Goals

The last thing that we need to add is keeping track of goals. We need to change the Box Colliders on the **Goal - Left** and **Goal - Right** objects to be triggers. This means that instead of colliding, it's sensing for a collision but will not react. To do this, go to the Box Collider on the Goal **prefab** and check the box that says "Is Trigger". Then, create a script called **GoalBehavior** and open it in Visual Studio.

### Goal Behavior

GoalBehavior.cs will manage sensing for the goals and what to do after a player scores a goal.

## Opponent Movement

### Coming soon!