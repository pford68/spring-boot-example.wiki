Annotates a class that is used for configuration.  Spring Boot supports--in fact, prefers--class-based configuration.  That means that the beans that you used to configure within XML configuration files now can be configured in Java classes, as shown below.


```java

package com.masterpeace.atmosphere.configuration;

import ...

@Configuration
@EnableWebSecurity
@Profile({"secure", "production"})
public class WebSecurityConfig extends WebSecurityConfigurerAdapter implements AtmosphereSecurityConfig{
...
}

```

Spring beans are created by methods that return objects, and those methods are annotated with @Bean.