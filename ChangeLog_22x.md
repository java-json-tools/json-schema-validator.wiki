### 2.2.4

* Add a "lib" target to the build.
* Issue #99: append syntax errors when throwing an InvalidSchemaException.
* Issue #100: attempt to load resources from the context classloader if loading
  from JsonLoader.class fails.

### 2.2.3

* 2.2.2 was compiled with Java 1.8... Re-release with a version compiled with Java 1.6.

### 2.2.2

* (in -core) Don't seal the Rhino context; other packages may do so.

### 2.2.1

* Main program considers all schemas to be anchored to the current working directory by default; improve help text.

### 2.2.0

* First version.