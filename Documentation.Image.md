# Image

### Description
**Image** object represents image loaded from hard drive. For now **Image** class does not support loading image from network or write data by yourself.

### Data types
* `enum class Format { BMP, TGA, Auto }`  
Represents image file type (or it's format).

### API
* `Image(const std::string& path, Format format = Format::Auto) (constructor)`  
Creates image object and loads image from given file. Default format is _Auto_ which will try to decide format based on extension. If extension seems unsupported, library will log that error in file stream.  

* `Image(const Image& image) (copy constructor)`  
Creates copy of given image. Image data is copied, not shared.  

* `Image(Image&& image) (move constructor)`  
Creates new Image object and moves all data from previous one to new one. Old image object does not have acces to image data anymore.  

* `~Image()`  
Destroyes image object and frees allocated memory.  

Rest of API is self-explanatory (getters, setters, etc.) and will not be described here.  
  
### Notes  
* Currently supported image types:
    * BMP
    * TGA
* Planned support for:
    * JPG
    * PNG
* If library stumble on some errors during loading of image, proper message will be logged in stream file.