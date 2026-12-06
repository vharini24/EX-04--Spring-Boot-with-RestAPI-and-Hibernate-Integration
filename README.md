# Exp_04_Spring-Boot-REST-API-and-Hibernate-Integration

## AIM

To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it through REST APIs.

## ALGORITHM

1. **Create a Spring Boot Project**
   - Select Maven and Java using Spring Initializr.
   - Add the following dependencies:
     - Spring Web
     - Spring Data JPA
     - H2 Database

2. **Configure application.properties**
   - Configure the H2 database connection.
   - Enable Hibernate auto DDL.
   - Enable SQL query logging.

3. **Create Movie Entity**
   - Create a `Movie` class annotated with `@Entity`.
   - Define fields: `id`, `title`, `genre`, `year`, and `rating`.
   - Use `@Id` and `@GeneratedValue` for the primary key.

4. **Create MovieRepository**
   - Extend `JpaRepository<Movie, Long>`.
   - Use built-in methods for database operations.

5. **Create MovieController**
   - Define REST endpoints using `@RestController`.
   - Implement GET, POST, PUT, and DELETE operations.

6. **Run and Test the Application**
   - Run the Spring Boot application.
   - Test the REST APIs using Postman.

## PROGRAM CODE

### Project Structure

```text
movie-api/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── DemoApplication.java
│       │       ├── model/
│       │       │   └── Movie.java
│       │       ├── repository/
│       │       │   └── MovieRepository.java
│       │       └── controller/
│       │           └── MovieController.java
│       └── resources/
│           └── application.properties
└── pom.xml
```

### 1. pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.2</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>movie-api</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Spring Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Data JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- H2 Database -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

### 2. application.properties

```properties
spring.datasource.url=jdbc:h2:mem:moviedb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

### 3. Movie.java (Entity Class)

**Location:** `model/Movie.java`

```java
package com.example.demo.model;

import jakarta.persistence.*;

@Entity
public class Movie {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String genre;
    private int year;
    private double rating;

    // Getters and Setters

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getGenre() {
        return genre;
    }

    public void setGenre(String genre) {
        this.genre = genre;
    }

    public int getYear() {
        return year;
    }

    public void setYear(int year) {
        this.year = year;
    }

    public double getRating() {
        return rating;
    }

    public void setRating(double rating) {
        this.rating = rating;
    }
}
```

### 4. MovieRepository.java

**Location:** `repository/MovieRepository.java`

```java
package com.example.demo.repository;

import com.example.demo.model.Movie;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository extends JpaRepository<Movie, Long> {

}
```

### 5. MovieController.java

**Location:** `controller/MovieController.java`

```java
package com.example.demo.controller;

import com.example.demo.model.Movie;
import com.example.demo.repository.MovieRepository;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/movies")
public class MovieController {

    @Autowired
    private MovieRepository repo;

    // Get All Movies
    @GetMapping
    public List<Movie> getAllMovies() {
        return repo.findAll();
    }

    // Get Movie By ID
    @GetMapping("/{id}")
    public ResponseEntity<Movie> getMovieById(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    // Add Movie
    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        return repo.save(movie);
    }

    // Update Movie
    @PutMapping("/{id}")
    public ResponseEntity<Movie> updateMovie(
            @PathVariable Long id,
            @RequestBody Movie movieDetails) {

        return repo.findById(id).map(movie -> {
            movie.setTitle(movieDetails.getTitle());
            movie.setGenre(movieDetails.getGenre());
            movie.setYear(movieDetails.getYear());
            movie.setRating(movieDetails.getRating());

            return ResponseEntity.ok(repo.save(movie));
        }).orElse(ResponseEntity.notFound().build());
    }

    // Delete Movie
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteMovie(@PathVariable Long id) {
        return repo.findById(id).map(movie -> {
            repo.delete(movie);
            return ResponseEntity.ok().<Void>build();
        }).orElse(ResponseEntity.notFound().build());
    }
}
```

### 6. DemoApplication.java (Main Class)

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## API TESTING

**Base URL:** `http://localhost:8080/movies`

| HTTP Method | Endpoint | Operation |
|---|---|---|
| POST | `/movies` | Add a movie |
| GET | `/movies` | Retrieve all movies |
| GET | `/movies/1` | Retrieve movie by ID |
| PUT | `/movies/1` | Update movie details |
| DELETE | `/movies/1` | Delete a movie |

### Sample JSON – POST Request

```json
{
    "title": "Interstellar",
    "genre": "Sci-Fi",
    "year": 2014,
    "rating": 8.7
}
```

### Sample JSON – PUT Request

```json
{
    "title": "Interstellar",
    "genre": "Science Fiction",
    "year": 2014,
    "rating": 9.0
}
```

### H2 Database Console

Open:

`http://localhost:8080/h2-console`

Connection details:

- JDBC URL: `jdbc:h2:mem:moviedb`
- Username: `sa`
- Password: Leave blank

Execute the following SQL query to view the movie records:

```sql
SELECT * FROM MOVIE;
```

### Output

#### POST Request in postman
<img width="739" height="455" alt="image" src="https://github.com/user-attachments/assets/22d31c8a-0ac6-4088-a196-82a3dd380c9f" />

### GET Request in postman
<img width="740" height="562" alt="image" src="https://github.com/user-attachments/assets/33901b28-d0f6-446d-8fd3-e93f8df0b1f5" />

### PUT Request in postman
<img width="749" height="462" alt="image" src="https://github.com/user-attachments/assets/88bb699e-f3c2-4cca-bfbc-3a5acafa141b" />

### DELETE Request in postman
<img width="754" height="298" alt="image" src="https://github.com/user-attachments/assets/c542f9ba-9b90-4adc-9781-123d31537ccd" />

### h2-console
<img width="578" height="285" alt="image" src="https://github.com/user-attachments/assets/f6472761-83d4-4190-83d9-56e6038127cb" />


## RESULT

Thus, a Spring Boot application was successfully developed to store and retrieve movie details using Hibernate ORM, Spring Data JPA, H2 Database, and REST APIs.
