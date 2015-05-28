###How to overwrite the closure version
buildscript {
```
// use a different compiler version
    configurations.classpath.resolutionStrategy.eachDependency { details ->
        if (details.requested.group == "com.google.javascript" && details.requested.name == "closure-compiler") {
            details.useVersion "v20150126"
        }
    }
}
```
