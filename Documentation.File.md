# File

### Description
**File** class provides helper functionality to operate on files like retrieve text data from file, or manipulate path of file.


### Data types
* `enum class ReadMode { Text, Binary }`  
Represents mode in which file should be opened.

### API
* `static std::string read(const std::string& path, ReadMode mode = ReadMode::Text, bool throwException = fals)`  
Reads data from file represented by specific path. If file could not be opened, library logs this in it's own stream. If _throwException_ is set to true and file could not be opened then exception is thrown.  

* `static bool exists(const std::string& path)`  
Checks wheter file in given path can be opened. **Fails if file exist, but is alredy locked!**  

* `static std::string getPath(const std::string& path)`  
Returns path from given file. Note that it does not return (back)slash at the end of path.  

* `static std::string getFileName(const std::string& path)`  
Returns file name with extension from given path.  

* `static std::string getFilenameExtensionless(const std::string& path)`  
Returns file name without extension from given path.  

* `static std::string getExtension(const std::string& path)`  
Returns extension of file from given path.  


### Notes  
* For now, `static bool exists(const std::string& path)` method chechs if file under given path can be opened, not if only file exists.
* Path methods supports only simple file naming where each file is named like: `filename.extension`. _Extensionless files could be interpreted wrongly_.