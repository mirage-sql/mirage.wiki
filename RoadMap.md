Features on the Road Map:
------------------------
 - **SQL Repository** and **SQL Header** support
 - better DB Dialect integration (see todos)
 - integration tests with the various DBs and use Docker to automate this. https://github.com/flapdoodle-oss/de.flapdoodle.embed.process could also be used.
 - more usage examples and documentation
 - use a static site generator https://github.com/staticmesh/staticmesh to build the documentation site.

For a better maintainability:
-----------------------------
 - split the project into several modules: https://docs.gradle.org/current/userguide/multi_project_builds.html
    - ```miragesql-2.1.0.jar``` - Mirage-SQL core functionality
    - ```miragesql-test-2.1.0.jar``` - Mirage-SQL test functionality
    - ```miragesql-tools-2.1.0.jar``` - Mirage-SQL tools (EntityGen and the other requested)

 - remove unused utility functions, or use Apache Commons dependencies (for untilities that were just copied over)

 