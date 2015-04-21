
Introduction to JPA.

This is how you would use JPA in non-container-managed persistence.

1. Create a `persistence.xml` configuration file in `/META-INF/persistence.xml`.

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <persistence version="1.0" xmlns="http://java.sun.com/xml/ns/persistence"     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/persistence     http://java.sun.com/xml/ns/persistence/persistence_1_0.xsd">
      <persistence-unit name="MyTestPU" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.ejb.HibernatePersistence</provider>
        <non-jta-data-source>java:comp/env/jdbc/my-test-db</non-jta-data-source>
        <class>org.example.model.MyEntity</class>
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
        MyEntity entity = new MyEntity();
        entity.setName("Duncan");
        entity.setSurname("Attard");
    
        // The entity transaction.
        EntityTransaction transaction = null;
    
        try
        {
          // Get transaction.
          transaction = manager.getTransaction();
    
          // Begin transaction.
          transaction.begin();
    
          // Persist entity.
          manager.persist(entity);
    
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