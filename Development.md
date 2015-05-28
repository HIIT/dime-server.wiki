DiMe server is developed in Java using the
[Spring framework][spring], specifically we are using
[Spring Boot][boot] which provides easy auto-configuration.

To start developing you just need the code, the Java 7 JDK (or newer)
and you favourite text editor. Just typing `make` in the command line
will run `gradle` which downloads any Java requirements, including
Spring framework.

# Directory structure:

## `config/`

- `application.properties`, various [config options documented in the README][1]

## `doc/`

Various bits and pieces of "documentation". Most documentation should
be here in the github wiki.


## `src/main/`

The source code for the main server application.

### `resources/templates`

HTML files for the web dashboard

### `java/fi/hiit/dime/`

Java source code, main application and controllers. Contains:

- `Application.java`, which is the main class that starts the whole
  server application.
- `AppConfig.java`
- `SearchQuery.java`
- `WebSecurityConfig.java`

The Controller classes respond to HTTP requests:

- `ApiController.java`
- `DataController.java`, for uploading data items
- `AnswerController.java`
- `WebController.java`

#### `answer/`
Classes for answers, i.e. feature extraction side

#### `authentication/`

#### `data/`
Classes for data types that are stored in DiMe. Current proposal for data class hierarchy (some of these are not yet implemented in code) can be found here: <https://github.com/HIIT/dime-server/raw/master/doc/dimedata.png>.

#### `database/`
Classes for interfacing with the database (mongodb)

#### `util/`


## `src/test/`

Unit tests... or should be.  You can run them with:

    make test

[spring]: http://spring.io/
[boot]: http://projects.spring.io/spring-boot/
[1]: https://github.com/HIIT/dime-server/blob/master/README.md#configure
