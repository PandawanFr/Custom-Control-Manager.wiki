# Load Config
If you want to load another config file from another project or maybe use the same controls as another game you've made. Well, you can do that with the LoadConfig method. This allows you to copy the controls from another path, and set it as your current config.

### Parameters
1. Path, string, the path to the file, needs to be full! Ex: C:\Users\Test\Desktop\Config.json
2. File Name, string, name of the file after copy, does not include path or extension. Ex: NewConfig

### Example
`LoadConfig("C:\Users\Test\Desktop\Config.json", "NewConfig");`