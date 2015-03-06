# PixelBuffer

### Description
**PixelBuffer** - wrapper for [Pixel Buffer Objects](https://www.opengl.org/wiki/Pixel_Buffer_Object) (PBO). This module inherits after [Buffer](Documentation.GL.Buffer) module and extends it functionality with pixel read/write functionality.


### Data types
* `enum class OperationType { Pack, Unpack }`  
Specifies wheter buffer is used to read or write data.  

* `enum class DataFormat { ... }`  
Specifies format of data stored in buffer.  

* `enum class DataType { ... }`  
Specifies type of data stored in buffer.  

* `enum class TextureTarget { ... }`  
Specifies target for texture bindng.  


### API
* `PixelBuffer() (constructor)`  
Creates uninitialized PBO with operation type set to _packing_.  

* `PixelBuffer(OperationType operation, Usage usage) (constructor)`  
Creates uninitialized PBO with operation type set to _operation_ and usage set to _usage_.  

* `PixelBuffer(PixelBuffer&& pbo) (move constructor)`  
Moves buffer from one variable to another, leaving old one uninitialized.  

* `~PixelBuffer() (destructor)`  
Destroys PBO object freein any allocated memory.  

* `PixelBuffer& operator=(PixelBuffer&& pbo) (move asignment)`  
Moves _pbo_ to _this_ and _this_ to _pbo_ (performs swapping).  

* `void bind() const`  
Binds PBO to proper target (according to _operation type_ value).  

* `void bind(OperationType operation)`  
Sets operation type to _operation_ and performs `bind()`-ing.  

* `void getPixels(GLint x, GLint y, GLint width, GLint height, DataFormat format, DataType type, GLvoid* data)`  
Wrapper for `glReadPixels(...)` function.  

* `void getTexImage(TextureTarget target, GLint level, DataFormat format, DataType type, GLvoid* image)`  
Wrapper for `glGetTexImage(...)` function.  

* `void getCompressedTexImage(TextureTarget target, GLint level, GLvoid* image)`  
Wrapper for `glGetCompressedTexImage(...)` function.  

* `void setTexImage1D(GLint level, InternalFormat internalFormat, GLsizei width, GLint border, DataFormat format, DataType type, const GLvoid* data)`  
Wrapper for `glTexImage1D(...)` function.  

* void setTexImage2D(GLint level, InternalFormat internalFormat, GLsizei width, GLsizei height, GLint border, DataFormat format, DataType type, const GLvoid* data)`  
Wrapper for `glTexImage2D(...)` function.  

* void setTexImage3D(GLint level, InternalFormat internalFormat, GLsizei width, GLsizei height, GLsizei depth, GLint border, DataFormat format, DataType type, const GLvoid* data)`  
Wrapper for `glTexImage3D(...)` function.  
  
> **This module inherits functionality from [Buffer](Documentation.GL.Buffer) module.**  
  
Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
* This class is effectively [Buffer](Documentation.GL.Buffer) module with truncated _Target_ and couple additional method specific to this type of OpenGL buffers.