## Saving new objects
#### Can you save a new object with references to existing objects? 

The answer is "yes," but the return value from the save operation might not have the full object, just the parts in the instance that you saved.  The full object will be retrieved from retrieval operation in another transaction, but not in the return value, unless you call the entity manager's ``refresh()`` method on the return value:

```java

    @PersistenceContext
    private EntityManager entityManager;

    ....

    @Transactional
    public Iterable<Volume> save(List<Volume> volumes) {
        Iterable<Volume> result = this.repository.save(volumes);

        for (Volume volume : result){
            entityManager.refresh(volume);
        }
        return result;
    }
```

In the example above, I injected the entityManager into a service class, rather than a repository.  The reason is that I wanted to continue to let Spring Boot create repository implementations for me.  I could have created a custom repository implementation myself, however, and injecting the EntityManager there might have been a better separation of roles.  I don't know.


## Joins with HQL