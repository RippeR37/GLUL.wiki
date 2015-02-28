# String

### Description
**String** - module that supplies user with useful algorithms and tricks to operate on strings. Module uses `std::string` as base string format.


### Data types
* `stringVector`  
Alias of `std::vector<std::string>`


### API
* `static stringVector& split(stringVector& input, const std::string& data, char delimiter, bool skipEmpty = true)`  
Splits string _data_ with _delimiter_ and stores result in _input_ vector. If _skipEmpty_ is true, then no empty strings will be placed in result vector (i.e. result of `    ` will be empty vector).  
Returns reference to _input_.  

* `static stringVector split(const std::string& data, char delimiter, bool skipEmpty = true)`  
Splits string _data_ with _delimiter_. If _skipEmpty_ is true, no empty strings will be placed in result vector (check above).  
Returns _stringVector_ containing part of original string _data_.  

* `static std::string& trim(std::string& string)`  
Removes whitespaces from both ends of _string_ and returns reference to it.  

* `static std::string& ltrim(std::string& string)`  
Removes whitespaces from left end of _string_ and returns reference to it.  

* `static std::string& rtrim(std::string& string)`  
Removes whitespaces from right end of _string_ and returns reference to it.  

* `static bool startsWith(const std::string& string, const std::string& prefix)`  
Checks if _string_ starts with _prefix_ (if _prefix_ is _string_'s prefix).  

* `static bool endsWith(const std::string& string, const std::string& sufix)`  
Check if _string_ ends with _sufix_ (if _sufix_ is _string_'s sufix).  

### Notes  
* This module does not introduce new **String** data type but provides algorithms and useful tricks to use on C++'s default String type.