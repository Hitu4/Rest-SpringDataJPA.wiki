Spring boot Documentation: REST services---JPA----H2database
===============================

Creating the maven project without Startr kit
==============================================
1.In the IDE create the maven project web Application.
2.Setup the Starter kid  dependency of the pom.xml
3.Then create the main java class .

Extremely this all classes working acccording to which is annotated
eg:@Controller ,@Services,@Repository.

This is done with help of classpath that basically scan all the classes.
And work accordingly the classes which is annoted to it.

::In spring Boot we do not need to Add tomcat Server from external 
it does it on its on by importing the spring starter dependency.(Embedded Tomcat Server)

::Using Spring Intailizer kit you can Start Building the Project.
:In netbeans import :NB spring pulgin.


::Spring Boot by default uses Spring MVC which is one of the Project of the Spring For Establising the Arcitecture.


@RESTController
===================================
::It belong to Spring MVC web package :org.spring.web.annotation

@Services
===================================
::It is the Singleton Class that is injected by the Spring Container into the Classes which ever uses it.
::By Autowiring or Contructor instialization or By Setter and getter instialization.
::It is one of the sterotype classes belong to the package (org.springFramework.sterotype.service)


Common application properties.
===================================

::Where you can find all the application properties logic.

spring.datasource.url = jdbc:mysql://localhost:3306/test
spring.datasource.username =root
spring.datasource.password =0250

# Keep the connection alive if idle for a long time (needed in production)
#spring.datasource.testWhileIdle = true
#spring.datasource.validationQuery = SELECT 1

# Show or not log for each sql query
spring.jpa.show-sql = true

# Hibernate ddl auto (create, create-drop, update)
spring.jpa.hibernate.ddl-auto = update

# Naming strategy
spring.jpa.hibernate.naming-strategy = org.hibernate.cfg.ImprovedNamingStrategy

# Allows Hibernate to generate SQL optimized for a particular DBMS
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5Dialect

# The SQL dialect makes Hibernate generate better SQL for the chosen database
#spring.datasource.url=jdbc:h2:mem:test;DB_CLOSE_DELAY=- 1;DB_CLOSE_ON_EXIT=FALSE
#spring.datasource.driverClassName=org.h2.Driver
#spring.datasource.username=sa
#spring.datasource.password=
#spring.h2.console.enabled=true



@Repository
=================

::It is the Interface that has the spring JPA data CRUD Respository.
 
