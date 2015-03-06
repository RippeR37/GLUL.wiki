# Buffer

### Description
**Buffer** - wrapper for OpenGL [buffer objects](https://www.opengl.org/wiki/Buffer_Object).


### Data types
* `enum class Usage`  
Represents usage pattern for buffer object.  
* `enum class Target`  
Represents target to which buffer object can be bound.


### API
* `Buffer() (constructor)`  
Creates uninitialized object.  

* `Buffer(Target target, Usage usage) (constructor)`  
Creates uninitialized object with specified usage pattern and target.

* `Buffer(Buffer&& buffer) (move constructor)`  
Since buffers cannot be copied (performance issues), _move constructor_ exist to allow transfer of buffer in other places.  

* `~Buffer() (destructor)`  
Destroys buffer object. If any memory was alloceted from OpenGL, it will be released.  

* `Buffer& operator=(Buffer&& buffer) (move-assignment)`  
Like _move constructor_, moves one buffer to another. Old one now have data representing old thata of new buffer object. This in fact performs swap between two buffer objects.  

* `void create()`  
Creates OpenGL resource (_buffer name_). If name was already created, than old one is destroyed and new is created after. This function is used by other functions if resources wasn't yet created:
    * `bind()` (through `getID()`)
    * `getID()`

* `void destroy()`  
If any OpenGL resources was created, then it deletes them freeing memory. After use of this function, buffer object has to `create()` next resources if it wants to be used again.  

* `void bind() const`  
Binds buffer object to specified earlier target. This function creates OpenGL resources buffer object is not yet initialized.  

* `void bind(Target target)`  
Sets buffer object's target and performs `bind()` operation.  

* `void unbind() const`  
Performs _unbind_ operation for buffer. This is done by _binding_ to buffer's target buffer with name `0`, which represents default/null buffer.  

* `void resize()`  
Resizes allocated from OpenGL resources memory to given size. All data currently held by buffer object is lost.  

* `void setData(...)`  
Sets buffer's data to that given by parameters. This functions has many overloads with different types. It also supports native C++ `std::vector` containers. It performs `glBufferData(...)` operation so old data is lost.

* `void setSubData(...)`  
Sets part of buffer's data to values given by parameters. It performs `glBufferSubData(...)` operation. Old data is preserved if not overwritten. This doesn't allow you to make buffer storage any bigger.  

Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  


### Related modules  
* [PixelBuffer](Documentation.GL.PixelBuffer)  
* [VertexBuffer](Documentation.GL.VertexBuffer)  
  
### Notes  
* It is necessary to use `create()` method before using other functionality of this module. Object is `create()`-ed automatically in first use of `getID()` or `bind()` methods.  
* Mapping functionality is not yet implemented.  
* There are more-detailed implementations for specific targets, like:
    * [Pixel Buffer Object wrapper](Documentation.GL.PixelBuffer)
    * [Vertex Buffer Object wrapper](Documentation.GL.VertexBuffer)  