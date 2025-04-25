#### Current tasks for the project
* (Done) Define the base configuration properties for the plugin. 
* (Done) Migrate the [schema-metaclass](https://github.com/JoseCanova/schema-metaclass) project to a new "component (which means new service structure)" independent from springboot framework. The plugin library dependencies need to be evaluated on how is managed by maven.
* (In Progress) Evaluate which libraries shall be adopted and if maven-shade-plugin fits well on repackaging internal plugin dependencies to simplify management and deployment on other environments.
* (Done) Generate in the correct package structure the bytecode classes. 
* Define property for custom package structure.  
* Configure Maven xml file to properly manage SCM and when ready for release deploy on maven central.
* Implement the interface IResultSaver fron vineflower to generate the source file from the bytecode.