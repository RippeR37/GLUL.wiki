# MatrixStack

### Description
**MatrixStack** - module that helps you performs operations on matrices on many levels. This allows you to emulate immediate mode's matrix transformations in core profile.


### API
* `MatrixStack() (constructor)`  
Creates empty matrix stack instance. As base it loads _identity matrix_.  

* `~MatrixStack() (destructor)`  
Destroys matrix stack along with all matrices on it.  

* `MatrixStack& operator*=(const glm::mat4& matrix)`  
Multiply top matrix with _matrix_.  

* `MatrixStack& operator+=(const glm::mat4& matrix)`  
Push _matrix_ on top of stack.  

* `MatrixStack& operator<<(const glm::mat4& matrix)`  
Sets top matrix to _matrix_ value.  

* `MatrixStack& operator>>(glm::mat4& matrix)`  
Pops top matrix and assigns it's value to _matrix_.  

* `MatrixStack& operator--()`  
Removes top matrix from stack without returing it's value.  

* `MatrixStack& operator++()`  
Creates copy of top matrix and pushes it on top.  

* `void clear()`  
Removes all matrices from stack and leaves only _identity matrix_ on it.  

* `void set()`  
Sets top matrix to _identity matrix_.  

* `void set(const glm::mat4& matrix)`  
Sets top matrix to _matrix_ value.  

* `void multiply(const glm::mat4& matrix)`  
Multiply top matrix with _matrix_.  

* `void pop()`  
Removes top matrix without returning it's value.  

* `void push()`  
Creates copy of top matrix and pushes it on top.  

* `void push(const glm::mat4& matrix)`  
Pushes _matrix_ on top of stack.  

* `void load(const glm::mat4& matrix)`  
Sets top matrix to _matrix_ value.  

* `void rotate(float angle, float x, float y, float z)`  
Performs rotation transformation aroung vector `(x, y, z)` by angle _angle_.  

* `void translate(float x, float y, float z)`  
Performs translation transformation with vector `(x, y, z)`.  

* `void scale(float x, float y, float z)`  
Performs scale transformation with vector `(x, y, z)`.

* `const glm::mat4& get() const`  
Returns top matrix from stack.  

### Notes  
