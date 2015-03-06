# Context

### Description
**Context** is module that keeps track after OpenGL machine state changes to it's context and allows user to change it's values. Library provides global `DefaultContext` instance and global reference named `Current` (default initialized to refer to `DefaultContext`). Additionaly each [Window](Documentation.Window) object posses it's own Context instance which is bind to `Current` global reference after using it's `create()` method.


### Data types
* `enum class BufferMask { ... }`  
Represents available buffer masks used i.e. to clear currently binded framebuffer.  


### Global variables
* `Context DefaultContext`  
Represents default instance of this class. Usally overwritten by context of created [window](Documentation.Window).  
* `Context& Current`  
Reference to currently used context. For now serves only to have easier acces to currently binded context.  


### API
* `Context() (constructor)`  
Creates inactive and uninitialized Context instance.  

* `void makeActive(Util::Window* window)`  
Set's _this_ as active context. If _window_ is not _nullptr_, then it's binded to this context and _Viewport_ data are copied from Window to Context.  

* `void bindWindow(Util::Window* window)`  
Binds _window_. If it's not _nullptr_, window's data (i.e. viewport) are readed and copied to context instance.  

* `void logErrors(bool flag)`  
If _flag_ is _true_ and relevant OpenGL extensions are available, instructs OpenGL to log all errors and warnings to [Logger's](Documentation.Logger) [stream](Documentation.LoggerStream). It requires debug context flag to be set before creating window (see [here](http://www.glfw.org/docs/latest/window.html) for more details).

* `void logError(GLenum source, GLenum type, GLuint id, GLenum severity, GLsizei length, const GLchar* message, const void* userParam)`  
This function is responsible for logging OpenGL errors and warnings after using `logErrors(true)`. It should not be used by user unless you know what you are doing.  

* `void clearBuffers(Context::BufferMask type)`
Clears specified by _type_ buffers of currently binded framebuffer. Performs `glClear(...)` operation.  


Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
* For now, it's functionality is very limited. In the future this module will track most changes to state machine in OpenGL and will allow to check what is binded where currently and fix problem of rebinding same objects. It could also potentially help profile applications and suggest batching.