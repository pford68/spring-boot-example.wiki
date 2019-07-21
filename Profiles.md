## Steps
### Set the active profile in application.properties.
### Annotate code that should be used only be certain profiles. 
```java
@Configuration
@EnableWebSecurity
@Profile({"secure", "production"})
public class WebSecurityConfig extends WebSecurityConfigurerAdapter implements AtmosphereSecurityConfig{
  ...
}
```