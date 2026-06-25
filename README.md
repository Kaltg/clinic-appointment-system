# Clinic Appointment & Patient Record System

The Clinic Appointment & Patient Record System is a web‑based healthcare management application developed using Spring Boot. The system allows patients to book appointments, doctors to manage medical records and prescriptions, and administrators to manage users and system operations securely through JWT‑based authentication and role‑based access control.
##Group Members:
1.Eisha Gieder
2.Kalkidan Tadesse
## Backend Tech Stack
| Technology | Purpose |
|------------|---------|
| Java | Programming Language |
| Spring Boot | Backend Framework |
| Spring Security | Authentication & Authorization |
| JWT | Secure Authentication |
| Spring Data JPA | Database Access |
| Hibernate | ORM |
| Flyway | Database Migration |
| H2 | Development Database |
| PostgreSQL | Production Database |
| Maven | Build Tool |
| Swagger/OpenAPI | API Documentation |
| Docker | Deployment |

## Frontend Tech Stack
| Technology | Purpose |
|-----------|---------|
| HTML5 | Page Structure |
| CSS3 | Styling |
| JavaScript | Client-side Logic |
| Fetch API | API Communication |

## Features
- **Appointment Scheduling** – create, view, and manage patient appointments.
- **Doctor & Patient Management** – CRUD operations for doctors, patients, and medical records.
- **Secure Authentication** – JWT‑based authentication with role‑based access control.
- **RESTful API** – backend services exposed via clean, documented endpoints (Swagger UI available).
- **Responsive Front‑end Dashboard** – static HTML/JS UI for administrators and patients.
- **Docker Configuration** – ready‑to‑run containers for easy deployment.

## Quick Start (Local Development)
1. **Prerequisites**
   - Java 21 (or compatible JDK)
   - Maven 3.9+ (or Gradle if you prefer)
   - Docker (optional, for containerised run)
2. **Clone the repository**
   ```bash
   git clone https://github.com/Kaltg/clinic-appointment-system.git
   cd clinic-appointment-system
   ```
3. **Build the project**
   ```bash
   mvn clean install   # or ./gradlew build
   ```
4. **Run the application**
   ```bash
   mvn spring-boot:run   # or java -jar target/*.jar
   ```
   The API will be available at `http://localhost:8080/api/` and Swagger UI at `http://localhost:8080/swagger-ui.html`.
5. **Docker (optional)**
   ```bash
   docker compose up --build
   ```
   This will start the app along with a PostgreSQL database.

## Branch Overview
- `main` – stable production‑ready code.
- Feature branches (`feature/*`) – each implements a specific module (e.g., `feature/security-jwt-rbac`, `feature/doctor-management`).
- `test/testing-quality-improvements` – testing utilities and quality enhancements.
- `docs/project-documentation` – additional documentation.
- `deployment/docker-configuration` – Docker/Compose files.


