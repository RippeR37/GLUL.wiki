# VertexBuffer

### Description
**VertexBuffer** - wrapper for [Vertex Buffer Objects](https://www.opengl.org/wiki/Vertex_Specification#Vertex_Buffer_Object) (VBO). This module inherits after [Buffer](Documentation.GL.Buffer) module and extends it functionality with vertex attributes and specific functionality.  


### Data types
* `class Data { ... }`  
Represents (in one of possible ways) data to be assigned to VBO. It consists of:
    * `GLvoid* data` - pointer to data
    * `GLsizeiptr size` - size of data under `data` pointer
    * `std::list<VertexAttrib> pointers` - list of [vertex attribute pointers](Documentation.GL.VertexAttrib)


### API

* `VertexBuffer() (constructor)`  
Creates uninitialized buffer with already set _target_ parameter.  

* `VertexBuffer(Usage usage) (constructor)`  
Creates uninitialized buffer with already set _target_ and _usage_ parameter.  

* `VertexBuffer(VertexBuffer&& vbo) (move constructor)`  
Moves old vector with new one by swapping parameters.  

* `~VertexBuffer() (destructor)`  
Destroys VBO and release any allocated memory.  

* `VertexBuffer& operator=(VertexBuffer&& vbo)`  
Assigns _vbo_ to _this_ by swapping parameters.  

* `void bind() const`  
Binds VBO to proper target.  

* `void setData(const Data& data)`  
Sets data from given parameter (pointer to data, size, list of attributes).  
  
  
> **This module inherits functionality from [Buffer](Documentation.GL.Buffer) module.**
  
  
Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
* This class is effectively [Buffer](Documentation.GL.Buffer) module with truncated Target and couple additional method specific to this type of OpenGL buffers. It also has special functionality for vertex attributes and becouse of that, it is recommended to use this module as VBO's wrapper.