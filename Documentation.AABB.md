# AABB

### Description
**AABB** (Axis-aligned bounding box) - data structure that describes the minimal (in terms of size) bounding box that contains set of points.


### API
* `AABB() (constructor)`  
Creates uninitialized AABB.  

* `AABB(const glm::vec3& min, const glm::vec3& max)`  
Creates initialized AABB with bounds set to _min_ x _max_  

* `void clear()`  
Clears AABB structure and sets initialized flag to false.  

* `bool intersect(const AABB& box2)`  
Test wheter two boxes intersects.  
Returns _true_ if they intersect, _false_ otherwise.  

* `void render(const GL::Pipeline& pipeline) const`  
Renders box with given pipeline.    
_pipeline_ should have proper projection and view matrices.  

* `void updateBy(const glm::vec3& vertex)`  
Updates box with given vertex. If vertex is inside box, nothing happens. If vertex is outside, box bounds are change to fit in vertex.  
_vertex_ - box will be resized to contain this vertex.  

* `std::vector<glm::vec3> getLines(const AABB& box)`  
Returns vector which contains start and end point of all lines of box wireframe.  

Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
* AABB data structure does not yet support translations and rotations.  