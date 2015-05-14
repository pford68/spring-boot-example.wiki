## Introduction
This sample project is simply for my own edification, answering my own questions about Spring Boot and Spring 4.x.


## What is Spring Boot?
Spring Boot is a Spring project aimed at making creating production-ready code easier and faster.  One way it does so is through "starter POMs," which you add to your build file (either Maven or Gradle) dependencies.  Each starter POM adds a set of dependencies to your app, given it an entire set functionality at once--such as JPA support, websocket support, or Spring Security.  Each starter POM also adds a number of annotations that add great functionality with little effort. 

Spring Boot is also designed to encourage certain practices that speed development.  The normal support for component scanning is still present, but one change is that Spring Boot encourages the use of class-based configuration instead of XML configuration.  Another encouraged practices is deploying the application as a JAR, instead of a WAR, and running the application with an embedded server. This obviously aids testing and development, but Spring Boot recommends it for production as well.
