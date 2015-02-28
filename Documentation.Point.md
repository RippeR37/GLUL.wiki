# Point

### Description
**Point** is a data structure representing point.


### API
* `Point() (constructor)`  
Creates point set to `(0, 0)`.

* `Point(const glm::vec2& point) (constructor)`  
Creates point set to given value.  

* `Point(const float x, const float y) (constructor)`  
Creates point set to given value.  

* `Point(const Point& point) (copy constructor)`  
Creates copy of given point.  

* `Point& operator=(const Point& point)`  
Assigns value of given point to itself.  

* `Point& operator=(const glm::vec2& point)`  
Assigns value of given point to itself.  

* `double distance(const Point& point) const`  
Returns distance to given point.  

* `double distance(const glm::vec2& point) const`  
Returns distance to given point.  

* `double distance(const Line& line) const`  
Returnes distance to given line.  


Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
* For now, library supports only 2D points. 3D support is planned for future.