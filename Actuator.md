## Adding to the application
Added the following dependency to the build:
```gradle
compile("org.springframework.boot:spring-boot-starter-actuator")
```

## Usage
Hit the endpoints like any other endpoints:
```bash
$ curl localhost:8080/actuator/health
{"status":"UP"}
```