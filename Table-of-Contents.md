# What is contained within the library
Here you have a clear overview of what content is in this library. The content is structured in the way, the library structures content and all the elements link to they're respective explanations. Here is just a short overview of what the purpose of the element is. 
## Public and private separation
The library contains of two parts. The first part is the part, which is meant to be used by the developer working with the library. This is called the [public part](#public) or, in more common therms, it is the [api](#public) (application programming interface). 

The second part of the library is the [private part](#private) or the [behind-the-scenes](#private) part. This part is the back bone of the library and manages the state machine to translate the [OpenGL](https://www.opengl.org/) state machine to the class structure seen in the [public part](#public). Without this translation layer, the library would not know stuff like which instance is bound, from where to bind the own instance, or even if an instance was even created. 

# Public
The public layer is the layer that is used by the end-user. It should be simple to understand and the naming should follow strict guidelines. It also should not stray too far away from the [OpenGL](https://www.opengl.org/) naming conventions. Here is a full list of all features meant to be used by the end-user. 
## Libraries
Here are all the libraries the end-user can work with to interface with the library. A short explanation about the library and its purpose in this library are also given. 
### OpenGL
[OpenGL](https://www.opengl.org/) is an old industry-standard library for the development of high-end graphics applications. For more information, please check out [this website](https://www.opengl.org/). This library wraps around the OpenGL objects, so interfacing with OpenGL is still necessary. An example would be to draw an object: This library offers no interface besides the default OpenGL one to draw objects. This is done to keep the amount of draw-calls in the hands of the developer using the library. 
### GLEW
[GLEW](https://glew.sourceforge.net/) is a library that makes it easy to call OpenGL commands. It is also used to determine which OpenGL-extensions are present at runtime. 
### SDL2
[SDL2](https://www.libsdl.org/) is a simple, cross-platform library to work with windows. In this library, the OpenGL-compatable part of the library is used, so the rest of the library is (mostly) ignored. The only none-OpenGL part that is used is the sub-library called [SDL2-image](https://www.libsdl.org/projects/old/SDL_image/docs/index.html). This is a library that uses SDL2 to load image files. The end-user can access SDL2 functions only when requesting back-end access to the library. 
### STDLib
This library uses a few functionalities of the C++ 17 standard library to make a lot of the intern structure simpler. Here is a list of all dependencies to the standard library. 
#### vector
A vector is, in contrast to the mathematical type, a resizable array of any type. Intern it is used to structure resizable amounts of data inside of classes and to keep track of all created instances in the private scope (more about that [here](#oglAllInstances)). 
#### memory
Memory is used to access the size-specific integers. Size-specific integer types are great, because the size is independent from the operating system and the processors architecture. As example, a default integer in C++ can on old hard- and software be 16 bit (2 byte) of size, but with an int32_t the size is guaranteed to be 32 bit (4 byte) of size. This increases the amount of compatibility, especially with old hardware. 
#### string
Strings are just a string implementation in C++. The default char arrays can't be easily resized, the size can not be easily determent and the joining of two strings is a bit more complicated. This just makes the development easier and more readable. 
## Classes
Here is a full list of all classes and a short overview of their purpose in the library. If they wrap around an OpenGL object, a link to the Khronos wiki of the object is also given. 
### OGL_Instance
This class contains a single instance, or context, of OpenGL. Each instance has their own objects and objects can not be shared between contexts. A single context can draw to multiple windows. In that case, the same objects can be accessed from all windows. There must be at least one instance before any OpenGL-dependend class can be created. 

The full information about the instance class can be found [here](https://github.com/DM8AT/ObjectGL/wiki/OGL_Instance).
### OGL_BindableBase
This class is more likely to be used behind-the-scenes. It is used to register objects to the instance, which gives the full memory ownership to the currently bound instance. More information can be found [here](#ogl_bindablebase-1)
### OGL_Window
This class manages windows making it possible for ObjectGL to work with multiple windows bound to the same context. There must be at least one window created before any OpenGL-dependend class can be created. 
### OGL_VertexBuffer
This class is a wrapper around the [vertex buffer objects](https://www.khronos.org/opengl/wiki/Vertex_Specification#Vertex_Buffer_Object) found in OpenGL. It manages the creation and destruction, the data transfer as well as the binding and unbinding of the objects. 
### OGL_VertexAttributes
This class is a wrapper around the [vertex array objects](https://www.khronos.org/opengl/wiki/Vertex_Specification#Vertex_Array_Object) found in OpenGL.  It manages the creation and destruction, the data transfer as well as the binding and unbinding of the objects. 
### OGL_IndexBuffer
This class is a wrapper around the [index array objects](https://www.khronos.org/opengl/wiki/Vertex_Specification#Index_buffers) or also known as element array buffers found in OpenGL.  It manages the creation and destruction, the data transfer as well as the binding and unbinding of the objects. 
### OGL_UniformInfo
This class manages information about a single inform for a shader. The use of this is for simple data transfer from the CPU to the GPU. For larger amounts of data please use the [uniform buffers](#ogl_uniformbuffer) or the [shader storage buffers](#ogl_shaderstoragebuffer), because they are designed for large data amounts. 
### OGL_Shader
A shader is a program that can be executed on the GPU. Shaders play an important role in OpenGL and without them it is nearly impossible to draw anything using the modern OpenGL rendering pipeline. Shaders can transfer data pretty directly using uniforms, but are not designed to transfer data. 
### OGL_UniformBuffer
This class is a wrapper around the [uniform buffer objects](https://www.khronos.org/opengl/wiki/Uniform_Buffer_Object) found in OpenGL. It manages the creation and destruction, the data transfer as well as the binding and unbinding of the objects. 
### OGL_ShaderStorageBuffer
This class is a wrapper around the [shader storage buffer objects](https://www.khronos.org/opengl/wiki/Shader_Storage_Buffer_Object) found in OpenGL. It manages the creation and destruction, the data transfer as well as the binding and unbinding of the objects. 
### OGL_Texture
This class is a wrapper around the [texture objects](https://www.khronos.org/opengl/wiki/Texture) found in OpenGL. It manages the creation and destruction, the data transfer as well as the binding and unbinding of the objects. 
### OGL_Framebuffer
A [framebuffer](https://www.khronos.org/opengl/wiki/Framebuffer_Object) is a structure in which can be drawn into. A framebuffer has a list of attachments of textures. To get back to the window's default framebuffer, simply unbind any framebuffer. 
## Structures
ObjectGL has a few structures that are used to define data in some way to be read back later. They are mostly used to package information into convenient data formats so the main class can easily read from them. 
### OGL_VertexAttribute
The vertex attribute is a structure that manages the information about a single vertex attribute for the [vertex attribute object](#ogl_vertexattributes), like its size, type and if it should be normalized. 
### OGL_FramebufferAttachment
A framebuffer attachment manages which texture to attach where to the [framebuffer](#ogl_framebuffer) and as what type of attachment to attach it. 
## Functions
ObjectGL has a short list of functions to get information about the general library state as well as to update the library from a central point. 
### oglHandleAllEvents
This function should be called once every tick. It gets all events from SDL2 and parses them to their respective window. 
### oglGetCurrentInstance
This function returns a pointer to the current bound instance or a nullpointer if no instance is bound. 
### oglCreateUniformInfo
This function template is a wrapper around the creation of a uniform info object to put the information of an uniform info into a single line to make it convenient to be used in an array. 
## Enums
Enums are used inside of the library to determine things which else where left too unclear or could have multiple meanings as well as to differentiate all possible OpenGL types without having to care about the actual OpenGL names. 
### OGL_ProfileType
This enum is used during context creation to select the type of OpenGL context to use. 
|Values|Meanings|
|:-|:-|
|OGL_PROFILE_CORE|Creates a context on non-mobile platforms with the core functionality of OpenGL. This might not work on mobile devices.|
|OGL_PROFILE_ES|Creates a context optimized for mobile devices. This might not work on computer or consoles.|
|OGL_PROFILE_COMPATIBLE|Creates an compatible context of OpenGL. This version is meant to work everywhere and is the default.|
### OGL_Type
This specifies the type for some hard-coded types in the library. There might be more types in development versions as there are listed here, but these types are guaranteed to work. There is no global default. 
|Values|Meanings|
|:-|:-|
|OGL_TYPE_FLOAT|A type for 32-bit (4 byte) floating point numbers.|
|OGL_TYPE_INT|A 32-bit (4 byte) signed integer value using two's complement.|
|OGL_TYPE_UINT|A 32-bit (4 byte) unsigned integer value.|
### OGL_ShaderInput
This specifies as what to interpret the inputs given to shader creation. 
|Values|Meanings|
|:-|:-|
|OGL_SHADER_INPUT_FILE|Specifies the inputs to be file paths to shader files. The validity of the paths is checked internally. If a default is given, this is the default|
|OGL_SHADER_INPUT_SOURCE_GLSL|Specifies the input to be raw GLSL source code.
### OGL_TextureType
This specifies what type of texture to create if the type is not given by the context of the creation function. This is used to internally determine the type. 
|Values|Meanings|
|:-|:-|
|OGL_TEXTURE_2D|A simple 2D texture. It is what is used most of the times, but no default exists.|
|OGL_TEXTURE_ARRAY_2D|An array of 2D textures. All the textures must have the same size. Mipmapping is disabled.|
|OGL_TEXTURE_CUBEMAP|A texture consisting of 6 2D textures. This is mostly used for skyboxes or environment maps.|
### OGL_FramebufferAttachmentType
This specifies as what to use the texture in an attachment to an framebuffer. Please check the [Khronos group article](https://www.khronos.org/opengl/wiki/Framebuffer_Object#Attaching_Images) for more information. 
|Values|Meanings|
|:-|:-|
|OGL_COLOR_ATTACHMENT|A simple texture consisting of colors to be drawn into by the fragment shader.|
|OGL_DEPTH_ATTACHMENT|A texture to store the depth of objects in clip-space.|
|OGL_STENCIL_ATTACHMENT|A texture to store some data for binary masking.|
|OGL_DEPTH_STENCIL_ATTACHMENT|A combination of the depth and stencil attachment to combine more data into one and save GPU memory|

# Private
Here is a full list of all the content meant to be used behind the scenes of the main api given to the programmer. 
## Classes
Here is a list of all classes that are supposed to be used behind the scenes. The classes are supposed to, but not strictly bound to, work behind the scenes. If it fits your program, you can use the classes without any further complications if not stated otherwise. 
### OGL_BindableBase
This class is a base class, which is meant to be inherited from by all classes that want to be bound to an instance to give the instance full ownership of the lifetime of the object. This class is also available when using only the front-end of the library. 
## Functions
Here is a list that contains information about all functions that are only available when using the library with access to the back end. 
### OGL_Instance
The instance class contains a few functions that are only available with back end access. The full list can be found in [this](https://github.com/DM8AT/ObjectGL/wiki/OGL_Instance#back-end-functions) section of the specification of the instance class. 
## Variables
The most used feature in the back end are the external variables, which are used to store the state and share data between all instances and all class instances of the library. 
### oglCurrentInstance
This variable stores a pointer to the currently bound instance or NULL, if no instance exists. 
|Field   |Information  |Further description                        |
|:-------|:------------|:------------------------------------------|
|Type    |OGL_Instance*|A pointer to an instance                   |
|Default |NULL         |The default is a nullpointer               |
|Nullable|true         |The variable is allowed to be a nullpointer|
### oglCurrentWindow
This variable stores a pointer to the currently bound window or NULL, if no window exists. 
|Field   |Information|Further description                        |
|:-------|:----------|:------------------------------------------|
|Type    |OGL_Window*|A pointer to an OpenGL window              |
|Default |NULL       |The default is a nullpointer               |
|Nullable|true       |The variable is allowed to be a nullpointer|
### oglAllInstances
This variable stores a vector with pointers to all created instances. If no instance exists, it is an empty array. In that case, the size of the vector is 0. 
|Field   |Information               |Further description                            |
|:-------|:-------------------------|:----------------------------------------------|
|Type    |std::vector<OGL_Instance*>|A std::vector of pointers to instances         |
|Default |Empty Array               |The default is an empty array                  |
|Nullable|false                     |The variable is not allowed to be a nullpointer|