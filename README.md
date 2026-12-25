# TOMATO — Food Delivery & Dining Application

**Tagline:** Every Bite, A Better Experience.

TOMATO is an academic food-delivery and dining platform project. It contains a responsive HTML/CSS/vanilla-JavaScript frontend prototype and a Java Spring Boot + MySQL backend starter.

## Technology
- Frontend: HTML5, CSS3, vanilla JavaScript
- Backend: Java 17+, Spring Boot 3.4.5, Spring Web, Spring Data JPA
- Database: MySQL Community Edition
- Build: Maven
- Tools: Eclipse IDE, Git and GitHub

All development tools listed are free/open source. Local development can be completed without paid services. Free cloud hosting has provider quotas and availability limits.

## Project structure
```
TOMATO/
├── index.html
├── images/
├── backend/
│   ├── pom.xml
│   └── src/main/
├── docs/TOMATO_SYSTEM_DESIGN.md
└── presentation/TOMATO_Professor_Presentation.html
```

## Current implementation status
- Existing frontend: customer-facing prototype and local demo interactions.
- Backend starter: health check, restaurant catalogue read endpoints and food catalogue read endpoints.
- Database: MySQL connection configuration and starter entities for restaurants and foods.
- Not implemented yet: secure login, role authorization, persistent cart, order placement/tracking, live delivery dispatch, real payments, and restaurant/rider/admin write workflows.

Do not describe simulated frontend behavior as a live production service.

## Run backend locally
1. Install JDK 17+ and MySQL Community Server.
2. Create database: `CREATE DATABASE tomato_live_db;`
3. Configure `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` if needed.
4. From `backend/` run `mvn spring-boot:run`.
5. Test `GET http://localhost:8080/api/health`, `/api/restaurants` and `/api/foods`.

The starter uses Hibernate schema update for learning. Use Flyway migrations before production.

## Documentation
- [System Design Document](docs/TOMATO_SYSTEM_DESIGN.md)
- [Professor Presentation (HTML slides)](presentation/TOMATO_Professor_Presentation.html)
- [Backend setup guide](backend/README.md)

## Free-cost statement
Java, Spring Boot, Maven, MySQL Community Server, Eclipse and Git are free/open source. Local development is free. No provider can guarantee unlimited permanent free cloud hosting. Real payment, SMS, maps, email and AI services may require paid usage, so the academic prototype should simulate them.

## Security warning
The backend starter is educational and currently has no authentication or authorization. Never use real customer data or expose privileged operations publicly until Spring Security, BCrypt password hashing, role checks, ownership checks, HTTPS and secret management are added.

## Food image note
Sample image assets should be reviewed for dish accuracy and licensing before public or commercial use.
