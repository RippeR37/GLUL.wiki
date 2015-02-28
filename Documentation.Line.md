# Line

### Description
**Line** is data structure representing line segment with start and end.


### API
* `Line() (constructor)`  
Creates line segment with start point in `(0, 0)` and end point in `(1, 1)`.  

* `Line(const Point& start, const Point& end) (constructor)`  
Creates line segment with given start and end points.  

* `Line(const glm::vec2& start, const glm::vec2& end) (constructor)`  
Creates line segment with given start and end points.  

* `Line(const Line& line) (copy constructor)`  
Creates copy of given line segment.  

* `Line& operator=(const Line& line)`  
Assigns start and end points from one line to another.  

* `void setLine(const Line& line)`  
Sets start and end points to those of given line segment.  

* `void setLine(const Point& start, const Point& end)`  
Sets start and end points to given ones.  

* `void setLine(const glm::vec2& start, const glm::vec2& end)`  
Sets start and end points to given ones.  

* `double distance(const Point& point) const`  
Returns distance between line and point.  

* `double distance(const glm::vec2& point) const`  
Returns distance between line and point.  

* `glm::vec2 getNormal() const`  
Returnes normal vector to itself.  

* `glm::vec2 getReflectedVector(const glm::vec2& inputVector) const`  
Returns reflected inputVector after _collision_ with line.  

Rest of API is self-explanatory (getters, setters, static methods etc.) and will not be described here.  
  
### Notes  
* If start and end points are equall, warning is logged in library's stream.
* Some of module's methods have static counterpart which takes as first parameter line or as first two start and end point of line segment.
* For now, library support only 2D line segments. 3D support is planned in future.