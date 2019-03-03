## Contents
* [Introduction](#introduction)
* [Up and Running](#up-and-running)
* [Main class](#main-class)

## Introduction
This sample project is simply for my own edification, answering my own questions about Spring Boot and Spring 4.x.


### What is Spring Boot?
Spring Boot is a Spring project aimed at making creating production-ready code easier and faster.  One way it does so is through "starter POMs," which you add to your build file (either Maven or Gradle) dependencies.  Each starter POM adds a set of dependencies to your app, given it an entire set functionality at once--such as JPA support, websocket support, or Spring Security.  Each starter POM also adds a number of annotations that add great functionality with little effort. 

Spring Boot is also designed to encourage certain practices that speed development.  The normal support for component scanning is still present, but one change is that Spring Boot encourages the use of class-based configuration instead of XML configuration.  Another encouraged practices is deploying the application as a JAR, instead of a WAR, and running the application with an embedded server. This obviously aids testing and development, but Spring Boot recommends it for production as well.


## Up and Running
A good guide can be found [here](https://spring.io/guides/gs/spring-boot/), but the steps can be summed up as follows:

1. Create a Gradle file like the one below, adding the _spring-boot_ Gradle plugin, and adding the following starter POM as a compile dependency:  org.springframework.boot:spring-boot-starter-web.
1. Create a main class annotated with @SpringBootApplication and implement the _main_ method.
1. Run the Gradle _run_ task to start the application.  That task builds the application as a JAR and runs it from an embedded server.

### Example Spring Boot Gradle file
```groovy
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:2.0.5.RELEASE")
    }
}

apply plugin: 'java'
apply plugin: 'eclipse'
apply plugin: 'idea'
apply plugin: 'org.springframework.boot'
apply plugin: 'io.spring.dependency-management'

bootJar {
    baseName = 'gs-spring-boot'
    version =  '0.1.0'
}

repositories {
    mavenCentral()
}

sourceCompatibility = 1.8
targetCompatibility = 1.8

dependencies {
    compile("org.springframework.boot:spring-boot-starter-web")
    compile("org.springframework.boot:spring-boot-starter-actuator")
    testCompile("junit:junit")
    testCompile("org.springframework.boot:spring-boot-starter-test")
}

wrapper {
    gradleVersion = '5.2.1'
}
```

## Main class
This class bootstraps the application.  It doesn't need to extend anything, but you'll want to annotation it with `@SpringBootAnnotation` to mark it as the main class.  That annotation is a shortcut for a number of annotations, and exemplifies the way Spring Boot simplifies Spring development.

```java
package hello;

import java.util.Arrays;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @Bean
    public CommandLineRunner commandLineRunner(ApplicationContext ctx) {
        return args -> {

            System.out.println("Let's inspect the beans provided by Spring Boot:");

            String[] beanNames = ctx.getBeanDefinitionNames();
            Arrays.sort(beanNames);
            for (String beanName : beanNames) {
                System.out.println(beanName);
            }

        };
    }

}
```

* Note that Spring will automatically scan any subdirectories in the main class's directory.  However, that will not include test directories, so adding a `@ComponentScan` annotation is still necessary in order to scan the proper packages, nor matter where they are in the file structure.
* The `main()` method uses Spring Boot’s `SpringApplication.run()` method to launch an application. 
* Did you notice that there wasn’t a single line of XML? No web.xml file either. This web application is 100% pure Java and you didn’t have to deal with configuring any plumbing or infrastructure.

