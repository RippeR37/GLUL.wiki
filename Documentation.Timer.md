# Timer

### Description
**Timer** is a module that wraps around [time based events](Documentation.TimeEvent) and manages (i.e. updates) them.


### API
* `Timer() (constructor)`  
Creates timer object.  

* `unsigned int insertEvent(double delay, const std::function<void()>& event)`  
Creates [TimeEvent](Documentation.TimeEvent) (type `DelayedEvent`) based on given parameters and insert it to list of events that are now managed by _Timer_ object.  
Returns **id** of created event.  

* `unsigned int insertEvent(const TimeEvent& event)`  
Inserts a copy of _event_ to list of events that are managed by _Timer_ object.  
Returns **id** of _event_.  

* `void deleteEvent(int id)`  
Removes event with given _id_.  

* `void update()`  
Updates all managed events with time difference between now and last update. Events which are done after update are erased.  

* `void update(double timeElapsed)`  
Updates all managed events with _timeElapsed_ time difference. Events which are done after update are erased.  
 
* `void update(double timeElapsed)`  
Updates all managed events with _timeElapsed_ time difference. Events which are done after update are erased.  

* `void resetClock()`  
Resets internal clock that measure time between update calls.  

* `const std::list<TimeEvent>& getEvents() const`
Returnes const-qualified list with all managed events.  


### Notes  
* This module works in pair with [TimeEvent](Documentation.TimeEvent) module.  