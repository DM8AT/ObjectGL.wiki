# Short overview
The instance is the main wrapper around the OpenGL context. It manages the creation of the OpenGL instance. Important is also, that an OpenGL context can't exist without an window, so the actual context is only created once a window is created and it automatically registers to the context. The first window creation for each instance will create the OpenGL context. 

It is also important to mention that every object of this library that is created, besides the actual instance, will automatically hand its ownership to the instance that is currently bound. So make sure to set the correct instance when creating an object. 

# How to use instances
An instance is the first thing that is needed to work with this library. For more information about the creation, see the section for the [constructor](#constructor). 
# Function overview
## api functions
### Constructor
### Destructor
### makeCurrent
### isCurrent
### handleEvent
### setVSync
## back-end functions
### registerWindow
### removeWindow
### registerBindable
### removeBindable
## removeWindow
# Overview of private variables
## windows
## bindables
## context
## vsync