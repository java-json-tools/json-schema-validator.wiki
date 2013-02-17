## 1.6.1

* Rewrite `RhinoHelper` so that it plays nicer with older Rhino versions. A problem was at least reported when using YUI, which uses 1.6R7, which would make the JVM failed because the context was sealed.

## 1.6.0

* First version of the last 1.x versions.
* Recursive syntax validation.
* HTTPS support is now builtin (certificate handling is still the role of the user, however -- do not open bugs related to this!)
