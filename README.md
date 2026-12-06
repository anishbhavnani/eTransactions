# eTransactions - Spring Boot & Angular Full-Stack Deployment

## 🎯 Project Overview

**Full-stack Java/Angular application demonstrating production-ready deployment architecture** - Spring Boot backend packaged with Angular frontend as a single deployable artifact (JAR/WAR).

## 🏷️ Functional Area
**Enterprise Application Development | Full-Stack Deployment | DevOps & CI/CD**

## 🛠️ Technical Competencies Demonstrated

| Category | Technologies & Skills |
|----------|----------------------|
| **Backend** | Spring Boot, Spring Framework, Spring Security, JPA/Hibernate |
| **Frontend** | Angular, TypeScript, HTML5, CSS3, Bootstrap |
| **Build & Deploy** | Maven, Single-artifact deployment, Static resource serving |
| **Testing** | JUnit, Integration Testing |
| **Logging & Monitoring** | SLF4J, Logback, Spring Boot Actuator |
| **Dependencies** | Jakarta EE, Apache Commons, AOP Alliance |

## 🏗️ Architecture Highlights

```
┌─────────────────────────────────────┐
│        Single Deployable JAR        │
├──────────────────┬──────────────────┤
│  Spring Boot     │  Angular SPA     │
│  (API Layer)     │  (Static Assets) │
└──────────────────┴──────────────────┘
```

- **Unified Build Process**: Maven handles both Java compilation and Angular build via frontend-maven-plugin
- **Static Resource Optimization**: Angular assets served directly from Spring Boot classpath
- **Environment Configuration**: Profile-based config (dev, staging, prod)
- **Security Ready**: CORS, CSRF, JWT-ready structure

## 📁 Project Structure

```
eTransactions/
├── src/
│   ├── main/
│   │   ├── java/           # Spring Boot application
│   │   ├── resources/      # Config, static assets (Angular dist)
│   │   └── webapp/         # Web descriptors (if WAR)
│   └── test/               # Unit & integration tests
├── pom.xml                 # Maven build with frontend plugin
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- **JDK 11+** (tested on 17/21)
- **Maven 3.8+**
- **Node.js 18+** & **npm 9+** (for frontend build)

### Build & Run
```bash
# Full build (backend + frontend)
mvn clean package

# Run executable JAR
java -jar target/eTransactions-*.jar

# Access: http://localhost:8080
```

### Development Mode
```bash
# Terminal 1: Backend with hot reload
mvn spring-boot:run

# Terminal 2: Frontend dev server
cd src/main/angular && npm start
```

## 📦 Deployment Strategies

| Environment | Method |
|-------------|--------|
| **Local/Dev** | `mvn spring-boot:run` |
| **Container** | `Dockerfile` → `docker build -t etransactions .` |
| **Cloud** | AWS Elastic Beanstalk, Azure App Service, GCP Cloud Run |
| **Kubernetes** | Helm chart / K8s manifests |
| **Traditional** | WAR → Tomcat/Jetty |
