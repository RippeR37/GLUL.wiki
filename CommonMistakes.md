# Common mistakes

This article presents most common mistakes of users of this library.

### Main
* Creation of OpenGL context before using any of OpenGL functionality
    * Result: crash (mostly on initialization/startup)
    * Cause: OpenGL context is not created default. To use library's resources, you have to create [Window](Documentation.Window) object and use it's `create()` method, which will initialize internally used libraries (_GLFW_, _GLEW_).

* Initialization of libraries before using library's modules
    * Result: mostly crash
    * Cause: Some of library's modules (like ones system-dependant) use internally _GLFW_ library. Before using them, you have to initialize this library. You can do that by creating window (check above) or use `Window::initializeGLFW()` static method.



### OpenGL related
* No auto-binding (yet)
    * Result: Incorrect work of program
    * Cause: Not binding buffers/textures/program/etc. before usage. Fow now, library does not _bind_ it's object before usage of it not to slow down whole program, so user has to ensure that proper object are _binded_/_used_. This feature may be implemented in future, but it's not implemented yet.