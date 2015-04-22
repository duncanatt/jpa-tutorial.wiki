
# Introduction to JPA

### This is how you would use JPA in non-container-managed persistence

1. Create a `persistence.xml` configuration file in `/META-INF/persistence.xml`.

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <persistence version="1.0" xmlns="http://java.sun.com/xml/ns/persistence"     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/persistence     http://java.sun.com/xml/ns/persistence/persistence_1_0.xsd">
      <persistence-unit name="MyTestPU" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.ejb.HibernatePersistence</provider>
        <non-jta-data-source>java:comp/env/jdbc/my-test-db</non-jta-data-source>
        <class>org.example.model.Person</class>
        <exclude-unlisted-classes>true</exclude-unlisted-classes>
      </persistence-unit>
    </persistence>
    ```
1. Get a handle on the `EntityManagerFactory`:

    ```java
    import javax.persistence.EntityManager;
    import javax.persistence.EntityManagerFactory;
    import javax.persistence.Persistence;
    ...
    ...
    /**
       * The Hibernate persistance unit.
       */
      private static final String PERSISTANCE_UNIT_NAME = "MyTestPU";
      
      /**
       * The entity manager factory related to the persistance unit.
       */
      private static EntityManagerFactory factory = Persistence.createEntityManagerFactory(PERSISTANCE_UNIT_NAME);
    ```
    * The `EntityManagerFactory` is _not_ thread-safe.

1. Create a brand new `EntityManager` instance
    ```java
    EntityManager manager = factory.createEntityManager();
    ```
    * The `EntityManager` is _not_ thread-safe.
    * The `EntityManager` is meant to be used on its own, exactly as a JDBC `Connection` would be used.

1. Use the created `EntityManager` to perform operations on the database. A pattern similar to the following is recommended:

    ```java
        // Create a new entity.
        MyEntity person= new MyEntity();
        person.setName("Duncan");
        person.setSurname("Attard");
    
        // The entity transaction.
        EntityTransaction transaction = null;
    
        try
        {
          // Get transaction.
          transaction = manager.getTransaction();
    
          // Begin transaction.
          transaction.begin();
    
          // Persist entity.
          manager.persist(person);
    
          // Commit transaction.
          transaction.commit();
        }
        catch (Exception ex)
        {
          // An unknown exception occurred.
          if (transaction != null && transaction.isActive())
            transaction.rollback();
        }
        finally
        {
          // Close entity manager.
          if (manager != null && manager.isOpen())
            manager.close();
        }
    ```

### This is how you would use JPA in container-managed persistence  (e.g. Spring, Glassfish, JBoss)

In application servers or other containers, such as Spring, you do not have to manually create the `EntityManagerFactory`, manually obtain `EntityManager` instances, or even manage transactions. These services are all provided by the container. In our example, we will consider Spring.

1. Create a `persistence.xml` file in `/META-INF/persistence.xml`:
    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <persistence xmlns="http://java.sun.com/xml/ns/persistence" version="2.0">
      <persistence-unit name="MyTestPU" transaction-type="RESOURCE_LOCAL">
        <description>Provides connection to My Test data source.</description>
        <class>org.example.model.Person</class>
        <exclude-unlisted-classes>true</exclude-unlisted-classes>
      </persistence-unit>
    </persistence>
    ```

1. In the DAO class, inject `EntityManager` instances using the `@PersistenceContext` annotation. This annotation is a standard _jee_ annotation, which is supported by Spring. It designates the field annotated with it as injectable, and therefore, takes care of automatically providing a new and open `EntityManager` each time a method in the DAO class is invoked. All this procedure is achieved through the use of Spring auto-proxying. The `EntityManager` is automatically closed, and the underlying JDBC connection closed (or returned to the pool, if one has been configured), as soon as the method execution ends.

    ```java
      /**
       * The entity manager interfacing with the database.
       */
      @PersistenceContext
      protected EntityManager manager;
    ```

1. Typically, DAO methods invoking persistence methods on the `EntityManager` utilize use transaction demarcation, by applying `@Transactional` annotations. This special annotation, which is also processed automatically by the container, will open a new transaction over the `EntityManager`. Then it applies the following semantics:
    * If all goes OK, the transaction is automatically committed, and the `EntityManager` is closed.
    * If something goes wrong, the transaction is not committed, but the `EntityManager` is still closed. This prevents connection leaks.
    * The developer can customize over which Java exceptions the transaction ought to roll back, or otherwise.

    ```java
      /**
       * Creates a new person in the database.
       *
       * @param person The new person to create.
       *
       * @return The new person.
       */
      @Transactional
      public Person create(Person person)
      {
        manager.persist(person);
        return person;
      }
    
      /**
       * Reads an existing person from the database using the specified id.
       *
       * @param id The id which uniquely identifies the person.
       *
       * @return The person identified by the id.
       */
      @Transactional
      public Person read(Long id)
      {
        return manager.find(Person.class, id);
      }
    
      /**
       * Updates an existing person in the database.
       *
       * @param person The existing person to be updated.
       *
       * @return The updated person.
       */
      @Transactional
      public Person update(Person person)
      {
        return manager.merge(person);
      }
    
      /**
       * Deletes an existing person from the database.
       *
       * @param person The person to be deleted.
       */
      @Transactional
      public void delete(Person person)
      {
        person = manager.merge(person);
        manager.remove(person);
      }
    ```
    * Transaction semantics are a little involved, so if you need any information, you best look it up.
    
