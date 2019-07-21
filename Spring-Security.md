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


## Spring Security in Spring Boot 2.x
Security is largely configured with classes now.  Only a few properties remain.

### Remaining properties
```properties
# ----------------------------------------
# SECURITY PROPERTIES
# ----------------------------------------
# SECURITY (SecurityProperties)
spring.security.filter.order=-100 # Security filter chain order.
spring.security.filter.dispatcher-types=async,error,request # Security filter chain dispatcher types.
spring.security.user.name=user # Default user name.
spring.security.user.password= # Password for the default user name.
spring.security.user.roles= # Granted roles for the default user name.

# SECURITY OAUTH2 CLIENT (OAuth2ClientProperties)
spring.security.oauth2.client.provider.*= # OAuth provider details.
spring.security.oauth2.client.registration.*= # OAuth client registrations.

# SECURITY OAUTH2 RESOURCE SERVER (OAuth2ResourceServerProperties)
spring.security.oauth2.resourceserver.jwt.jwk-set-uri= # JSON Web Key URI to use to verify the JWT token.
spring.security.oauth2.resourceserver.jwt.issuer-uri= # URI that an OpenID Connect Provider asserts as its Issuer Identifier.
``` 

## References
* https://www.baeldung.com/spring-data-repositories