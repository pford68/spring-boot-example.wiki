## Contents
* [Sample Gradle file](#sample-gradle-file)
* [settings.gradle](#settings-file)
* [Repositories](#repositories)
  * [Repository Table](#repository-table)
  * [Custom Repositories](#custom-repositories)
* [Dependencies](#dependencies)
  * [Scopes](#scopes)
    * [Provided](#provided)
* [Projects](#projects)
  * [Project Layout](#project-layout)
  * [Source Sets](#source-sets)
* [Properties](#properties)


## Sample Gradle file

```gradle
def sourceCompatibility = 1.5
def version = '1.0'

allprojects {
    apply plugin: 'java'
    apply plugin: 'cargo'
    apply plugin: 'cargo-base'
    apply plugin: 'war'

    repositories {
        mavenCentral()
    }
}

project(':services'){
    def spring_version = '3.1.1.RELEASE'

    dependencies {
        testCompile  group: 'junit', name:'junit', version: '4.11'
        testCompile  group: 'org.springframework', name:'spring-test', version: spring_version
        testCompile  group: 'org.codehaus.jackson', name:'jackson-mapper-asl', version: '1.8.5'
        compile group: 'org.slf4j', name:'slf4j-api', version: '1.6.1'
        compile group: 'ch.qos.logback', name:'logback-classic', version: '1.0.13'
        compile group: 'javax.inject', name:'javax.inject', version: '1'
        compile group: 'org.mongodb', name:'mongo-java-driver', version: '2.11.3'
        compile group: 'org.springframework', name:'spring-core', version: spring_version
        compile group: 'org.springframework', name:'spring-web', version: spring_version
        compile group: 'org.springframework', name:'spring-webmvc', version: spring_version
        compile group: 'org.jboss.resteasy', name:'resteasy-spring', version: '3.0.6.Final'
    }


    war {
        archiveName = 'aurora-services.war'
    }
}

project(':entanglement'){

    war {
        from 'src'
        archiveName = 'aurora-entanglement.war'
    }
}

project(':examples'){

    war {
        from 'src'
        archiveName = 'aurora-examples.war'
    }
}

project(':visualizations'){

    war {
        from 'src'
        archiveName = 'aurora-visualizations.war'
    }
}

project(':components'){

    war {
        from 'src'
        archiveName = 'aurora-components.war'
    }
}


buildscript {
    repositories {
        jcenter()
    }

    dependencies {
        classpath 'org.gradle.api.plugins:gradle-cargo-plugin:1.4'
    }
}

cargo {
    containerId = 'tomcat7x'

    deployable {
        file = file('/services/build/libs/aurora-services.war')
        context = 'aurora-services'
    }

    deployable {
       file = file('/entanglement/build/libs/aurora-entanglement.war')
       context = 'aurora-entanglement'
    }

    deployable {
       file = file('/visualizations/build/libs/aurora-visualizations.war')
       context = 'aurora-visualizations'
    }

    deployable {
       file = file('/examples/build/libs/aurora-examples.war')
       context = 'aurora-examples'
    }

    deployable {
        file = file('/examples/build/libs/aurora-components.war')
        context = 'aurora-components'
    }

    remote {
        hostname = 'localhost'
        username = 'tomcat'
        password = 'tomcat'
    }
}
```

## Settings File
```gradle
rootProject.name = 'aurora'
include 'services', 'visualizations', 'examples', 'entanglement', 'components'
```

## Repositories
To add a repository to the build, you list in the ``repositories`` closure:

```gradle
repositories {
   mavenCentral()
}
```

### Repository Table
|Repository    | Value  | Description |
|-------------- |----------------- |-------------------|
| Maven Central| mavenCentral() | http://repo1.maven.org/maven2 |
| Bintray's JCenter | jCenter() | An up-to-date collection of all popular Maven and Bintray artifacts |
| Your local repo  | mavenLocal() | Use this for using the output of one subproject in another  |



### Custom repositories
To use a different repository from those listed above, add it to the ``repositories`` closuer by adding:

1. The type of repo it is (e.g., ``maven`` or ``ivy``)
1. The URL for the repo

``` gradle
repositories {
    maven {
        url "http://repo.mycompany.com/maven2"
    }
}
```

To add login credentials to such a repository:

```gradle
repository {
   maven {
      credentials {
         username "myusername"
         password "password"
      }
      url "http://someurl/repo"
  }
}
```



## Dependencies
### Scopes
#### Provided
The ``provided`` scope requires some configuring in order to behave as you would expect--making a dependency available to a project at compile time, but **not** distributing the dependency with the project.  In short, you have to add a configuration and a source set as described [here](https://discuss.gradle.org/t/how-do-i-best-define-dependencies-as-provided/6412).

```gradle
// Enabling provided scope
configurations {
   provided
   compile.extendsFrom provided
}

sourceSets {
   main { compileClasspath += configurations.provided }
}
```

The source set configuration makes the ``provided`` dependencies available at compile time, adding them to the compile-time classpath.


## Projects
TBD

### Project Layout
The default project layout is like Maven's.

| Directory  | Description  |
|------------|--------------|
| src/main/java | The Java source directory |
| src/main/resources | The project resources |
| src/test/java  | The test sources directory |
| src/test/resources | The resource directory for tests |
| src/_sourceSet_/java | The Java source directory for the given source set |
| src/_sourceSet_/resources | The resource directory for the given source set |

### Source Sets
Source sets allow you to customize the project layout.

```gradle
// Source set example
sourceSets {
    main {
        java {
            srcDir 'src/java'
        }
        resources {
            srcDir 'src/resources'
        }
    }
}
```

## Properties
Declared in one of two ways:

1. Using the ``def`` keyword for local properties
1. Using ``ext``, for "extra properties."

In either case, the properties can then be referenced by $<property name>:  e.g., $version.

## References
* https://docs.gradle.org/current/userguide/java_plugin.html#N12154 (Project Layout at 23.4)

## Related
* Gradle Examples Wiki](https://github.com/pford68/gradle-examples/wiki)