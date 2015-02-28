# Time event

### Description
**TimeEvent** is class that represent time based events (triggered after some time or occuring for some time). This module rely mostly on [Timers](Documentation.Timer) for managing (updates and execution).


### Data types
* `enum class Type`
    * `DelayedEvent` represents event that will occure after some time
    * `UpdateEvent` represents event that will occur only for some time (but continuously)


### API
* `TimeEvent(double time, const std::function<void()>& delayedEvent) (constructor)`  
Creates TimeEvent with `DelayedEvent` type.  
_time_ - time after which event will be executed.  
_delayedEvent_ - event (function) which will be executed after given _time.  

* `TimeEvent(const std::function<void(TimeEvent&, double)>& updateEvent)`  
Creates TimeEvent with `UpdateEvent` type.  
_updateEvent_ - event (functioN) which will be executed at each update call.

* `bool operator==(const TimeEvent& event)`  
Checks if two events are the same (compares _\_id_ value).  
  
* `void execute()`
If event type is `DelayedEvent`, then executes itself.  
  
* `void execute(double deltaTime)`
If event type is `UpdateEvent`, then executes itself with _deltaTime_ parameter.  
  
Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
* This module mostly rely on [Timer](Documentation.Timer) module to manage events.
* To create `UpdateEvent` you have to set `TimeEvent` settings (i.e. time) by yourself. You also have access to these parameteres inside event, which gives you possibility to kill event before it's due time or prolong it's life.