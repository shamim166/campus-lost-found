# FindBack — Campus Lost & Found Management System

A campus platform for reporting and finding lost belongings, built as a University Design Patterns Lab project.

> 📖 **Full documentation lives in [`campus-lost-found/README.md`](campus-lost-found/README.md)** — features, architecture, design patterns, setup, and deployment.

## What it does

- Report lost items (with photo, urgency flag, and reward)
- Report found items with automatic matching
- Browse & search by category, location, date, or keyword
- Smart match notifications for lost item owners
- User dashboard, My Reports, and an admin panel

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3.2.5, Spring MVC, Spring Security + BCrypt |
| Frontend | Thymeleaf, Bootstrap 5 |
| Data | Spring Data JPA + Hibernate, PostgreSQL 16 |
| Build | Maven |
| Deployment | Render |

## Design Patterns demonstrated

Singleton, Factory Method, Decorator, Strategy, and Observer — see the full README for details.

## Run it

```bash
cd campus-lost-found
mvn spring-boot:run
```

Open http://localhost:8080. Set `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` for your PostgreSQL database — see the full README for details.
