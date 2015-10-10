## Installation
To add Spring Security support, add the following starter POM as a compile dependency to the build file:  

```groovy
"org.springframework.boot:spring-boot-starter-security"
```

## Questions
### configureGlobal vs. configure vs. configurationAuthentication
### jdbcAuthentication() vs. custom UserDetailsService

## Disabling Spring Security
To do so, annotate the Configuration class that configures the security beans with a profile, then make a different profile active.  The SPRING_PROFILES_ACTIVE environment variable can also be used to override the active profile listed in application.properties.

## Hibernate issues
I had some problem with ddl-auto seeding until I changed the value of the ddl-auto property to "create-drop."  I do not remember what the problem was, however.