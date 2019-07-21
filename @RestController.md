## What is it?
`@RestController` is a stereotype annotation that combines `@ResponseBody` and `@Controller`. More than that, it gives more meaning to your Controller and also may carry additional semantics in future releases of the framework.

* It is a feature of Spring MVC, not Spring Boot _per se_.
* If you annotate your class with `@RestController`, you do not have to add `@ResponseBody` to the return types your methods.<sup>[1](#note1)</sup>

## Notes
1. <a name="note1"></a>http://docs.spring.io/spring/docs/4.2.0.BUILD-SNAPSHOT/spring-framework-reference/htmlsingle/#mvc-ann-restcontroller
> It’s a very common use case to have Controllers implement a REST API, thus serving only JSON, XML or custom MediaType content. For convenience, instead of annotating all your @RequestMapping methods with @ResponseBody, you can annotate your Controller Class with @RestController.