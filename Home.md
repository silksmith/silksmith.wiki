# Requirements
- [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
- [Gradle 2.5](http://gradle.org/)

# Setup

See this sample app to get started https://github.com/silksmith/sample-app or this todo app https://github.com/silksmith/silksmith-todo-sample

## build.gradle
```

plugins {
	id "io.silksmith.plugin" version "0.6.0"
}
```

## Sources
```
src/main/js - Closure JS
src/main/statics - Static Elements
src/main/externs - Externs for static JS libraries
src/main/scss - Sass Sources in SCSS syntax
```

If you want to package 3rd party libs like jQuery, underscore etc. don't copy them manually to the ```src/main/statics```, see the [section on third-party libraries](https://github.com/silksmith/silksmith/wiki/Publishing#publishing-third-party-libraries) instead.


### JavaScript

#### Dev
To compile the application specify the "entryPoint" in for the closureCompileJS task

```
closureCompileJS {
	entyPoint = "my.app.main"
}
```

silksmith configures the closure compiler arguments already but if you like to add some more you can either add command line args or the CompilerOptions like this

```
closureCompileJS {
	//like the command line args
	args "--some_param"
	args "foo"
	
	//configure the CompilerOptions directly
	options {
		collapseObjectLiterals = true
	}
}
```

In your ```index.html```
```
<html>
<head>
	<link href="/your-style-sheet.css" rel="stylesheet">
</head>
<body>
	...
	<script src="your-app.js"></script>
</body>
</html>
```
For the CSS you can refer to any of your output css, so ifb you have ```my-style.scss``` you can use ```my-style.css```. Currently for the JS part you need to include the ```${project.name}.js```


Serve the directory that contains the ```index.html```. The built-in server will provide all the js sources and will run sass in watch mode inside.
```
server {
	// for example if your index.html is in src/main/resources/static
	dir file("src/main/resources/static") 
}
```

In case you have a existing server running where you server files and or maybe a some REST endpoint the development server can proxy it

```
server {
	proxy "http://localhost:8080"  
}
``` 
### Dependencies
The main configuration is named ```web``` and for tests you can use ```testWeb```
```
repositories {
    maven { 
    	jcenter() // or mavenCentral() - currently needed to run the sass part via jruby
    	
    	url="http://dl.bintray.com/silksmith-io/silk" // here are some silk packages on bintray
    } 
}

dependencies {
    web "io.silksmith.libs:closure-base:1.0.0+smith.+" //goog lib (required)
    web "io.silksmith.libs:bootstrap-sass:3.3.3+smith.+" //lets use the sass sources of bootstrap
    web "io.silksmith.libs:jquery:1.11.2+smith.+" //jquery 
}
```