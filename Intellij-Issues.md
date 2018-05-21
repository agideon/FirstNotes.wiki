# Build Errors
## Build Error: _Unable to find class java.lang in classpath..._

This apparently results from a change in libraries since the last time Intellij looked at the class path, perhaps due to an upgrade of the JRE/JDK.  Simply reloading the same path via File -> Project Structure -> SDKs and then selecting the current classpath does the necessary reloading.
