Silksmith publishes .silk packages on nexus via gradles publishing extension. There are already some package published here https://bintray.com/silksmith-io/silk (some externs might need some more love)
# Setup
```
apply plugin: 'maven-publish'
publishing {
	publications {
		maven(MavenPublication) {
			groupId 'org.example.foogroup'
			from components.silk
		}
     }
}
```

# Publishing third party libraries
Silksmith comes with two helper class to package existing libraries like jQuery, Bootstrap etc.
## DownloadFiles Task
If the library is provided somewhere in the web to download, you can define a download task and use its output as source dir.
````
task download(type: io.silksmith.task.DownloadFiles) {
    url = "http://sinonjs.org/releases/sinon-1.12.1.js"

}
silksmith.source {
    main {
        statics {
            srcDir download.outputs.files.singleFile
        }
    }
}
pack.dependsOn download
```
## GitFiles Task
Very often the library resource is provided via a git repository, especially all libraries available via bower. Therefore you can use the *GitFiles* Task to specifiy the repo and the branch/tag/commit you want to checkout and also use its output as source directory

```
task github(type: io.silksmith.task.GitFiles) {
    url = "https://github.com/jquery/jquery.git"
    checkout = "1.11.2"
}

silksmith.source {
    main {
	    statics {
	        srcDir "$github.outputs.files.singleFile/dist"
	        include "jquery.min.js"
	        include "jquery.min.map"
	    }
    }
}
```
# Version
Since many packages may be 3rd party libraries but will come with externs we typically use the libraries version for the package plus a kind of build indicator to distingiuish fixes/updates on the externs e.g.:
```
version = "1.11.2+smith.1"
version = "1.11.2+smith.3"
...
```
# Licensing
There are several things you can do to mention a license for the different sources

Name the license in the silk.json and also if it is a third party reference the origin:
```
pack.manifest {
    metainfo {
        scss {
            license = 'MIT'
            origin "https://example.org/.."
        }
        statics {
            license = 'Apache-2.0'
            origin "https://github.com/..."
        }
        externs {
            license = 'FooBar Licsene'
            origin "https://github.com/..."
        }
    }
}
```

You can also bundle the license file in the package itself, they then can be found in the packages license folder:

```
pack.scssLicense {
    from "$myGitFileTask.outputs.files.singleFile/LICENSE"
}
pack.externsLicense {
    from file("myLicense.txt")
}
```
# Internal structure of .silk packages

```
my-package-1.0.1+smith.0.silk/
- js/ #Closure JS Sources
- externs/ #Externs for Closure JS
- scss/ #SCSS 
- statics/ #Statics  
silk.json #Extra stuff for later :)

```