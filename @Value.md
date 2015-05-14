Annotates properties, and assigns values to those properties.  The values typically come from a properties file.

```java

    @Value("${atmosphere.cors.origin : *}")
    private String origin;


    @Value("${atmosphere.cors.allow-methods : PUT, POST, GET, OPTIONS, DELETE}")
    private String methodsAllowed;


    @Value("${atmosphere.cors.max-age : 3600}")
    private String maxAge;


```

#### Default volues
Default values can be added with a colon followed by the defaults.  These defaults would be used if the specified property has not been set in the properties file(s).