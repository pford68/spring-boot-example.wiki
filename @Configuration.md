Annotates a class that is used for configuration.  Spring Boot supports--in fact, prefers--class-based configuration.  That means that the beans that you used to configure within XML configuration files now can be configured in Java classes, as shown below.


```java

package com.masterpeace.atmosphere.configuration;

import ...

@Configuration
@EnableWebSecurity
@Profile({"secure", "production"})
public class WebSecurityConfig extends WebSecurityConfigurerAdapter implements AtmosphereSecurityConfig{
private static final String LOGIN_PATH = "/users/login";

    private final UserDetailsService userDetailsService;

    private final RestAuthenticationEntryEndpoint authenticationEntryEndpoint;

    private final RestSuccessHandler successHandler;

    private final RestFailureHandler failureHandler;

    private final RestLogoutHandler logoutHandler;

    @Autowired
    public WebSecurityConfig(@Qualifier("atmosphereUserDetailsService") UserDetailsService userDetailsService,
                             RestAuthenticationEntryEndpoint authenticationEntryEndpoint,
                             RestSuccessHandler successHandler,
                             RestFailureHandler failureHandler,
                             RestLogoutHandler logoutHandler) {
        this.userDetailsService = userDetailsService;
        this.authenticationEntryEndpoint = authenticationEntryEndpoint;
        this.successHandler = successHandler;
        this.failureHandler = failureHandler;
        this.logoutHandler = logoutHandler;
    }


    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider authenticationProvider = new DaoAuthenticationProvider();
        authenticationProvider.setUserDetailsService(userDetailsService);
        authenticationProvider.setPasswordEncoder(passwordEncoder());  // This is preventing valid users from logging in.
        return authenticationProvider;
    }



    @Override
    protected void configure(HttpSecurity http) throws Exception {

        http.csrf().disable()
                .authenticationProvider(authenticationProvider())
                .exceptionHandling()
                .authenticationEntryPoint(authenticationEntryEndpoint)
                .and()
                .formLogin()
                    .permitAll()
                    .loginProcessingUrl(LOGIN_PATH)
                    .usernameParameter("email")
                    .passwordParameter("password")
                    .successHandler(successHandler)
                    .failureHandler(failureHandler)
                .and()
                .logout()
                    .permitAll()
                    .logoutRequestMatcher(new AntPathRequestMatcher(LOGIN_PATH, "DELETE"))
                    .logoutSuccessHandler(logoutHandler);

        http.authorizeRequests().anyRequest().authenticated();
    }


    @Autowired
    public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception{
        auth.authenticationProvider(authenticationProvider());
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        // set up the list of supported encoders and their prefixes
        PasswordEncoder defaultEncoder = new StandardPasswordEncoder();
        Map<String, PasswordEncoder> encoders = new HashMap<>();
        encoders.put("bcrypt", new BCryptPasswordEncoder());
        encoders.put("scrypt", new SCryptPasswordEncoder());
        encoders.put("noop", NoOpPasswordEncoder.getInstance());

        DelegatingPasswordEncoder passwordEncoder = new DelegatingPasswordEncoder("bcrypt", encoders);
        passwordEncoder.setDefaultPasswordEncoderForMatches(defaultEncoder);

        return passwordEncoder;
    }



    @Bean
    public CurrentUser currentUser() throws Exception {
        return new CurrentUser();
    }
}

```

Spring beans are created by methods that return objects, and those methods are annotated with `@Bean`.