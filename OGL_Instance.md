# Short overview
The instance is the main wrapper around the OpenGL context. It manages the creation of the OpenGL instance. Important is also, that an OpenGL context can't exist without an window, so the actual context is only created once a window is created and it automatically registers to the context. The first window creation for each instance will create the OpenGL context. 

It is also important to mention that every object of this library that is created, besides the actual instance, will automatically hand its ownership to the instance that is currently bound. So make sure to set the correct instance when creating an object. 

# How to use instances
An instance is the first thing that is needed to work with this library. For more information about the creation, see the section for the [constructor](#constructor). After creation, you can bind instances. If you work with only one instance, this is not strictly necessary because the instance is automatically bound after creation. the instance is also what manages if VSync (synchronization with the vertical swap interval of the monitor) is enabled. So interacting with the instance is something that is not done often. It is just necessary that one exists until you are done with using the library. Because if the instance is destroyed, it will destroy all objects belonging to it automatically. This is done to make memory management easier, because you just need to make sure to delete one object. 
# Function overview
The following section is a full overview over all functions belonging to this class including a full parameter description and what exactly that function dose. 
## api functions
Following are all functions that are meant to be used by the programmer interfacing with the library. This class is the only class that has some functions that are hidden when using the default include way and only are exposed when accessing the library with background access. For more information about these functions, see [this](#back-end-functions) chapter. 
### Constructor
The first function you are forced to interact with is the constructor of the instance. The parameter has two parameter fields. 
|Parameter Name|Type|Default|Usage|
|:-|:-|:-|:-|
|version|float|4.5|This parameter specifies the OpenGL version for the context to create|
|profile|[OGL_ProfileType](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#ogl_profiletype)|OGL_PROFILE_COMPATIBLE|This specifies what type of OpenGL context to create|

The constructor first checks if it is the first instance ever created. If it is, it initializes SDL2 and SDL2-image and sets the correct OpenGL context version specification. In every case, it will store a raw pointer to this instance in the behind-the-scenes variable [oglAllInstances](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#oglallinstances). 
### Destructor
The destructor is automatically called if the instance is manually deleted or if it runs out of scope. This has the job of cleaning up and freeing the memory allocated for it. The first thing it dose, is to delete all objects of the library that belong to the instance. After that, all windows belonging to this instance are deleted. Next, it looks up its own index in the array of all instances and deletes it. If it fails to find itself, it will throw a runtime error. Second to last, it checks if it is the current instance and if it is the case, it sets the current instance to NULL. At the end it checks if no instances remain. If this is the case, it closes SDL2. 
### makeCurrent
The makeCurrent function is used to make a selected instance the currently active one. First, it sets the variable [oglCurrentInstance](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#oglcurrentinstance), which keeps track of the current instance, to a raw pointer to this instance. If a window is bound to this instance, it will bind the first window ever bound and the own OpenGL context as the current window and context that is being handled. If no window exists, a runtime error will be thrown. 
### isCurrent
This function can be used to check if the selected instance is the current instance. This is simply done by comparing the raw pointer of the instance with the raw pointer to the current active instance. 
### setVSync
|Parameter Name|Type|Default|Usage|
|:-|:-|:-|:-|
|useVsync|bool|No default|This selects weather to use VSync or not|

This function is used to enable or disable VSync. If true is inputted, VSync will be enabled. This has the effect of synchronizing the window's refresh rate with the monitors vertical refresh rate. If VSync is disable, the window will not wait for anything to refresh. 
### usingVSync
This function can be used to get if VSync is enabled. If VSync is enabled, true will be returned, otherwise false. 
## back-end functions
The functions listed here are not meant to be used by the programmer interfacing with the library. The functions are important for the internal working of the library. It is heavily discouraged to use these functions in code as this can easily lead to memory leaks. They are listed here for information and for the completeness of the function list. 
### registerWindow
|Parameter Name|Type|Default|Usage|
|:-|:-|:-|:-|
|window|[OGL_Window*](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#ogl_window)|No default|This is used to store the selected window. Null is not accepted and will lead to segmentation faults.|

First, the new window is stored in an internal stack of windows. It then is checked if an OpenGL context already exists. If not, a new context is created and stored. Then, the context is made current together with the new window. After that, GLEW is tantalized. After this point, all OpenGL-dependend classes can be used. If the installation fails, a runtime error is thrown. After that, VSync is disabled and the pointer to the current instance (now this instance) is set correctly. 
### removeWindow
|Parameter Name|Type|Default|Usage|
|:-|:-|:-|:-|
|window|[OGL_Window*](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#ogl_window)|No default|This pointer is used to identify the window to remove.|

This searches the window in all stored pointers. If the window is not found, the function will return without an error. If the window is found, it will be deleted from the internal stack, but the object will still exist itself. The ownership is given to whatever called this function. 
### registerBindable
|Parameter Name|Type|Default|Usage|
|:-|:-|:-|:-|
|bindable|[OGL_BindableBase*](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#ogl_bindablebase)|No default|This pointer is what is going to be stored. Nullpointers will lead to segmentation faults.|

This function simply stores the pointer it is inputted. 
### removeBindable
|Parameter Name|Type|Default|Usage|
|:-|:-|:-|:-|
|bindable|[OGL_BindableBase*](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#ogl_bindablebase)|No default|This is a pointer to the element that should be removed.|

The function searches the pointer in the internal list of bound objects. If the object is not found, the function will return without an error. If the object is found, it will be removed from the internal stack and ownership of the object is given to whatever called this function. 
### getContext
This simply returns the internal stored OpenGL context or NULL if no context exists. 
### handleEvent
|Parameter Name|Type|Default|Usage|
|:-|:-|:-|:-|
|event|[SDL_Event](https://wiki.libsdl.org/SDL2/SDL_Event)|No default|This is the event to parse to all windows|

This function is used to handle SDL2 events correctly. It loops over all windows the instance has bound and parses the events to them. If a window recognizes that an event was meant for it, it will store it and break from the loop. Then it returns weather the event was meant for one of the own windows. 
# Overview of private variables
Following is a full list of all private variables. These variables are marked as private, so they are hidden from classes that inherit from this class. This is done because the class is not meant as a base class. 
## windows
|Field|Information|Further description|
|:-|:-|:-|
|Type|std::vector<[OGL_Window*](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#ogl_window)>|A list of all bound windows|
|Default|Empty array|The default is an empty array. The size is 0.|
|Nullable|False|The pointers in the vector are not allowed to be NULL. If they are, segmentation faults are going to occur.|

This variable is used to track all windows bound to this instance. 
## bindables
|Field|Information|Further description|
|:-|:-|:-|
|Type|std::vector<[OGL_BindableBase*](https://github.com/DM8AT/ObjectGL/wiki/Table-of-Contents#ogl_bindablebase)>|A list of all bound objects that are able to bind to instances|
|Default|Empty array|The default is an empty array. The size is 0.|
|Nullable|False|The pointers in the vector are not allowed to be NULL. If they are, segmentation faults are going to occur.|

This variable is used to keep track of all bound objects for this instance. 
## context
|Field|Information|Further description|
|:-|:-|:-|
|Type|[SDL_GLContext](https://wiki.libsdl.org/SDL2/SDL_GLContext)|The actual OpenGL context or NULL if none exists|
|Default|NULL|By default, this is a nullpointer|
|Nullable|True|This variable is allowed to be NULL.|

This variable is used to store the OpenGL context so it can be re-bound if it is unbound and it can properly be deleted. 
## vsync
|Field|Information|Further description|
|:-|:-|:-|
|Type|bool|Is VSync enabled or disabled?|
|Default|false|By default, VSync is disabled.|
|Nullable|False|This variable can not be the Nullpointer, because it is a boolean type.|

This variable stores if VSync is enabled or disabled to give this information to the user if it is requested. 