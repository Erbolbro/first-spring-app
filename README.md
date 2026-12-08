# First Spring Boot Application

## About the Project

This project was developed as part of Exercise 16 — First Two Spring Framework Apps at Vistula University.

The main purpose of this project is to learn the fundamentals of Spring Boot, HTTP requests, MVC architecture, and dynamic web content using Thymeleaf.

## Technologies Used

- Java 21
- Spring Boot
- Spring Web
- Spring MVC
- Thymeleaf
- Lombok
- Maven
- HTML5
- Embedded Tomcat

## Features

- Handling HTTP GET requests.
- Returning a simple text response.
- Rendering dynamic HTML pages using Thymeleaf.
- Passing request parameters from the URL.
- Transferring data from the controller to the view.
- Displaying the Vistula University logo.
- Supporting default and personalized greetings.

## Project Structure

```text
first-spring-app/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── pl.edu.vistula.firstspringapp/
│   │   │       ├── controller/
│   │   │       │   └── HelloController.java
│   │   │       └── FirstSpringAppApplication.java
│   │   └── resources/
│   │       ├── screenshots/
│   │       │   ├── hello.png
│   │       │   ├── greeting-default.png
│   │       │   └── greeting.png
│   │       ├── static/
│   │       │   └── images/
│   │       │       └── vistulaUniversity-logo.jpg
│   │       ├── templates/
│   │       │   └── greeting.html
│   │       └── application.properties
│   └── test/
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Returns a simple welcome message |
| GET | `/greeting` | Displays the default greeting |
| GET | `/greeting?name=Vistula` | Displays a personalized greeting |

## How to Run

1. Clone the repository.
2. Open the project in IntelliJ IDEA.
3. Make sure Java 21 is installed.
4. Load the Maven dependencies.
5. Run `FirstSpringAppApplication.java`.
6. Open the following URL in your browser:

   http://localhost:8080

### Run with Maven

Windows:

```bash
.\mvnw.cmd spring-boot:run
```

Linux or macOS:

```bash
./mvnw spring-boot:run
```

## Screenshots and Use Cases

### 1. Home Page

**Endpoint:** `GET /`

**URL:** http://localhost:8080/

The application returns a simple text response from the Spring controller.

**Result:**

Hello Vistula, in my first Spring controller.

![Home Page](first-spring-app/src/main/resources/screenshots/hello.png)

---

### 2. Default Greeting

**Endpoint:** `GET /greeting`

**URL:** http://localhost:8080/greeting

When no name parameter is provided, the application displays the default greeting using a Thymeleaf template.

**Result:**

- Hello, world!
- Welcome to my first Spring Boot application.
- Vistula University logo.

![Default Greeting](first-spring-app/src/main/resources/screenshots/greeting-default.png)

---

### 3. Personalized Greeting

**Endpoint:** `GET /greeting?name=Vistula`

**URL:** http://localhost:8080/greeting?name=Vistula

The application receives the name parameter from the URL and passes it to the Thymeleaf template to display a personalized greeting.

**Result:**

- Hello, Vistula!
- Welcome to my first Spring Boot application.
- Vistula University logo.

![Personalized Greeting](first-spring-app/src/main/resources/screenshots/greeting.png)
## Learning Outcomes

During this laboratory exercise, I learned how to:

- Create and configure a Spring Boot application.
- Work with HTTP requests and controllers.
- Understand the MVC architectural pattern.
- Use Spring annotations such as `@Controller`, `@GetMapping`, `@ResponseBody`, and `@RequestParam`.
- Work with Thymeleaf templates.
- Pass request parameters to a controller.
- Transfer data from a controller to a view.
- Display static resources in a web application.
- Test application endpoints using a web browser.
- Document application use cases using screenshots.

## Author

**Erbol Ulanov**
- Student ID: 74918
- Course: Java Programming
- Assignment:Task 1