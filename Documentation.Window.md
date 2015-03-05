# Window

### Description
**Window** is module that wraps OS specific routines and allows user to create and manipulate window (also with OpenGL context).


### API
* `Window() (constructor)`  
Creates object that stores informations and allows to create window. Until use of `create()` method, window is not yet created.  
This constructor sets default window size to `640x480` and title to `Title`.

* `Window(unsigned int width, unsigned int height, const std::string& title)`  
Creates object that stores informations and allows to create window. Until use of `create()` method, window is not yet created!  
This constructor allows user to set size and title of soon-to-be-created window.  

* `Window( const glm::uvec2& size, const std::string& title)`  
Creates object that stores informations and allows to create window. Until use of `create()` method, window is not yet created!  
This constructor allows user to set size and title of soon-to-be-created window.  

* `~Window() (destructor)`  
This destructor closes window if it is opened and releases all resources tied to it.  

* `operator GLFWwindow*() (cast operator)`  
Cast _Window_ object to _GLFW_ handle used internally by library.  

* `bool create() throw(Util::Exception::FatalError)`  
Creates window and opens it (unless previous turned of by setting flags) using settings provided earlier (or default ones). First window creation initializes _GLFW_ and _GLEW_ libraries used internally. Binds OpenGL context to this window. Exception is thrown if _GLFW_ or _GLEW_ libraries were unable to be initialized.  
Returns wheter window was successfully created.  
This method logs it's usage in library's stream.  

* `void update()`  
Updates window status, swaps buffers and pools events. If window is marked as to be destroyed, special user-set callback is executed to clean up. This method also updates time of frame data and FPS counting data.  

* `void destroy()`  
Closes and destroyes window if they were opened (created).  
This method logs it's usage in library's stream.  

* `static void initializeGLFW()`  
Initializes internally used _GLFW_ library necessary for some module. It is imperative to use this method if you don't plan on creating window for your application and use rest of library modules.  

* `static void initializeGLEW()`  
Initializes internally used _GLEW_ library necessary for access to OpenGL API (and **GL** modules to work). Must be used after creation of window, becouse it requires OpenGL context to be opened! _(It is possible to create hidden OpenGL context)_  

* `void setHint(int option, int value)`  
Sets hint for windows that will be created. Must be used before using `create()` method. Read more [here](http://www.glfw.org/docs/latest/window.html#window_hints).  
  
  
Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  

### Destroy callback
Many application uses window's is-open flag as end-condition for their programs. For such users there is additional functionality added in form of user-set callback for window destruction event. This way, you can force application to clean up after itself or do something special once window is marked as to be destroyed. This is also the case in built-in [Application framework](Documentation.Framework.Application), where you have to signal exit from application by yourself (see framework example in source code).  
  
Usage:  
* `const bool shouldClose() const`  
Checks whether window is marked as it should close.  

* `void setDestroyCallback(const std::function<void()>& function)`  
Set's callback to function executed when window is marked to be closed.  
  

### FPS Counting  
Window allows you to count FPS value with specified time intervals. It also allows you to append FPS value to title of window after each time interval and/or execute specified by yourself callback at each time interval.


### Notes  
* **It is necessery to `create()` window before creating or using any of OpenGL functionality in program.** 
* ~~Since _GL_ modules use _RAII_ idiom, user has to create OpenGL context before creating any of _GL::\*_ objects.~~ 
* Since 2015.03.05 commit [253f94a](https://github.com/RippeR37/Utility-Library/commit/253f94aa132dd86d153ffafebf7bed66993a58a4) library uses _RAII_ differently. Resources are still freed when object is destryoed, but they are created at first use (`bind()`, `use()` etc.). Now you can freely create objects without using them prior to creation of OpenGL context.