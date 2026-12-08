# MiniShop – Full-Stack E-commerce Platform

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![React](https://img.shields.io/badge/Frontend-React-blue)
![Spring Boot](https://img.shields.io/badge/Backend-Spring%20Boot-green)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 1. Project Overview

MiniShop is a full-stack e-commerce platform designed to provide a secure, responsive and user-friendly online shopping experience.

The project is collaboratively developed by two developers to demonstrate practical software engineering skills, full-stack development, system architecture, database design, automated testing, DevOps and professional GitHub collaboration.

The application follows a three-tier architecture with a modular monolithic backend, ensuring maintainability, scalability and separation of concerns.

**Project Status:** In Development

**Target Release:** v1.0.0

## 2. Project Objectives

- Develop a portfolio-ready full-stack e-commerce application.
- Implement secure authentication and role-based authorization.
- Design and develop RESTful APIs.
- Apply software engineering principles and design patterns.
- Implement relational database management.
- Practise GitHub collaboration and peer code reviews.
- Implement automated testing and CI/CD pipelines.
- Containerize and deploy the application.
- Demonstrate professional software development practices.

## 3. Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React | User interface development |
| TypeScript | Type-safe programming |
| Vite | Build tool |
| Tailwind CSS | Responsive UI styling |
| React Router | Client-side routing |
| Zustand | Client state management |
| TanStack Query | Server state management |
| Axios | HTTP communication |
| Vitest | Unit testing |
| React Testing Library | Component testing |

### Backend

| Technology | Purpose |
|---|---|
| Java | Backend programming language |
| Spring Boot | Backend framework |
| Spring Security | Authentication and authorization |
| JWT | Token-based authentication |
| Spring Data JPA | Data access |
| Hibernate | Object-relational mapping |
| Maven | Dependency management |
| Jakarta Validation | Input validation |
| Swagger / OpenAPI | API documentation |
| JUnit | Unit testing |
| Mockito | Mocking dependencies |

### Database

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database |
| Flyway | Database migrations |
| pgAdmin | Database administration |

### DevOps and Development Tools

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code management |
| GitHub Projects | Project management |
| GitHub Actions | CI/CD |
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| Postman | API testing |
| IntelliJ IDEA | Backend development |
| VS Code | Frontend development |
| Figma | UI/UX design |

## 4. System Architecture

The application follows a three-tier architecture with a modular monolithic backend.

    ┌──────────────────────────────────┐
    │       Customer / Administrator   │
    └────────────────┬─────────────────┘
                     │
    ┌────────────────▼─────────────────┐
    │        Presentation Tier         │
    │                                  │
    │ React + TypeScript + Tailwind CSS │
    │ Zustand + TanStack Query         │
    └────────────────┬─────────────────┘
                     │
                REST API / JSON
                     │
    ┌────────────────▼─────────────────┐
    │        Application Tier          │
    │                                  │
    │       Java + Spring Boot         │
    │       Spring Security + JWT      │
    │                                  │
    │ Controller → Service → Repository│
    └────────────────┬─────────────────┘
                     │
                JPA / Hibernate
                     │
    ┌────────────────▼─────────────────┐
    │            Data Tier             │
    │                                  │
    │           PostgreSQL             │
    │             Flyway               │
    └──────────────────────────────────┘

### Architectural Principles

- Three-tier architecture
- Modular monolithic architecture
- Monorepo repository structure
- Separation of concerns
- SOLID principles
- Dependency injection
- RESTful API design
- Feature-based frontend organization
- Package-by-feature backend organization
- Layered backend modules

## 5. Project Directory Structure

    mini-ecommerce/
    │
    ├── frontend/
    │   ├── public/
    │   ├── src/
    │   │   ├── assets/
    │   │   ├── components/
    │   │   ├── features/
    │   │   │   ├── auth/
    │   │   │   ├── products/
    │   │   │   ├── cart/
    │   │   │   ├── checkout/
    │   │   │   ├── orders/
    │   │   │   ├── wishlist/
    │   │   │   ├── reviews/
    │   │   │   └── admin/
    │   │   ├── pages/
    │   │   ├── layouts/
    │   │   ├── hooks/
    │   │   ├── services/
    │   │   ├── stores/
    │   │   ├── types/
    │   │   ├── utils/
    │   │   ├── routes/
    │   │   ├── App.tsx
    │   │   └── main.tsx
    │   ├── tests/
    │   ├── package.json
    │   ├── tsconfig.json
    │   ├── vite.config.ts
    │   └── Dockerfile
    │
    ├── backend/
    │   ├── src/
    │   │   ├── main/
    │   │   │   ├── java/com/minishop/
    │   │   │   │   ├── auth/
    │   │   │   │   ├── user/
    │   │   │   │   ├── product/
    │   │   │   │   ├── category/
    │   │   │   │   ├── cart/
    │   │   │   │   ├── order/
    │   │   │   │   ├── inventory/
    │   │   │   │   ├── review/
    │   │   │   │   ├── wishlist/
    │   │   │   │   ├── config/
    │   │   │   │   ├── security/
    │   │   │   │   ├── exception/
    │   │   │   │   └── MiniShopApplication.java
    │   │   │   └── resources/
    │   │   │       ├── db/migration/
    │   │   │       ├── application.yml
    │   │   │       └── application-dev.yml
    │   │   └── test/
    │   ├── pom.xml
    │   └── Dockerfile
    │
    ├── database/
    │   ├── seed/
    │   └── README.md
    │
    ├── docs/
    │   ├── architecture/
    │   ├── requirements/
    │   ├── database/
    │   ├── api/
    │   └── ui-ux/
    │
    ├── .github/
    │   ├── ISSUE_TEMPLATE/
    │   │   ├── bug_report.md
    │   │   ├── feature_request.md
    │   │   └── development_task.md
    │   ├── workflows/
    │   │   ├── frontend-ci.yml
    │   │   └── backend-ci.yml
    │   └── PULL_REQUEST_TEMPLATE.md
    │
    ├── docker-compose.yml
    ├── .env.example
    ├── .gitignore
    ├── CONTRIBUTING.md
    ├── LICENSE
    └── README.md

### Backend Module Structure

Each backend business module follows a layered architecture.

Example: Product Module

    product/
    ├── controller/
    │   └── ProductController.java
    ├── service/
    │   └── ProductService.java
    ├── repository/
    │   └── ProductRepository.java
    ├── entity/
    │   └── Product.java
    ├── dto/
    │   ├── ProductRequest.java
    │   └── ProductResponse.java
    └── mapper/
        └── ProductMapper.java

### Directory Responsibilities

| Directory | Responsibility |
|---|---|
| frontend/ | React frontend application |
| backend/ | Spring Boot backend application |
| database/ | Database seed data and documentation |
| docs/ | Project and technical documentation |
| .github/ | GitHub templates and CI/CD workflows |
| docker-compose.yml | Container orchestration |
| .env.example | Environment configuration template |
| CONTRIBUTING.md | Development and contribution guidelines |

## 6. Planned Features

### Authentication and Authorization

- [ ] User registration
- [ ] User login
- [ ] JWT authentication
- [ ] Password hashing
- [ ] Role-based access control
- [ ] Protected routes
- [ ] Logout functionality

### Product Management

- [ ] Product catalogue
- [ ] Product details
- [ ] Product creation
- [ ] Product updates
- [ ] Product deletion
- [ ] Category management
- [ ] Product search
- [ ] Filtering and sorting
- [ ] Pagination

### Shopping Cart

- [ ] Add products to cart
- [ ] Remove products from cart
- [ ] Update quantities
- [ ] Calculate total price
- [ ] Persistent shopping cart
- [ ] Stock validation

### Checkout and Order Management

- [ ] Customer information
- [ ] Delivery information
- [ ] Checkout validation
- [ ] Simulated payment processing
- [ ] Order placement
- [ ] Order confirmation
- [ ] Order history
- [ ] Order cancellation
- [ ] Order status tracking

### Inventory Management

- [ ] Stock management
- [ ] Automatic stock updates
- [ ] Low-stock alerts
- [ ] Out-of-stock handling
- [ ] Inventory monitoring

### Administration Dashboard

- [ ] Product management
- [ ] Category management
- [ ] Customer management
- [ ] Order management
- [ ] Sales analytics
- [ ] Revenue statistics
- [ ] Inventory monitoring

### Customer Engagement

- [ ] Customer profiles
- [ ] Wishlist
- [ ] Product ratings
- [ ] Product reviews

### DevOps and Quality Assurance

- [ ] Unit testing
- [ ] Integration testing
- [ ] API documentation
- [ ] Docker configuration
- [ ] GitHub Actions
- [ ] Cloud deployment
- [ ] Security testing

## 7. Database Design

The planned database includes the following entities:

| Entity | Purpose |
|---|---|
| Users | Customer and administrator accounts |
| Roles | User authorization |
| Categories | Product classification |
| Products | Product information |
| Inventory | Product stock management |
| Carts | Customer shopping carts |
| CartItems | Products within shopping carts |
| Orders | Customer orders |
| OrderItems | Products within orders |
| Payments | Simulated payment records |
| Reviews | Product reviews and ratings |
| Wishlists | Customer wishlists |
| WishlistItems | Products within wishlists |
| Addresses | Customer delivery addresses |

Database schema changes will be managed through Flyway migrations.

## 8. Getting Started

### Prerequisites

- Git
- Node.js LTS
- npm
- Java 21
- Maven
- PostgreSQL
- Docker and Docker Compose
- Visual Studio Code
- IntelliJ IDEA

### Clone the Repository

    git clone https://github.com/piragatheesan/mini-ecommerce.git

    cd mini-ecommerce

### Frontend Setup

    cd frontend

    npm install

    npm run dev

### Backend Setup

    cd backend

    mvn spring-boot:run

### Docker Setup

    docker compose up --build

### Planned Local Services

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui/index.html |
| PostgreSQL | localhost:5432 |

These commands and services will become available once the relevant project setup tasks have been completed.

## 9. Environment Configuration

Environment variables will be managed through local configuration files and deployment environment settings.

The repository will include an `.env.example` file documenting the required variables.

Sensitive information, including database passwords, JWT secrets and API credentials, must never be committed to GitHub.

## 10. Development Team

| Developer | GitHub Username | Role |
|---|---|---|
| Developer 1 | [piragatheesan](https://github.com/piragatheesan) | Full-Stack Developer |
| Developer 2 | [kajanrix200-lang](https://github.com/kajanrix200-lang) | Full-Stack Developer |

Both developers are responsible for frontend development, backend development, testing, documentation and code reviews.

## 11. Task Allocation

| Module | Primary Developer | Reviewer |
|---|---|---|
| Authentication | piragatheesan | kajanrix200-lang |
| Product Management | kajanrix200-lang | piragatheesan |
| Shopping Cart | piragatheesan | kajanrix200-lang |
| Order Management | kajanrix200-lang | piragatheesan |
| Admin Dashboard | piragatheesan | kajanrix200-lang |
| Inventory Management | kajanrix200-lang | piragatheesan |
| Customer Profiles | piragatheesan | kajanrix200-lang |
| Reviews and Wishlist | kajanrix200-lang | piragatheesan |
| Database Design | Both | Both |
| Testing | Both | Both |
| CI/CD | Both | Both |
| Deployment | Both | Both |

## 12. GitHub Development Workflow

All development activities must follow the agreed workflow.

1. Create a GitHub issue.
2. Define acceptance criteria.
3. Assign the issue to a developer.
4. Update the local main branch.
5. Create a feature branch.
6. Implement the assigned task.
7. Test the implementation.
8. Commit the changes.
9. Push the feature branch.
10. Create a pull request.
11. Request a peer code review.
12. Resolve review feedback.
13. Merge the approved pull request.
14. Close the associated issue.

Direct pushes to the main branch are prohibited under the team development policy.

## 13. Branch Naming Convention

| Branch Type | Example |
|---|---|
| Main | main |
| Feature | feature/15-user-authentication |
| Bug Fix | fix/21-cart-calculation |
| Documentation | docs/1-update-readme |
| Refactoring | refactor/25-product-service |
| Testing | test/30-order-service |
| Maintenance | chore/5-project-setup |
| Hotfix | hotfix/35-login-error |

## 14. Commit Message Convention

The project follows Conventional Commits.

| Prefix | Purpose |
|---|---|
| feat | New feature |
| fix | Bug fix |
| docs | Documentation changes |
| style | Code formatting |
| refactor | Code restructuring |
| test | Testing changes |
| chore | Maintenance |
| ci | CI/CD configuration |
| build | Build configuration |
| perf | Performance improvements |

Examples:

    feat: implement user authentication
    fix: resolve cart quantity calculation
    docs: update system architecture
    test: add product service unit tests
    ci: configure backend build workflow

## 15. Issue Management

Every feature, bug or improvement must be recorded as a GitHub issue.

Each issue must include:

- Clear title
- Description
- Acceptance criteria
- Assignee
- Relevant labels
- Priority
- Dependencies, where applicable

### Issue Labels

| Label | Purpose |
|---|---|
| enhancement | New functionality |
| bug | Software defect |
| frontend | Frontend development |
| backend | Backend development |
| database | Database-related task |
| documentation | Documentation |
| testing | Quality assurance |
| security | Security improvement |
| devops | Infrastructure and deployment |
| good first issue | Beginner-friendly task |
| high-priority | Urgent task |
| help wanted | Assistance required |

## 16. Pull Request Guidelines

Every pull request must contain:

- Clear title
- Summary of changes
- Related GitHub issue
- Implementation details
- Testing information
- Screenshots for UI changes
- Assigned reviewer

Use the following keyword to automatically close the associated issue when merged into the default branch:

    Closes #ISSUE_NUMBER

Every pull request must receive approval from the other developer before merging.

## 17. Code Review Checklist

- [ ] Code meets acceptance criteria.
- [ ] Code follows project architecture.
- [ ] Code is readable and maintainable.
- [ ] Naming conventions are followed.
- [ ] Input validation is implemented.
- [ ] Exceptions are handled appropriately.
- [ ] No sensitive information is exposed.
- [ ] Relevant tests are included.
- [ ] Existing functionality is not broken.
- [ ] Documentation is updated.
- [ ] CI checks pass.

## 18. Testing Strategy

| Testing Type | Technology |
|---|---|
| Frontend unit testing | Vitest |
| Component testing | React Testing Library |
| Backend unit testing | JUnit |
| Dependency mocking | Mockito |
| Backend integration testing | Spring Boot Test |
| API testing | Postman |
| Manual testing | Browser and API validation |

All critical business logic must be tested before release.

## 19. CI/CD Strategy

GitHub Actions will be used to automate:

- Frontend dependency installation
- TypeScript validation
- Frontend testing
- Frontend build
- Backend compilation
- Backend testing
- Docker image builds
- Deployment workflows

Pull requests should pass the required automated checks before merging.

## 20. Development Roadmap

| Sprint | Deliverables | Status |
|---|---|---|
| Sprint 0 | Planning, architecture and project setup | In Progress |
| Sprint 1 | Authentication and authorization | Pending |
| Sprint 2 | Product and category management | Pending |
| Sprint 3 | Shopping cart and checkout | Pending |
| Sprint 4 | Order and inventory management | Pending |
| Sprint 5 | Admin dashboard and customer features | Pending |
| Sprint 6 | Testing and security improvements | Pending |
| Sprint 7 | Docker, CI/CD and deployment | Pending |
| Release v1.0.0 | Portfolio-ready application | Pending |

## 21. Definition of Done

A development task is considered complete when:

- All acceptance criteria are satisfied.
- Code follows the agreed architecture.
- Relevant tests have been implemented.
- Automated checks have passed.
- Documentation has been updated.
- The pull request has been reviewed and approved.
- Changes have been merged into the main branch.
- The associated GitHub issue has been closed.

## 22. Project Documentation

The project will maintain the following documentation:

- Software Requirements Specification (SRS)
- Technical Architecture Document
- Entity Relationship Diagram (ERD)
- API Documentation
- UI/UX Designs
- Testing Documentation
- Deployment Guide
- User Guide
- Contribution Guidelines

## 23. Portfolio Deliverables

- [ ] Fully functional e-commerce application
- [ ] Public GitHub repository
- [ ] Professional commit history
- [ ] Reviewed pull requests
- [ ] GitHub project board
- [ ] System architecture diagram
- [ ] Database ER diagram
- [ ] API documentation
- [ ] Automated test suite
- [ ] Docker configuration
- [ ] CI/CD pipeline
- [ ] Live application demonstration
- [ ] Project demonstration video
- [ ] Individual contribution documentation

## 24. Future Enhancements

- Payment gateway integration
- Email notifications
- Product recommendation system
- Redis caching
- Advanced sales analytics
- Cloud object storage
- OAuth authentication
- Multi-vendor support
- Mobile application
- Application monitoring

## 25. Repository Links

- [Source Code](https://github.com/piragatheesan/mini-ecommerce)
- [Issues](https://github.com/piragatheesan/mini-ecommerce/issues)
- [Pull Requests](https://github.com/piragatheesan/mini-ecommerce/pulls)
- [GitHub Projects](https://github.com/piragatheesan/mini-ecommerce/projects)
- [GitHub Actions](https://github.com/piragatheesan/mini-ecommerce/actions)

## 26. License

This project is licensed under the MIT License. See the LICENSE file for more information.

## 27. Disclaimer

MiniShop is a collaborative software engineering portfolio project. Payment processing is simulated, and real financial transactions are not supported in the initial release.

The architecture, features and directory structure described in this README represent the planned implementation and will be updated as development progresses.

---

**MiniShop – Designed, developed and maintained collaboratively by piragatheesan and kajanrix200-lang.**

Built to demonstrate professional software engineering, full-stack development and collaborative development practices.
