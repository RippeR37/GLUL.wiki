# TimeLoop

### Description
**TimeLoop** - this module provides set of different _real time loops_ for user to choose from and use them as they wish.  


### API
* `TimeLoop() (constructor)`  
Constructs _fixed-time_ time loop. Should only be used with this type of loop, as only this type of supported ones require per-loop variables to be saved (accumulator).  

* `void fixed(double time, double timeStep, const std::function<void(double deltaTime)>& function)`  
Runs _fixed-time_ type loop with given _function_.  

* `static void variable(double time, double timeStep, const std::function<void(double deltaTime)>& function)`  
Runs _variable-time_ type loop with given _function_.   

* `static void semiFixed(double time, double timeStep, const std::function<void(double deltaTime)>& function)`  
Runs _semi-fixed-time_ type loop with given _function_.  

  
### Notes  
* Good article describing time loops can be found [here](http://gafferongames.com/game-physics/fix-your-timestep/).