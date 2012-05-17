# Cannon.js Manual

## Introduction
### About
Cannon.js is a rigid body simulation library to be used in games. Programmers can use it to make their game objects move and interact in a realistic way.
Cannon.js is written in JavaScript and can be used together with any browser enabled rendering/game engine.

### Prerequisities
Assumed is that you are familiar with basic physics concepts, such as mass and force. If this is not the case, please consult Wikipedia.
It is also assumed that you have basic knowledge about how to write basic JavaScript applications an how to run a piece of JavaScript in a web browser.

### About this manual
This manual does not cover everything in Cannon.js, though it should be enough to grasp the most important concepts. For more advanced topics, have a look at the documentation, or the source code directly. If you find the manual incorrect or incomplete in some way, feel free to contribute via Github.
The structure of the manual is very much inspired by the manual for Box2D. Credits to Erin Catto and his splendid 2D C++ physics engine.

### Basic concepts
**Shape:** A geometrical shape, such as a sphere or a box.

**Rigid body:** A piece of matter that is assumed indefinitely stiff. Any two points in a rigid body are assumed to always be at a constant distance from each other. We may refer to a rigid body by just saying "body". A rigid body has got a shape and a number of physical properties such as mass and inertia.

**Constraint:** A constraint is a physical connection that removes degrees of freedom from bodies. In 3D a body has 6 degrees of freedom (three translation coordinates and three rotation coordinates). If we take a door and put it on a door hinge we have constrained the door body to the wall. At this point the body can only rotate about the door hinge, so the constraint has removed 5 degrees of freedom.

**Contact constraint:** A special constraint designed to prevent penetration of rigid bodies and to simulate friction and restitution. You do not create contact constraints; they are created automatically by Cannon.js.

**World:** A physics world is a collection of bodies and constraints that interact together. Cannon.js supports the creation of multiple worlds, but this is usually not necessary or desirable.

**Solver:** The physics world has a solver that is used to resolve constraints.

### Units
Cannon.js works with floating point numbers and tolerances have to be used to make Cannon.js perform well. These tolerances have been tuned to work well with meters-kilogram-second (MKS) units.
Cannon.js uses radians for angles.

## Hello Cannon.js
cannon.js/README.markdown contains a Hello World project. The script creates a ground plane and a dynamic sphere. This code does not contain any graphics. All you will see is text output in the console of the box's position over time.
This is a good example of how to get up and running with Cannon.js.

### Creating a World
Every Cannon.js app begins with the creation of a CANNON.World object. CANNON.World is the physics hub that manages objects and simulation.
It is easy to create a Cannon.js world.  First, we create the CANNON.World object. Then we set the gravity to be 9.82 m/s² in the negative z direction:

```
var world = new CANNON.World();
world.gravity.set(0,0,-9.82);
```

We must then provide a Broadphase algorithm to the world so it can find colliding bodies. We use the default NaiveBroadphase:

```
world.broadphase = new CANNON.NaiveBroadphase();
```

So now we have our physics world, let's start adding some stuff to it.

### Creating a body
Bodies are built using the following steps:
1. Define a shape
2. Define a rigid body using the shape and other physical properties needed
3. Add the body to the world.

```
var mass = 5, radius = 1;
var sphereShape = new CANNON.Sphere(radius); // Step 1
var sphereBody = new CANNON.RigidBody(mass,sphereShape); // Step 2
sphereBody.position.set(0,0,0);
world.add(sphereBody); // Step 3
```

In step 1 we create a spherical shape with radius 1. This is just the mathematical description of a sphere, it must be put into a RigidBody before it can move and collide.
In step 2 we create this RigidBody. Bodies become static if the mass is set to zero, but in this case we set mass to 5 kg, which makes the sphere dynamic. Static bodies don't collide with other static bodies, dynamic ones collide with all other bodies.
For step 3 we add the body to the world. By adding it to the world it will move according to forces it is subject to, and collide with other objects.

