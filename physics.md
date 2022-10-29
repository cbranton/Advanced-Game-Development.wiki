
# Game Physics (TODO: integrate with github version)

Reading: Madhav Ch 7

## Definitions

Kinematics – the study of movement over time. Not concerned with the cause of the movement nor mass of the object

Dynamics – Study of forces and masses that cause the kinematic quantities to change as time progresses.


## Collisions

Use volumes (colliders) to determine when two objects intersect.


## Particle Systems

Particle systems simulate physical systems involving gases, liquids, plasmas, as well as non-rigid materials like jelly or cloth. The particle system generates infinitely small objects that have Mass, Position and Velocity. These elements are virtually always sprites, turned to face the camera.

Motion of a Newtonian particle is governed by:
- F=ma (F=force, m=mass, a=acceleration)
- a=dv/dt (Change of velocity over time- v=velocity; t=time)
- v=dp/dt (Change of distance over time- p=position)

So a basic data structure for a particle consists of: 
Force, mass, velocity, position.


Sophisticated particle systems define additional properties -- often variable -- including  lifetime, size, and many others.

For example, a particle might be represented as:
``` java
class Particle {
float mass;
Vector3 position;	// [3] for x,y,z components
Vector3 velocity;
Vector3 forceAccumulator;
} 
```
forceAccumulator is here because the particle may be acted upon by several forces.

e.g Soccer Ball
- force of gravity 
- someone kicking it
- anything else that will impart a force on the particle 

Use vector addition to add force components to the forceAccumulator.

### Example particle system
``` java
class ParticleSystem {
List<Particle> listOfParticles;
int maxParticles;
void EulerStep();	// Discussed later
}
```

### Particle Dynamics
``` java
For each particle {
    Compute the forces that are acting on the particle.
    Compute the acceleration of each particle:
    Since F = ma;  a = F/m
    Compute velocity of each particle due to acceleration and previous velocity.
    Compute the new position of the particle based on velocity and previous position.
}
```

#### Calculating motion
```
Position(t) = 
		InitialPosition + 
		InitialVelocity * t + 
		InitialAcceleration * t2
```

#### Calculating relative position
So to find velocity we need to find the integral of acceleration?
To find the position we need to find the integral of velocity. 
A simple numerical integration method (Euler’s Method) used for our case would be:
To find velocity at each simulation timestep:
- v(t+dt) = v(t) + dt * v’(t) = v(t) + dt * a(t)
- We know a(t) from F=ma
To find the position at each simulation timestep:
- p(t+dt) = p(t) + dt * p'(t) = p(t) + dt * v(t)
- we know v(t)

#### Euler integration code (EulerStep)
To find velocity at each simulation timestep:
v(t+dt) = v(t) + dt * a(t) // we know a(t) from F=ma
v_next = v_now + dt * a; // variables v_next, v_now and a 
				       // are all of type Vector3

To find the position at each simulation timestep:
p(t+dt) = p(t) + dt * v(t) // we know v(t)
p_next = p_now + dt * v_now; // variables p_next, p_now and v_now 
				       	  // are all of type Vector3

Remember to save away v_next and p_next for the next step through the simulation:
v_now = v_next;
p_now = p_next;


#### Problem with Euler method
Big time steps causes big integration errors for non-linear motion!
You know this has happened because your particle system goes out of control!
Use small time steps- but note that small time steps chew up a lot of CPU cycles.

You do not necessarily have to DRAW every time step. Compute 10 time steps and then draw the result once!

There are better solutions:
- Verlet
- Adaptive Step Sizes
- Runge Kutta Method

TODO: Verlet

### Forces

Remember your particles are accelerating due to some Force that acts on it.
Gravity:
- 𝐹 = 𝑚𝑔 where g is the acceleration due to gravity:
``` java
  - a.x = 0;  a.y = 9.8 ms^-2;  a.z = 0;
```
- Use this to compute F and add this to the forceAccumulator parameter.

Viscous Drag:
Like particle moving thru water
- F = -kd * V
- Kd is coefficient of drag: basically it acts in the opposite direction of the Velocity of your particle.
Again apply the F by adding it to the forceAccumulator.
Damped Spring:
See next slide



## Resources
List of open source physics engines
https://www.tapirgames.com/blog/open-source-physics-engines

## Stretch Assignments
Complete one of the tutorials below.

Unity Particle System Waterfall Tutorial
https://www.youtube.com/watch?v=XhSp8nFLUi4


Particle System Tutorial (featuring flames)
https://www.raywenderlich.com/138-introduction-to-unity-particle-systems 
Starter project
https://koenig-media.raywenderlich.com/uploads/2017/11/ParticleSystemsStarterProjectV2-1.zip