# 🚀 Playwright Automation Portfolio

**Playwright · TypeScript · Test Automation · Framework Engineering · API Automation · Database Validation · CI/CD**

A curated portfolio of **Playwright and TypeScript automation frameworks** demonstrating modern test automation engineering practices, scalable framework architecture, UI/E2E automation, API automation, database validation, reusable test components, test data management, reporting, cross-browser execution, and CI/CD readiness.

This portfolio showcases my progression from **UI automation to framework engineering, API automation, and database-level validation**.

---

## 👨‍💻 About

This repository serves as an index of my Playwright automation projects.

Each project focuses on a different area of automation engineering:

- 🏗️ Automation framework architecture
- 🎭 UI and end-to-end testing
- 🔌 API automation and REST API validation
- 🧩 Software design patterns
- 🧪 Reusable Page, Component, and API objects
- 🔄 Playwright Fixtures and Dependency Injection
- 🗄️ MySQL database automation and validation
- 📊 SQL and relational data verification
- 🌐 Cross-browser execution
- 📦 Test data management
- 📈 HTML and Allure reporting
- 🧹 Code quality with ESLint and Prettier
- 🔄 CI/CD automation

The goal is to demonstrate not only **how to write Playwright tests**, but also how to design automation frameworks that are **maintainable, reusable, scalable, and CI/CD-ready**.

---

# 🛠️ Technology Stack

| **Category** | **Technologies** |
|---|---|
| Automation | Playwright |
| Language | TypeScript |
| Runtime | Node.js |
| UI Automation | Page Object Model, Component Object Model |
| API Automation | REST API, Playwright APIRequest |
| Framework Architecture | Fixtures, Dependency Injection, Builder, Factory, Repository, Strategy |
| Database | MySQL |
| Database Driver | `mysql2/promise` |
| SQL | CRUD, SELECT, JOINs, Aggregations, Transactions |
| API Under Test | ReqRes |
| Test Data | JSON, Data Factory, Dynamic Test Data, Faker |
| Configuration | Environment-based Configuration, dotenv |
| Code Quality | ESLint, Prettier |
| Browsers | Chromium, Firefox, WebKit |
| Reporting | Playwright HTML Report, Allure |
| CI/CD | GitHub Actions |
| Version Control | Git / GitHub |

---

# 📚 Featured Projects

