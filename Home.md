Setting up Heroku

Do not use any SQL or PostGreSQL reserved keywords for your table or field names. So User and Role should be saved in tables called appUser and appRole.
Use @Table and @Column annotations to make these settings in your Spring Boot Application

```java
@Entity
@Table(name="APPUSER")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private long id;

    @Column(name = "app_email", nullable = false)
    private String email;

    @Column(name = "app_password")
    private String password;

    @Column(name="app_first_name")
    private String firstName;

```


Once you deploy your site to Heroku you need to provision a database
Log in to Heroku at the browser and navigate to the app settings:
https://data.heroku.com/datastores

For some reason it seems that you always need to reset hte database for PostgreSQL to work - even the first time.
----

You can interact locally with the database using the heroku CLI or you can use PGAdmin
To view all the tables:
```cmd
\dt *.* 
```

You can also run sql from the CLI once you're connected to the database.


