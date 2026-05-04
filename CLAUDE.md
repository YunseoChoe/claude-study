# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run Commands

```bash
# Build the project
./gradlew build

# Run the application
./gradlew bootRun

# Run all tests
./gradlew test

# Run a single test class
./gradlew test --tests "com.back.study.StudyApplicationTests"

# Clean build artifacts
./gradlew clean
```

## Tech Stack

- **Spring Boot 4.0.6** with Gradle (Kotlin DSL), Java 25
- **Spring Security** — authentication/authorization layer
- **Spring Web MVC** — servlet-based controllers
- **Thymeleaf** — server-side HTML templating (with Spring Security extras for `sec:` dialect)
- **Lombok** — compile-time annotation processor; use `@Data`, `@Builder`, etc. freely

## Architecture

Standard layered Spring Boot MVC application with server-side rendering:

- `src/main/java/com/back/study/` — application source root (`com.back.study` package)
  - `StudyApplication.java` — `@SpringBootApplication` entry point
- `src/main/resources/templates/` — Thymeleaf HTML templates
- `src/main/resources/static/` — static assets (CSS, JS, images)
- `src/main/resources/application.yaml` — application configuration (currently minimal; app name: `study`)
- `src/test/java/com/back/study/` — tests (JUnit Jupiter / JUnit Platform)

Spring Security is on the classpath and will auto-configure with default settings (form login, all paths protected) until explicitly configured via a `SecurityFilterChain` bean.
