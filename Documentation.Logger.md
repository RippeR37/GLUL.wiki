# Logger

### Description
**Logger** is class that allows you to easly log errors and/or warnings in files to debug your applications.  
This class has alias **Log**.

### API
* `static LoggerStream& Stream(const std::string& streamName, const std::string& streamPath)`  
Creates [LoggerStream](Documentation.LoggerStream) object with given name and file path and returns it for future use. If stream already exists than file is closed and new stream is opened (possible in different file). If new stream replaces old stream with same file path, then old stream's data is erased.  

* `static LoggerStream& Stream(const std::string& streamName)`  
Returns [LoggerStream](Documentation.LoggerStream) object. If logger stream with given name has not been created before, built-in library's stream will be returned.  

To log messages, please visit [LoggerStream documentation](Documentation.LoggerStream).
  
### Notes  
* **If you plan on using Logger class from destructor, you have to guarantee that static Logger object will be destroyed after destruction of your object.** To do this, use Logger from it's constructor (even without logging anything).
* Built-in library's stream is created by default with name "_Library".
* Built-in default OpenGL stream is created if user request auto-logging OpenGL errors and warnings.