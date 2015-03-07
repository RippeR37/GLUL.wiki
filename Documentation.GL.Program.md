# Program

### Description
**Program** - wrapper for OpenGL [program objects](https://www.opengl.org/wiki/GLSL_Object) - linked [shaders](Documentation.GL.Shader).


### API
* `Program() (constructor)`  
Creates uninitialized program object.  
  
* `Program(const std::string& vsPath, const std::string& fsPath) (constructor)`  
Creates program object and loads two shaders (_vertex_ and _fragment_) from files with given paths.  Then links these two shaders and thus initializes program instance.  
_vsPath_ - path to file with _vertex shader_ code.  
_fsPath_ - path to file with _fragment shader_ code.  

* `Program(const Shader& vertexShader, const Shader& fragmentShader) (constructor)`  
Creates initialized program object using two given shaders.  

* `Program(Program&& program) (move constructor)`  
Moves _program_ to new instance.  

* `~Program() (destructor)`
Destroys program object and release any allocated memory. This does not destroys shaders used to create it which still exists in code (they are still valid until [Shader](Documentation.GL.Shader) objects will be destryoed.  

* `Program& operator=(Program&& program)`  
Performs _move assignment_ operation.  

* `Uniform& operator[](const std::string& uniformName)`  
Returns [Uniform](Documentation.GL.Uniform) object binded to this program. All uniforms that exists in shaders code are automatically mapped during `load()` operation. If user requests not-existing uniform, returned uniform value will have invalid id set (`0`) and thus using it wll not make any changes.  

* `const Uniform& operator[](const std::string& uniformName) const`  
As above.  

* `void create()`  
Creates OpenGL resources for program object. If any resources are already created, then they are destroyed and new resources are created over them.  
If no resources are yet created, this method is executed by:
    * `load(...)` method
    * `getID()` method

* `void destroy()`  
Releases any allocated memory and resources for this object.  

* `void load(const Shader& vertexShader, const Shader& fragmentShader)`  
Loads program object using two shaders linking them together. This does not change in any way used shaders - they are still valid and can be used to create other programs.  After linking, all uniforms in shaders code are mapped.  
**If OpenGL resources are not yet created, `create()` method is executed.**  

* `void use() const`  
Performs `glUseProgram(...)` operation on this object.  
If _this_ program is not yet loaded (_linked_), then information is logged with [Logger](Documentation.Logger).  

* `void unbind() const`  
Unbinds this program object.  


Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
* Program automatically maps all uniforms that exists in all shaders used to create program. Supported expressions for parser are:  
    * `uniform type name;` where _type_ is any _GLSL_ type, and _name_ is used to query for uniform
    * `uniform type name[x];` - array declarations
* Unsupported expressions for uniform parser are in e.x:
    * `uniform type name1, name2, ...;` - many declarations at once
    * any other not mentioned earlier

