##### Plugin configuration parameters
* A plugin configuration sample can be found at [metaclass dataservice](https://github.com/JoseCanova/metaclass-dataservice/blob/main/README.md)
* Plugin execution phase [GENERATE_SOURCES](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html) current goal "generate" will be the main goal of the plugin, it was tested with a base json file and seems that fit's well.
* Parameter fileLocation(string): used when a metaclass json file is provided instead of a database metadata crawling, default value is empty.
* Parameter generateSources(boolean): instructs the plugin to generate sources files to be compiled, in such case the class file will not be saved in the output classes directory. default value is false.
* Parameter provider(string): used to define which strategy will be used to generate classes/sources files, values allowed are database/file, when the load strategy is defined to file, the property fileLocation need to provide a valid json file or an exception is thrown, default value is "database".
* Parameter testMode(boolean): used to execute the plugin in test mode which will load a metaclass json file provided in the plugin jar, default value is false.
* Parameter targetDirectory(string): where the bytecode bytebuddy classes will be serialized, default to "target/classes" directory.
* Parameter sourceDirectory(string): where the source code java classes will be serialized; default to "project.build.sourceDirectory".
* Parameter entityPackage(string)?: the package structure in "directory format"; default to "org/nanotek/config/spring/data/"
* Parameter repositoryPackage(string)?: the package structure in "directory format"; default to "jimfs/org/nanotek/config/spring/repositories/"


