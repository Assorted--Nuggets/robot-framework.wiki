# Introduction
All objects that can load in controllers and be controlled by them implement the `Controllable` interface. 
Note that implementing `Controllable` directly requires manually creating a `Selector` to store the usable Controllers and manually overriding the `getControllerSelector()` method.
Extending `ControllableBase` will automatically override this method, but will also give your Controllable object additional
capabilities, such as the ability to be bound to a Subsystem, and the ability to create a `SubsystemWatchdog` to monitor 
your controllable object.

# Theory of Operation
Your implementation of ControllableBase/Controllable will be where you declare and initialize actuators/sensors that you
would normally declare in the `Subsystem` class. These sensors and actuators may then be accessed by the Controllable's
respective `Controller`(s). It is important to remember that Controllables do not control their components directly.
Instead, when a `ControlSignal` is passed into a `Controllable`, via `set`, the signal is routed through the selected
`Controller` through a mirroring `set` method, which then directly controls the targets components using the input
`ControlSignal`. 

# The Process
Switching control modes and passing signals in generally follows this process:
1. Call `loadController("foo")` on the target
2. `reset()` is called on the Controller that currently has control over the target
3. `init()` is called on the Controller being loaded in
4. Incoming ControlSignals are now rerouted through the selected Controller

# Implementation
When creating a Controllable, you define the Controllable object itself, a ControlSignal to be used as a protocol of communication between the Controllable and the Controller, and a set of Controllers. 