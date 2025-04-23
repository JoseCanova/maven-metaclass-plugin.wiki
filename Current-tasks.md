#### Current tasks for the project
* Define the base configuration properties for the plugin. 
* Migrate the [schema-metaclass](https://github.com/JoseCanova/schema-metaclass) project to a new "component (which means new service structure)" independent from springboot framework. The plugin library dependencies need to be evaluated on how is managed by maven.
* Evaluate which libraries shall be adopted and if maven-shade-plugin fits well on repackaging internal plugin dependencies to simplify management and deployment on other environments.
* Configure Maven xml file to properly manage SCM and when plugin finished deploy on maven central.