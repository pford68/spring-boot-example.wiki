Repositories are interfaces for the methods used to access a specific database table.  Spring Boot creates implementations for you.  Often your interface will extend _CrudRepository_, but there are other repository interfaces.  


## CrudRepository
The CrudRepository interface takes two type parameters:  the name of the model class representing the table, and the name of the class used as the row ID.

For example:
```java
public interface UserRepository extends CrudRepository<User, Long>{
    User findByEmail(String email);
}
```


## JpaRespository
