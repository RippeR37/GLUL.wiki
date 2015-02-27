# Clock

### Description
**Clock** is object that can measure time between two points in application lifetime.


### API
* `Clock() (constructor)`  
Creates initialized clock. Clock's start time is set to moment of construction. 

* `double reset()`  
Resets clock's start time to this moment and returns time elapsed from last reset (or creation of clock) to this moment.  

* `double getElapsedTime()`  
Returns time elapsed from last reset (or creation of clock object) to this moment.

* `static double now()`  
Return current time (in seconds) from creation of application.  

### Notes  
* Clock class uses internally _GLFW_ time functions.
* Since clock class uses _GLFW_ and _GLFW_ is initialized during window creation, at this time Clock objects can be used only after opening window. If you do not plan on opening window, you should use `static void initializeGLFW()` method to initialize GLFW before creation and usage of Clock objects.