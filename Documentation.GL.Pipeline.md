# Pipeline

### Description
**Pipeline** - module that helps to manage application's/game's pipeline. As each pipeline consist from three matrices:
* Projection - project 3D world on 2D surface
* View - apply all transformations done by camera movement
* Model - apply all model's transformations

This module lets you set all of these matrices independently and retrieve _ModelView_ and _ModelViewProjection_ matrices. Additionaly it allows you to bind [Camera](Documentation.Interface.Camera) as source of _View matrix_. This way you dont' have set _View matrix_ each frame but bind Camera once and it will automaticly update _View matrix_.

### API
API is pretty self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