1. Configure the Spring application context. This will provide the container-managed persistence (CMP) services:

    ```xml
      <!-- Activate annotation configuration for beans already registered with the application context. -->
      <context:annotation-config/>
    
      <!-- Configure transaction manager to process @Transactional annotations. -->
      <tx:annotation-driven transaction-manager="transactionManager"/>
    
      <!-- Configure entity manager factory to use the MyTest Persistence Unit. -->
      <bean id="entityManagerFactory" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
        <property name="persistenceUnitName" value="MyTestPU"/>
        <property name="dataSource" ref="dataSource"/>
        <property name="jpaVendorAdapter">
          <bean class="org.springframework.orm.jpa.vendor.HibernateJpaVendorAdapter">
            <property name="showSql" value="false"/>
            <property name="generateDdl" value="false"/>
            <property name="databasePlatform" value="org.hibernate.dialect.MySQL5Dialect"/>
          </bean>
        </property>
      </bean>
    
      <!--
        Configure the transaction manager which handles transactions on methods marked with
        @Transactional annotations.
      -->
      <bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
        <property name="entityManagerFactory" ref="entityManagerFactory"/>
      </bean>
    
      <!-- Configure data source to connect MySQL instance. -->
      <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="url" value="${db.url}"/>
        <property name="username" value="${db.username}"/>
        <property name="password" value="${db.password}"/>
      </bean>
    ```

### This is how you would use JPA in Spring Boot

This section will be tackled at a later time, as I had not the time to investigate how JPA works in Spring Boot.

### Creating entities

The `Person` entity used in this tutorial is created as follows:
```java
/**
 * Represents the Person entity in the database.
 */
@Entity
@Table(name = "persons")
@NamedQueries({
    @NamedQuery(name = "Person.findByName",
        query = "SELECT p " +
                "FROM Person p " +
                "WHERE p.name=:name"),
    @NamedQuery(name = "Person.findByIdentification",
        query = "SELECT p " +
                "FROM Person p " +
                "WHERE p.identification=:identification")
})
public class Person
{
  /**
   * The internal Person ID.
   */
  @Id
  @Column(name = "id", nullable = false, unique = true)
  @GeneratedValue(strategy = GenerationType.AUTO)
  private Long id;

  /**
   * The unique Person identification number.
   */
  @Column(name = "identification", nullable = false, unique = true)
  private String identification;

  /**
   * The Person name.
   */
  @Column(name = "name", nullable = false)
  private String name;

  /**
   * The Person surname.
   */
  @Column(name = "surname", nullable = false)
  private String surname;

  /**
   * Returns a hash code value for this object.
   *
   * @return A hash code value for this object.
   */
  @Override
  public int hashCode()
  {
    return identification.hashCode();
  }

  /**
   * Indicates whether some other object is equal to this one.
   *
   * @param obj The reference object with which to compare.
   *
   * @return {@code true} if this object is the same as the argument, otherwise {@code false} is returned.
   */
  @Override
  public boolean equals(Object obj)
  {
    if (obj != null && obj instanceof Person)
    {
      Person person = (Person) obj;
      return identification.equals(person.identification);
    }

    return false;
  }

  /**
   * Returns a string representation of this object.
   *
   * @return A string representation of this object.
   */
  @Override
  public String toString()
  {
    return "Person{" +
           "id=" + id +
           ", identification='" + identification + '\'' +
           ", name='" + name + '\'' +
           ", surname='" + surname + '\'',
           '}';
  }

  /**
   * Returns the internal Person ID.
   *
   * @return The internal Person ID.
   */
  public Long getId()
  {
    return id;
  }

  /**
   * Sets the new internal Person ID.
   *
   * @param id The new internal Person ID.
   */
  public void setId(Long id)
  {
    this.id = id;
  }

  /**
   * Returns the unique Person identification number.
   *
   * @return The unique Person identification number.
   */
  public String getIdentification()
  {
    return identification;
  }

  /**
   * Sets the new unique Person identification number.
   *
   * @param identification The new unique Person identification number.
   */
  public void setIdentification(String identification)
  {
    this.identification = identification;
  }

  /**
   * Returns the Person name.
   *
   * @return The Person name.
   */
  public String getName()
  {
    return name;
  }

  /**
   * Sets the new Person name.
   *
   * @param name The new Person name.
   */
  public void setName(String name)
  {
    this.name = name;
  }

  /**
   * Returns the Person surname.
   *
   * @return The Person surname.
   */
  public String getSurname()
  {
    return surname;
  }

  /**
   * Sets the new Person surname.
   *
   * @param surname The new Person surname.
   */
  public void setSurname(String surname)
  {
    this.surname = surname;
  }
}
```