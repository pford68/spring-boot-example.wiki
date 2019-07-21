To include these in the project, add the following starter POM to the dependencies list in the Gradle file:

```groovy
compile 'org.springframework.boot:spring-boot-starter-data-jpa'
```
## Entities
These are marked with the @Entity annotation, as always in JPA.  Such classes are detected when components are scanned.

### Saving new objects
#### Can you save a new object with references to existing objects? 

The answer is "yes," but the return value from the save operation might not contain the full object with the entire dependent objects, just the parts in the instance that you saved.  The full object will be retrieved from retrieval operation in another transaction, but not in the return value, unless you call the entity manager's ``refresh()`` method on the return value:

```java

    @PersistenceContext
    private EntityManager entityManager;

    ....

    @Transactional
    public Iterable<Volume> save(List<Volume> volumes) {
        Iterable<Volume> result = this.repository.saveAll(volumes);   // Changed with Spring Boot 2.x

        for (Volume volume : result){
            entityManager.refresh(volume);
        }
        return result;
    }
```

In the example above, I injected the entityManager into a service class, rather than a repository.  The reason is that I wanted to continue to let Spring Boot create repository implementations for me.  I could have created a custom repository implementation myself, however, and injecting the EntityManager there might have been a better separation of roles.  I don't know.

The preferred method for saving objects that contain existing dependent objects appears to be to retrieve the full dependent objects first, add them to the new parent instance, then save the new instance.  That seems like too much work to me.


## Joins with HQL