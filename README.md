<div align="center">

# Wassim Lahdoudi

### Software Engineer · Java / Spring Boot / React

Building secure, maintainable web applications with a strong focus on backend engineering, clean architecture and reliable APIs.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Wassim%20Lahdoudi-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/wassim-lahdoudi)
[![Email](https://img.shields.io/badge/Email-wassim16lahdoudi%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:wassim16lahdoudi@gmail.com)

📍 Oujda, Morocco · Open to opportunities in Morocco, internationally, and remote

</div>

---

## About me

I'm a **Software Engineer specialized in Java, Spring Boot and React**, graduated in Computer Engineering in 2026.

During my final-year internship at **SIN-ONE in Rabat**, I contributed to **Polysco**, an academic management platform. My main contribution focused on its **Identity & Access Management (IAM)** module: secure authentication, user lifecycle management, role-based authorization, React administration interfaces and integration with a microservices environment.

I particularly enjoy backend challenges involving **application architecture, security, relational data, transactions and automated testing**.

- 🔭 **FlowTrack v1.0.0** — a released project and issue management platform with a prefilled Docker demo
- 🧩 Interested in **backend architecture, API design and application security**
- 🧪 Working with **JUnit, Mockito, MockMvc and Testcontainers**
- 🔐 Experience with **Spring Security, Keycloak, OAuth2/OIDC, JWT and RBAC**
- 🌍 Arabic: native · French: fluent · English: professional

## Tech stack

### Backend

![Java](https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=000000)

### Data & Security

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2%20%2F%20OIDC-3C3C3D?style=flat-square)

### Engineering tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square)

## Featured projects

### [FlowTrack](https://github.com/wassim48/flowtrack) — Collaborative issue and sprint tracker

**Java 21 · Spring Boot 4.2 · React / TypeScript · PostgreSQL · Kafka · Redis · Keycloak**

I built FlowTrack as a modular monolith with project permissions, a Kanban board, sprint planning, and live updates. A transactional outbox keeps ticket writes and pending events in one PostgreSQL transaction. Redis caches board reads and PostgreSQL serves them if Redis is unavailable.

- [Release v1.0.0](https://github.com/wassim48/flowtrack/releases/tag/v1.0.0) · [Demo walkthrough](https://github.com/wassim48/flowtrack/blob/main/docs/demo.md#video-walkthrough) — follow Alice and Bob as they assign and move a ticket from separate browser sessions.
- [Kafka recovery test](https://github.com/wassim48/flowtrack/blob/main/backend/flowtrack-api/src/test/java/com/flowtrack/events/OutboxIntegrationTest.java) — pauses the broker, checks that the ticket still commits, then verifies delivery of the same event IDs and duplicate-safe processing.
- [GitHub Actions](https://github.com/wassim48/flowtrack/actions) — backend integration tests with Testcontainers, browser tests with Playwright, and container scans.

### Internship & job finder — Intelligent recruitment platform (team PFA, 2025)

**Spring Boot · React · PostgreSQL · Python / Flask · Redis**

A web platform connecting candidates and recruiters around job and internship opportunities.

- Candidate and recruiter profiles, offer search, filters, and saved offers.
- PostgreSQL full-text search and filtering to help candidates find relevant opportunities.
- Python/Flask recommendation service that ranks offers according to candidate profiles, integrated with the web application.
- Redis caching of recommendation results to reduce repeated computations.

The project was developed as a team during my engineering studies. The frontend and backend source repositories are private.

### [Cabs](https://github.com/wassim48/cabs) — Backend contribution to a team project

**Java · Spring Boot · Spring Data JPA**

A platform for managing practices and appointments. My backend contributions included ratings by practice, account information updates and password changes. The fork also contains account-endpoint authorization hardening and regression tests.

- [Ratings implementation](https://github.com/wassim48/cabs/commit/9a6b6d4bbf4028083c6394fb32e30f276940b44d)
- [Account management contribution](https://github.com/wassim48/cabs/commit/d2828244403a4ab2c55c7db9c849ade8b90333d1)
- [Security and runtime maintenance](https://github.com/wassim48/cabs/commit/7faed7ef036e0cb8da5a890ff5b3fd55795c7b9d)

## Additional repository contributions

The following forks document smaller maintenance and security improvements.

| Repository | Scope of contribution |
| --- | --- |
| [CRM application](https://github.com/wassim48/Application-CRM) | Symfony application configuration and dependency maintenance, including externalization of the application key. [Commit](https://github.com/wassim48/Application-CRM/commit/ffcc8fc5b3fbf9da6f0c94339f83995d6003a585) |
| [Employee management platform](https://github.com/wassim48/Plateforme-de-gestion-des-employ-s) | Java database configuration and sign-in hardening, with updated local setup documentation. [Commit](https://github.com/wassim48/Plateforme-de-gestion-des-employ-s/commit/7f763a341c2aaee2bc31ff0da4c218586e3ee228) |
| [E-learning platform](https://github.com/wassim48/Plateforme-e-learning) | Java application database configuration and authentication maintenance. [Commit](https://github.com/wassim48/Plateforme-e-learning/commit/a8c40a55bb5596fed8dc640ae8e0458084b7899e) |

## Professional experience

### SIN-ONE · Full Stack Java / React — Final-year internship
**Rabat, Morocco · Feb 2026 – Jun 2026**

Contributed to **Polysco**, an academic management platform:

- Developed the **IAM module** with Java 21, Spring Boot 3, JPA/Hibernate and PostgreSQL for administrators, teachers, partners, roles and permissions
- Implemented **transactional PostgreSQL–OpenLDAP synchronization** for user lifecycle operations, preserving consistency on partial failures
- Integrated **Keycloak + OpenLDAP SSO** with OAuth2 Authorization Code + PKCE, TOTP-based MFA, JWT and RBAC
- Built React administration interfaces with search, combined filters and **center-scoped access control**, also enforced server-side
- Integrated the IAM service into a Spring Cloud environment with **Gateway, Eureka, Config Server and Resilience4J**, and consumed Kafka events to provision student identities in LDAP
- Validated REST endpoints, authentication flows, authorization rules and DB/LDAP synchronization with Postman

## Education

**Computer Engineering Degree** · EHEI, Oujda · 2023–2026  
**BTS — Computer Systems & Networks** · Lycée Technique Maghreb Arabi, Oujda · 2021–2023

---

<div align="center">

### Let's connect

I'm interested in **Junior Java / Spring Boot / Full Stack opportunities**.

[LinkedIn](https://linkedin.com/in/wassim-lahdoudi) · [Email](mailto:wassim16lahdoudi@gmail.com)

</div>
