One of the production features in Spring Boot.  It helps you monitor the health of the application.

## Definition of Actuator
An actuator is a manufacturing term that refers to a mechanical device for moving or controlling something. Actuators can generate a large amount of motion from a small change.


## Adding to the application
Added the following dependency to the build:
```gradle
compile("org.springframework.boot:spring-boot-starter-actuator")
```

### Enabling Endpoints
By default, all endpoints except for `shutdown` are enabled. To configure the enablement of an endpoint, use its `management.endpoint.<id>.enabled` property. The following example enables the shutdown endpoint:
```properties
management.endpoint.shutdown.enabled=true
```


## Usage
Hit the endpoints like any other endpoints:
```bash
$ curl localhost:8080/actuator/health
{"status":"UP"}
```

## References
* https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/htmlsingle/#production-ready