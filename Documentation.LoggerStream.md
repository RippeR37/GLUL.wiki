# LoggerStream

### Description
**LoggerStream** represents streams (to files) that allows you to log messages using [Logger](Documentation.Logger). 


### API
* `void operator<<(const std::string& message)`  
Writes _message_ to stream (file).

* `void log(const std::string& message)`  
Writes _message_ to stream (file).

* `void logError(const std::string& errorMessage)`  
Writes _message_ to stream with prefix: "[Error]: ".

* `void logWarning(const std::string& warningMessage)`  
Writes _message_ to stream with prefix: "[Warning]: ".

Message format is: `YYYY-MM-DD HH:MM:SS[Tabulator][Message_here]`
  
### Notes  
* If stream is incomplete or locked file was tried to open, library will redirect all messages to built-in default library's stream "_Library".