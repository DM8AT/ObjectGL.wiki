# Short overview
This class is meant to be used as a base class and not instantiated on its own. On its own, the class has no accessible functions besides the constructor and destructor, so there is not much that can be done with it. 
# what the class is used for
The class is, as the name suggests, meant to be used as a base class that other classes can derive from. The class is one of the two classes that has the ability to directly register to an instance using [a hidden function](https://github.com/DM8AT/ObjectGL/wiki/OGL_Instance#registerbindable). All the classes that derive from this class automatically use the base class to bind to an instance once the constructor is called. That happens before the own constructor gets called, because the constructor for this class takes no arguments. 

The destructor is virtual, that means, it can be overridden. But instead of overriding the constructor, it is bedder to override the [onDestroy](#ondestroy) method. This is called once the destructor is called, but once the element is [removed from the instance](https://github.com/DM8AT/ObjectGL/wiki/OGL_Instance#removebindable). 
# Function overview
As already mentioned, there are not a lot of functions available in this class. This is to mitigate overhead because all derived classes would get functions that they would not need. 
## public functions
First, here are all the public functions. As already mentioned, there are only a constructor and destructor. 
### constructor
The constructor takes no parameters. 

The constructor has the job of getting the instance the bindable should bind to. First job is to check, if an instance is bound. If it is, the bound instance gets made current. If not, it is checked weather an instance exists. If an instance is bound, use the instance and store it. If no instance is bound, a runtime error is thrown. Lastly, the bindable calls the [registerBindable](https://github.com/DM8AT/ObjectGL/wiki/OGL_Instance#registerbindable) method of the bound instance. 
### destructor
The destructor first calls the [onDestroy](#ondestroy) method. This is meant to be overridden to handle the destruction for the derived class. After that, the [removeBindable](https://github.com/DM8AT/ObjectGL/wiki/OGL_Instance#removebindable) function of the instance gets called. Lastly, the instance pointer is set to NULL to prevent further access of the instance. 
## protected functions
This class has one protected function. The protected function is meant to be overridden so that the base class can interface with functions of the derived classes. 
### onDestroy
The virtual onDestroy method is meant as the destructor for all derived classes. It should be overridden because at the time the default constructor gets called, the instance pointer was set to NULL and the instance is no longer bound, so cleanup should be done before. 
# Overview of protected variables
As the name suggests, this is meant to be a base class other classes are derived from. So the variables here are supposed to be used by the derived classes shall not be completely hidden like private variables would be. 
## instance
|Field|Information|Further description|
|:--|:--|:--|
|Type|[OGL_Instance](https://github.com/DM8AT/ObjectGL/wiki/OGL_Instance)*|A pointer to the instance the bindable is bound to or NULL if none is bound|
|Default|NULL|The default value is a nullpointer.|
|Nullable|True|The variable is allowed to be NULL. NULL is treated as if no instance is bound.|

This variable is inherited to all derived classes. They can use it to find out which instance they belong to. 