### Creating a static ground plane
We begin by creating a normal vector. This vector should be of length 1 and points in the direction which you want the plane to face.
Second step is to create the plane shape, and then the body. We give the body zero mass, this will assure the ground body to become static.
Last, we add the ground body to the scene.

```
var normal = new CANNON.Vec3(0,0,1);
var groundShape = new CANNON.Plane(normal);
var groundBody = new CANNON.RigidBody(0,groundShape);
world.add(groundBody);
```

That's it for initialization. We are now ready to begin simulating.

### Simulating the World
So we have initialized the static ground plane and a dynamic sphere. We just have a couple more issues to consider.
Cannon.js uses a computational algorithm called an integrator. Integrators simulate the physics equations at discrete points of time. This goes along with the traditional game loop where we essentially have a flip book of movement on the screen. So we need to pick a time step for Cannon.js. Generally physics engines for games like a time step at least as fast as 60Hz or 1/60 seconds. You can get away with larger time steps, but you will have to be more careful about setting up the definitions for your world.

```
var timeStep = 1.0 / 60.0;
```

In addition to the integrator, Cannon.js also uses a constraint solver. The constraint solver solves all the constraints in the simulation, one at a time. A single constraint can be solved perfectly. However, when we solve one constraint, we slightly disrupt other constraints. To get a good solution, we need to iterate over all constraints a number of times. In this phase the solver computes the impulses necessary for the bodies to move correctly. 
The suggested iteration count for Cannon.js is around 5. You can tune this number to your liking, just keep in mind that this has a trade-off between speed and accuracy. Using fewer iterations increases performance but accuracy suffers. Likewise, using more iterations decreases performance but improves the quality of your simulation. For this simple example, we don't need much iteration. Here are our chosen iteration counts.
world.solver.iterations = 2;

Note that the time step and the iteration count are completely unrelated. An iteration is not a sub-step. One solver iteration is a single pass over all the constraints within a time step. You can have multiple passes over the constraints within a single time step.
We are now ready to begin the simulation loop. In your game the simulation loop can be merged with your game loop. In each pass through your game loop you call world.step(). Just one call is usually enough, depending on your frame rate and your physics time step.
The Hello World program was designed to be simple, so it has no graphical output. The code prints out the position and rotation of the dynamic body.

Here is the simulation loop that simulates 60 time steps for a total of 1 second of simulated time.

```
for (var i = 0; i < 60; ++i){
  world.step(timeStep);
  console.log(sphereBody.position.x, sphereBody.position.y, sphereBody.position.z);
}
```

The output shows the box falling and landing on the ground box. Your output should look like this:

```
0.00 4.00 0.00 // (This needs to be updated)
0.00 3.99 0.00
0.00 3.98 0.00
...
0.00 1.25 0.00
0.00 1.13 0.00
0.00 1.01 0.00
```

### The CANNON.Demo framework
Once you have conquered the HelloWorld example, you should start looking at Cannon.js' demo framework. CANNON.Demo is a demo environment. Here are some of the features:
* Camera with pan and zoom
* Extensible number of scenes
* GUI for selecting scenes [number keys], parameter tuning, and debug drawing options
* Pause [p] and single step simulation [s]

The demo framework has many examples of Cannon.js usage and the framework itself. I encourage you to explore CANNON.Demo as you learn Cannon.js.
Note: the testbed is written using Three.js. CANNON.Demo is not part of the Cannon.js library (build/cannon.js). The Cannon.js library is agnostic about rendering. As shown by the Hello world example, you don't need a renderer to use Cannon.js.

## The World class

## Collision
### Shapes
### Broadphase
### ContactGenerator

## Bodies
### Motionstates
### Creating bodies
### Damping
### Physical properties

## Constraints
### Contact constraints
#### About
#### The CANNON.ContactPoint class
#### Accessing contacts
### User-defined constraints
Not implemented yet, but planned :)

## Callbacks
### Pre-step
### Post-step