| **Project** | **Description** | **Key Concepts** | **Repository** |
|---|---|---|---|
| 🏗️ **Playwright Design Patterns Framework** | Enterprise-style Playwright framework demonstrating scalable automation architecture and software design patterns | Component Model, Builder, Smart Locator, Dependency Injection, Strategy, Repository, Factory | [View Repository](https://github.com/SangamnathIngalalli/playwright-test-automation) |
| 🛒 **Playwright NopCommerce Framework** | Production-style UI automation framework for the NopCommerce demo application | POM, Fixtures, JSON Test Data, Data Factory, Multi-Browser, Reporting | [View Repository](https://github.com/SangamnathIngalalli/playwright-nopcommerce-framework) |
| 🔌 **Playwright ReqRes API Automation** | Enterprise-style API test automation framework using Playwright + TypeScript with feature-based vertical-slice architecture | REST API, CRUD, API Clients, Fixtures, Builders, Seeding, Auth, Type Safety, Allure, ESLint, Prettier, CI/CD | [View Repository](https://github.com/SangamnathIngalalli/playwright-reqres-api-tests) |
| 🗄️ **Playwright TypeScript MySQL Automation** | Database automation framework validating MySQL connectivity, CRUD operations, SQL queries, relationships, joins, and transactions | MySQL, SQL, CRUD, Foreign Keys, JOINs, Transactions, Connection Pooling, Database Validation | [View Repository](https://github.com/SangamnathIngalalli/playwright-typescript-mysql-automation) |

---

# 🏗️ Portfolio Architecture

The projects demonstrate different layers of an automation ecosystem:

```text
                         Playwright Automation Portfolio
                                      │
                ┌─────────────────────┼─────────────────────┐
                │                     │                     │
                ▼                     ▼                     ▼
        UI Automation          API Automation       Database Automation
                │                     │                     │
                ▼                     ▼                     ▼
           NopCommerce             ReqRes                 MySQL
                │                     │                     │
                ▼                     ▼                     ▼
         Page Objects          API Clients               CRUD
         Test Data             Fixtures                  SQL Queries
         Reporting             Builders                  JOINs
         Browsers              Seeding                   Transactions
                │                     │                     │
                └─────────────────────┼─────────────────────┘
                                      ▼
                         Scalable Test Automation
                                      │
                                      ▼
                                  CI/CD Ready
```

---

# 1️⃣ Playwright Design Patterns Framework

## 🔗 Repository

https://github.com/SangamnathIngalalli/playwright-test-automation

## Overview

An enterprise-style Playwright framework designed to demonstrate how software engineering design patterns can be applied to modern test automation.

The project focuses on building reusable automation components and separating test logic from framework infrastructure.

## Key Implementation

- Page Object Model
- Component Object Model
- Base Page
- Custom Fixtures
- Dependency Injection
- Builder Pattern
- Factory Pattern
- Repository Pattern
- Strategy Pattern
- Smart Locator Utility
- Wait Utility
- Environment Strategy
- Data Loader
- GitHub Actions
- HTML Reporting

## Concepts Demonstrated

- Reusable Page Objects
- Component Reusability
- Dependency Injection using Playwright Fixtures
- Data Builders
- Environment Configuration
- Smart Locator Strategy
- JSON Test Data
- Multi-tab Testing
- Cross-browser Execution
- CI/CD Integration
- Automated Reporting

### Engineering Focus

**Framework Architecture → Design Patterns → Reusability → Maintainability → CI/CD**

---

# 2️⃣ Playwright NopCommerce Framework

## 🔗 Repository

https://github.com/SangamnathIngalalli/playwright-nopcommerce-framework

## Overview

A production-style Playwright automation framework built for the NopCommerce demo application.

The project demonstrates reusable UI automation architecture using Page Objects, custom fixtures, external test data, browser configuration, and reporting.

## Key Implementation

- Page Object Model
- Base Page
- Custom Fixtures
- JSON Test Data
- Test Data Factory
- Environment Configuration
- Browser Configuration
- HTML Reporting
- Allure Reporting

## Automated Scenarios

- Landing Page Validation
- Login Automation
- Forgot Password Workflow
- Dynamic Test Data Generation
- Cross-browser Execution
- Multi-environment Execution

## Engineering Focus

**UI Automation → Reusable Components → Test Data → Cross-browser Testing → Reporting**

---

# 3️⃣ Playwright ReqRes API Automation

## 🔗 Repository

https://github.com/SangamnathIngalalli/playwright-reqres-api-tests

## Overview

An enterprise-style **Playwright + TypeScript API test automation framework** built around a **feature-based vertical-slice architecture**.

The framework exercises the public **ReqRes API** with CRUD coverage for users and authentication coverage for login.

The architecture keeps feature-specific API clients, builders, fixtures, seeders, types, and tests together while moving only genuinely reusable functionality into a shared layer.

## Why Feature-Based Architecture?

Instead of organizing the framework only by technical layers, the project groups automation code by **business feature**.

Each feature owns the components required to test it end-to-end.

### Benefits

- New features can be added without modifying unrelated features
- Feature-specific code remains easy to discover
- Shared code stays generic and reusable
- API clients, test data builders, fixtures, seeders, types, and tests remain co-located
- The architecture scales naturally as API coverage grows

## Project Structure

```text
playwright-reqres-api-tests/
│
├── .github/workflows/          # GitHub Actions CI workflow
├── config/                     # Environment configuration
│
├── features/
│   ├── auth/                   # Login API feature
│   │   ├── clients/
│   │   ├── fixtures/
│   │   ├── types/
│   │   └── tests/
│   │
│   └── users/                  # User CRUD feature
│       ├── builders/
│       ├── clients/
│       ├── fixtures/
│       ├── seeding/
│       ├── types/
│       └── tests/
│
├── shared/
│   ├── auth/                   # Token/session management
│   ├── base/                   # Base API client
│   ├── constants/              # Endpoints and HTTP status codes
│   ├── types/                  # Shared API response types
│   └── utils/                  # Generic test-data utilities
│
├── specs/                      # Markdown test plans
├── test-results/               # Generated Playwright results
├── allure-results/             # Raw Allure results
├── allure-report/              # Generated Allure HTML report
├── .env.example                # Environment variable template
├── eslint.config.js            # ESLint configuration
├── .prettierrc.json            # Prettier configuration
├── playwright.config.ts        # Playwright configuration
├── tsconfig.json               # TypeScript configuration
└── package.json                # Dependencies and scripts
```

## Shared Framework Layer

The `shared/` directory contains only functionality that can be reused across multiple features.

### Base API Client

The base API client centralizes HTTP communication and common request configuration.

It is responsible for:

- GET requests
- POST requests
- PUT requests
- DELETE requests
- Authorization headers
- API key headers
- Common request handling

Feature-specific API clients extend the base client rather than calling Playwright's request methods directly.

### Token Manager

A singleton token manager handles authentication and caches the bearer token for reuse across API requests.

This avoids repeatedly authenticating for every request that requires a token.

### Constants

Shared typed constants provide:

- API endpoint definitions
- HTTP status codes

This avoids magic strings and numbers inside tests.

### Test Data Utilities

Reusable utilities generate dynamic test data such as:

- Full names
- Email addresses
- Job titles
- Passwords
- UUIDs

---

## Users Feature

The Users feature provides full CRUD API coverage.

### Components

| **Component** | **Responsibility** |
|---|---|
| Builder | Creates user request payloads with reusable/random defaults |
| API Client | Encapsulates create, read, update, and delete API operations |
| Fixture | Injects the API client into Playwright tests |
| Seeder | Creates known test data for dependent scenarios |
| Types | Defines user request and response contracts |
| Tests | Validates CRUD behavior and HTTP responses |

### CRUD Coverage

```text
CREATE
  │
  ▼
POST /api/users
  │
  ▼
READ
  │
  ▼
GET /api/users/{id}
  │
  ▼
UPDATE
  │
  ▼
PUT /api/users/{id}
  │
  ▼
DELETE
  │
  ▼
DELETE /api/users/{id}
```

---

## Authentication Feature

The Auth feature validates the login endpoint.

### Coverage

- Valid login request
- HTTP 200 response validation
- Token presence validation
- Authentication client abstraction
- Fixture-based dependency injection

The authentication feature is intentionally kept smaller because login has a fixed request shape and does not require user-data builders or seeders.

---

## API Automation Capabilities

This project demonstrates:

- REST API automation
- CRUD testing
- Authentication testing
- Request/response validation
- HTTP status validation
- Typed request and response models
- API client abstraction
- Playwright Fixtures
- Dependency Injection
- Builder Pattern
- Test data generation
- API seeding
- Environment configuration
- Shared base client architecture
- Feature-based architecture
- Allure reporting
- ESLint
- Prettier
- GitHub Actions

## Engineering Focus

**REST API → Feature Architecture → API Clients → Fixtures → Builders → Seeding → Validation → Reporting → CI/CD**

---

# 4️⃣ Playwright TypeScript MySQL Automation

## 🔗 Repository

https://github.com/SangamnathIngalalli/playwright-typescript-mysql-automation

## Overview

A Playwright + TypeScript database automation framework demonstrating how automated tests can connect directly to **MySQL**, execute SQL operations, and validate database state.

The project goes beyond UI-only automation by validating the **data layer and relational database behavior** using Playwright's test runner and assertions.

## Database Capabilities

- MySQL connectivity
- Connection pooling
- CRUD operations
- Parameterized queries
- SELECT queries
- Aggregate functions
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- Simulated FULL OUTER JOIN
- Primary Keys
- Foreign Keys
- Unique Constraints
- Indexes
- Transactions
- COMMIT
- ROLLBACK
- SAVEPOINT
- Referential integrity

The framework uses `mysql2/promise` for database connectivity and Playwright `expect()` assertions for automated database validation.

## Test Suites

```text
tests/
│
├── connection.spec.ts
│   └── MySQL connection validation
│
├── crud.spec.ts
│   └── INSERT → SELECT → UPDATE → DELETE
│
├── select.spec.ts
│   └── SELECT queries and aggregate functions
│
├── joins.spec.ts
│   └── Relational JOIN validation
│
└── transactions.spec.ts
    └── COMMIT / ROLLBACK / SAVEPOINT
```

## Database Structure

```text
Departments
     │
     ▼
Employees

Customers ─────────┐
                   │
                   ▼
                 Orders
                   ▲
                   │
Products ──────────┘
```

The project includes relational tables for:

- Departments
- Employees
- Customers
- Products
- Orders

## Engineering Focus

**Playwright → TypeScript → MySQL → SQL Validation → Relational Integrity → Transaction Testing**

---

# 🧩 Design Patterns & Framework Concepts

The portfolio demonstrates several software engineering concepts commonly used when designing maintainable automation frameworks.

### Page Object Model

Encapsulates page-specific locators and actions so tests remain readable and maintainable.

### Component Object Model

Extracts reusable UI components and avoids duplicating common UI interactions.

### Builder Pattern

Provides a flexible approach for creating complex test data and request objects.

### Factory Pattern

Centralizes object and test-data creation.

### Repository Pattern

Separates data-access operations from test logic.

### Strategy Pattern

Allows different implementation strategies to be selected based on environment or execution requirements.

### Dependency Injection

Uses Playwright Fixtures to inject reusable framework dependencies into tests.

### Smart Locator Strategy

Centralizes locator handling to improve resilience and reduce duplicated locator logic.

### Feature-Based Architecture

Groups API automation code by feature rather than technical layer, keeping each feature's clients, builders, fixtures, types, seeders, and tests together.

---

# 🧪 Testing Capabilities

Across the portfolio, the frameworks demonstrate:

- UI Testing
- API Testing
- End-to-End Testing
- Functional Testing
- Regression Testing
- REST API Testing
- CRUD Validation
- Authentication Testing
- Request/Response Validation
- Cross-browser Testing
- Multi-tab Testing
- Database Testing
- SQL Validation
- Relational Integrity Testing
- Transaction Testing
- Dynamic Test Data
- Environment-based Testing
- Parallel Test Execution
- Automated Reporting

---

# 🗄️ Database Automation

The MySQL project extends Playwright automation beyond the browser layer.

```text
                     Test Scenario
                          │
                          ▼
                    Playwright Test
                          │
                ┌─────────┴─────────┐
                ▼                   ▼
           Application           MySQL
            Validation         Validation
                │                   │
                ▼                   ▼
             UI State           Data State
                │                   │
                └─────────┬─────────┘
                          ▼
                    Test Assertion
```

This allows automation to validate both:

> **"Did the application behave correctly?"**

and

> **"Was the expected data persisted correctly?"**

---

# 🔌 API Automation

The ReqRes API project extends the portfolio into the service/API layer.

```text
                    API Test Scenario
                           │
                           ▼
                    Playwright Test
                           │
                ┌──────────┴──────────┐
                ▼                     ▼
          Feature Client         Shared Layer
                │                     │
                ▼                     ▼
        Request / Response       Auth / Config
          Validation             Constants / Utils
                │                     │
                └──────────┬──────────┘
                           ▼
                     Test Assertion
```

The API framework demonstrates how to keep API tests maintainable by separating:

**Test Intent → Feature Client → Shared HTTP Infrastructure → Test Data → Assertions**

---

# 📊 Reporting

The portfolio includes reporting capabilities such as:

- Playwright HTML Reports
- Allure Reports
- Execution logs
- Test result analysis
- CI/CD execution reporting

The ReqRes API project additionally uses Allure to generate a stakeholder-friendly view of API test execution.

---

# 🌐 Browser & Environment Support

The UI automation frameworks are designed to support:

### Browsers

- Chromium
- Firefox
- WebKit

### Environments

- Local
- Configurable test environments
- Environment-driven execution
- CI/CD environments

API projects use environment variables for configuration such as API base URLs, authentication credentials, and API keys.

---

# 🔄 CI/CD

The portfolio includes CI/CD-ready automation practices using GitHub Actions.

Typical execution flow:

```text
Git Push / Pull Request
          │
          ▼
   GitHub Actions
          │
          ▼
 Install Dependencies
          │
          ▼
Install Playwright Browsers
          │
          ▼
 Run Automated Tests
          │
          ▼
 Generate Reports
          │
          ▼
 Publish Test Results
```

The ReqRes API framework also demonstrates CI execution with environment secrets for API configuration.

---

# 📦 Test Data Management

The frameworks demonstrate multiple approaches to test data management:

- JSON test data
- External test data
- Data factories
- Fluent builders
- Dynamic test data generation
- Faker-generated data
- API seed data
- Environment variables
- Database seed data

This keeps test logic separate from test data and makes the frameworks easier to maintain.

---

# 📈 Learning Journey

My automation engineering journey can be represented as:

```text
Playwright Fundamentals
          │
          ▼
Page Object Model
          │
          ▼
Base Page
          │
          ▼
Fixtures
          │
          ▼
Test Data Management
          │
          ▼
Environment Configuration
          │
          ▼
Cross-browser Testing
          │
          ▼
Reporting
          │
          ▼
Component Object Model
          │
          ▼
Builder Pattern
          │
          ▼
Factory / Repository Patterns
          │
          ▼
Dependency Injection
          │
          ▼
Smart Locators
          │
          ▼
API Automation
          │
          ▼
Feature-Based API Architecture
          │
          ▼
API Clients / Fixtures / Builders
          │
          ▼
Authentication & CRUD Validation
          │
          ▼
Database Automation
          │
          ▼
SQL & Relational Validation
          │
          ▼
Transaction Testing
          │
          ▼
CI/CD Automation
          │
          ▼
Scalable Test Automation Engineering
```

---

# 🎯 Skills Demonstrated

### Automation

- Playwright
- TypeScript
- Node.js
- UI Automation
- API Automation
- REST API Testing
- End-to-End Testing
- Database Automation

### Framework Engineering

- Page Object Model
- Component Object Model
- Base Page
- Base API Client
- Custom Fixtures
- Dependency Injection
- Builder Pattern
- Factory Pattern
- Repository Pattern
- Strategy Pattern
- Feature-Based Architecture
- Smart Locator Design

### API Testing

- REST API
- CRUD Testing
- Authentication
- Request/Response Validation
- HTTP Status Validation
- API Client Abstraction
- API Test Data Builders
- API Seeding
- Typed API Contracts
- Environment Configuration

### Database

- MySQL
- SQL
- CRUD
- SELECT Queries
- Aggregate Functions
- JOINs
- Primary Keys
- Foreign Keys
- Constraints
- Indexes
- Transactions
- COMMIT / ROLLBACK / SAVEPOINT
- Connection Pooling
- Parameterized Queries

### Test Engineering

- Test Data Management
- Dynamic Test Data
- Environment Configuration
- Cross-browser Testing
- Parallel Execution
- Multi-tab Testing
- Wait Strategies
- Data Validation
- Relational Integrity Validation

### DevOps & Reporting

- Git
- GitHub
- GitHub Actions
- CI/CD
- ESLint
- Prettier
- Playwright HTML Reports
- Allure Reports

---

# 🏆 Key Achievements

- ✅ Built multiple Playwright automation frameworks using TypeScript
- ✅ Applied software design patterns to test automation
- ✅ Developed reusable Page and Component Object architectures
- ✅ Developed reusable API client architecture
- ✅ Implemented Dependency Injection using Playwright Fixtures
- ✅ Implemented Builder, Factory, Repository, and Strategy patterns
- ✅ Implemented feature-based vertical-slice API architecture
- ✅ Created reusable test data management solutions
- ✅ Implemented API authentication and CRUD validation
- ✅ Implemented API request/response and HTTP status validation
- ✅ Implemented environment-driven test execution
- ✅ Supported Chromium, Firefox, and WebKit
- ✅ Implemented HTML and Allure reporting
- ✅ Added ESLint and Prettier for code quality
- ✅ Built CI/CD-ready automation architecture
- ✅ Extended Playwright automation into database validation
- ✅ Implemented MySQL CRUD and SQL validation
- ✅ Validated relational database relationships and foreign keys
- ✅ Automated JOIN and aggregate query validation
- ✅ Implemented transaction testing with COMMIT, ROLLBACK, and SAVEPOINT
- ✅ Applied connection pooling and parameterized database queries

---

# 🗂️ Portfolio at a Glance

| **Area** | **Demonstrated** |
|---|---|
| Playwright | ✅ |
| TypeScript | ✅ |
| Node.js | ✅ |
| UI Automation | ✅ |
| API Automation | ✅ |
| REST API Testing | ✅ |
| E2E Automation | ✅ |
| Page Object Model | ✅ |
| Component Model | ✅ |
| Base API Client | ✅ |
| Custom Fixtures | ✅ |
| Dependency Injection | ✅ |
| Builder Pattern | ✅ |
| Factory Pattern | ✅ |
| Repository Pattern | ✅ |
| Strategy Pattern | ✅ |
| Feature-Based Architecture | ✅ |
| Test Data Management | ✅ |
| Cross-browser Testing | ✅ |
| Database Automation | ✅ |
| MySQL | ✅ |
| SQL Validation | ✅ |
| CRUD Testing | ✅ |
| JOIN Testing | ✅ |
| Transaction Testing | ✅ |
| Authentication Testing | ✅ |
| Allure Reporting | ✅ |
| HTML Reporting | ✅ |
| ESLint | ✅ |
| Prettier | ✅ |
| GitHub Actions | ✅ |
| CI/CD | ✅ |

---

# 📬 Contact

### GitHub

https://github.com/SangamnathIngalalli

### LinkedIn

https://linkedin.com/in/sangamnath-ingalalli

---

## ⭐ Portfolio

If you find these Playwright automation projects useful, feel free to explore the repositories, star the projects, and connect with me.

**Thank you for visiting my Playwright Automation Portfolio! 🚀**

---

**Built with:** Playwright · TypeScript · Node.js · REST API · ReqRes · MySQL · GitHub Actions · Allure
