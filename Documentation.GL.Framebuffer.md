# Framebuffer

### Description
**Framebuffer** - wrapper for OpenGL [framebuffer objects](https://www.opengl.org/wiki/Framebuffer_Object) (FBOs).


### Data types
* `enum class Status { ... }`  
Represents possible status values for framebuffer object.  
* `enum class AttachmentType`  
Represents possible attachment types.  


### API
* `Framebuffer() (constructor)`  
Creates uninitialized Framebuffer instance.  

* `Framebuffer(Framebuffer&& framebuffer) (move constructor)`  
Moves _framebuffer_ into new instance leaving old one uninitialized.  

* `~Framebuffer() (destructor)`  
Destroys framebuffer object and releases any allocated memory.  

* `Framebuffer& operator=(Framebuffer&& framebuffer)`  
Swaps parameters between _this_ and _framebuffer_.  

* `void create()`  
Creates OpenGL resource. If any resources was already allocated, it clears them and creates new uninitialized.  

* `void destroy()`  
Destroys any allocated OpenGL resources.  

* `void bind() const`  
Binds framebuffer object.  

* `void unbind() const`  
Unbinds framebuffer object (by binding default window's framebuffer).  

* `void bindDefault() const`  
Binds window's default framebuffer.  

* `void attachTexture(const Texture& texture, AttachmentType attachment, GLint colorAttachmentNum = 0, GLint mipmapLevel = 0)`  
Performs `glFramebufferTexture2D(...)` operation on given _texture_ (attaches texture to framebuffer).  
If `attachment == AttachmentType::Color` then `colorAttachmentNum` specifies which color attachment index is used. Otherwise `colorAttachmentNum` is ignored.  

* `bool isComplete() const`  
Returns `true` if framebuffer is _complete_, `false` otherwise.  
**This functions check for completness only after changes in framebuffer and thus is better to execute becouse it doesn't always _ask_ OpenGL, but stores last result if possible, thus peforming much efficient.**  

* `Framebuffer::Status getStatus() const`  
Returns status of framebuffer.  
**This functions always _asks_ OpenGL for framebuffer status and becouse of that it peforms much less efficient. It's recommended to use `isComplete()` method when you can, and _this_ method only when you must.**  


### Notes  
* Support for _Renderbuffer objects_ are not yet implemented.