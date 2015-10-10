## Deploying as a JAR
This is the method recommended by Spring Boot.  In this scenario, the application runs in an embedded server inside the JAR.  You can then deploy the JAR inside a Docker container, which encapsulates the JAR in a working environment.

### Steps
1. Run the ``build`` task:  e.g., ``gradle build``.  This produces an uber-JAR containing the Spring Boot dependencies as well as your code.
  * Note that the ``jar`` task is not sufficient:  it will not create an uber-JAR.
1. Use Docker to create a container containing the JAR.
1. Push the container's image to DockerHub.
1. On the destination machine, pull the container's image from DockerHub.
1. Build the container and run the container and application.

For more on Docker, see the [Wiki article](./docker).

## Deploying as a WAR
This is the traditional method.

TBD


## References
* http://plainoldobjects.com/2014/11/16/deploying-spring-boot-based-microservices-with-docker/