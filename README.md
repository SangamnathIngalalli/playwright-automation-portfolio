# 🚀 Playwright Automation Engineering Portfolio

**Senior QA Automation Engineer | Playwright | TypeScript | UI | API | Database | CI/CD**

A professional portfolio showcasing hands-on experience in **test automation, framework engineering, API automation, database validation, reporting, and CI/CD** using Playwright and TypeScript.

The projects focus on **automation engineering and framework design** across UI, API, and database layers, with emphasis on maintainability, reusability, clean architecture, scalability, reporting, and CI/CD.

---

# ⭐ Featured Projects

| Project | Focus | Technologies |
|---|---|---|
| 🥇 [**Playwright Test Automation**](https://github.com/SangamnathIngalalli/playwright-test-automation) | Modern UI automation framework and Playwright engineering | Playwright, TypeScript, POM, Components, Fixtures, Builders, Smart Locators, CI |
| 🏢 [**Enterprise Playwright Automation Framework**](https://github.com/SangamnathIngalalli/playwright-enterprise-automation-framework) | Enterprise UI automation framework and architecture | Playwright, TypeScript, POM, Fixtures, Winston, Allure, GitHub Actions |
| 🔌 [**Playwright ReqRes API Automation**](https://github.com/SangamnathIngalalli/playwright-reqres-api-tests) | REST API automation and feature-based framework design | Playwright, TypeScript, REST API, Fixtures, Builders, Allure |
| 🗄️ [**Playwright TypeScript MySQL Automation**](https://github.com/SangamnathIngalalli/playwright-typescript-mysql-automation) | Database automation and SQL validation | Playwright, TypeScript, MySQL, SQL, mysql2 |

---

# 🥇 1. Playwright Test Automation

### 🔗 Repository

[**playwright-test-automation**](https://github.com/SangamnathIngalalli/playwright-test-automation)

### 📌 Overview

A modern, TypeScript-based **Playwright UI test automation framework** designed for readability, scalability, maintainability, and CI execution.

The framework demonstrates practical automation engineering patterns including:

- Page Object Model
- Component Object Model
- Custom Playwright Fixtures
- Dependency Injection
- Environment-driven configuration
- Test Data Management
- Data Builders
- Self-healing / fallback locator strategy
- Reusable utilities
- Parallel execution
- HTML reporting
- Trace, video, and screenshot support
- CI/CD integration

### 🛠️ Key Features

- 🎭 Playwright + TypeScript
- 🏗️ Clean Page Object Model
- 🧩 Component Object Model
- 🔧 Custom Playwright Fixtures
- 💉 Dependency Injection through Fixtures
- 🌍 Environment-based configuration
- 🧪 Data-driven testing
- 🏭 Test Data Builder Pattern
- 🧠 Smart / fallback locator strategy
- ⏱️ Reusable wait utilities
- 🔄 Parallel test execution
- 📊 Playwright HTML Reports
- 🔍 Trace support
- 📸 Screenshots and videos
- 🔄 CI/CD-ready architecture

### 🏗️ Architecture

```text
                         Playwright Test Automation
                                      │
                     ┌────────────────┼────────────────┐
                     │                │                │
                     ▼                ▼                ▼
                  Tests          Custom Fixtures    Test Data
                     │                │                │
                     │                ▼                ▼
                     │          Dependency         JSON / Builders
                     │           Injection
                     │                │
                     ▼                ▼
                Page Objects ── Components
                     │
                     ▼
              Base Page Object
                     │
                     ▼
               Utility Layer
          ┌──────────┼──────────┐
          ▼          ▼          ▼
     SmartLocator  WaitUtils   Config
                     │
                     ▼
               Playwright Engine
                     │
                     ▼
              Reports / Traces
                     │
                     ▼
                  CI/CD
```

### 🎯 Engineering Value

This project demonstrates the ability to build a **maintainable Playwright automation framework** rather than simply creating isolated test scripts.

It focuses on reusable architecture, clean test design, centralized configuration, typed test data, fixtures, and practical automation engineering patterns.

---

# 🏢 2. Enterprise Playwright Automation Framework

### 🔗 Repository

[**playwright-enterprise-automation-framework**](https://github.com/SangamnathIngalalli/playwright-enterprise-automation-framework)

### 📌 Overview

A scalable, production-oriented **Enterprise Playwright Automation Framework** built using Playwright and TypeScript.

The framework demonstrates:

- Clean Architecture
- Separation of Concerns
- Enterprise Page Object Model
- Page Manager Pattern
- Custom Fixtures
- Hooks
- Reusable Utilities
- Centralized Configuration
- Professional Logging
- Enterprise Reporting
- Cross-Browser Execution
- Parallel Execution
- CI/CD Integration

### 🛠️ Key Features

- Enterprise Page Object Model
- Page Manager Design Pattern
- Custom Playwright Fixtures
- Test Hooks
- Smoke Test Suite
- Sanity Test Suite
- Regression Test Suite
- Cross-Browser Execution
- Parallel Execution
- JSON-Driven Test Data
- Environment Configuration
- Winston Logging
- Playwright HTML Reports
- Allure Reports
- JSON Reports
- JUnit XML Reports
- GitHub Actions CI/CD

### 🏗️ Architecture

```text
Test Suites
     │
     ▼
Fixtures & Hooks
     │
     ▼
Page Manager
     │
     ▼
Page Objects
     │
     ▼
Reusable Utilities
     │
     ├── Logger
     ├── Config
     └── Test Data
     │
     ▼
Playwright Engine
     │
     ▼
Reports & CI/CD
```

### 🎯 Engineering Value

Demonstrates the ability to design a **team-friendly, scalable automation framework** rather than building isolated test scripts.

---

# 🔌 3. Playwright ReqRes API Automation

### 🔗 Repository

[**playwright-reqres-api-tests**](https://github.com/SangamnathIngalalli/playwright-reqres-api-tests)

### 📌 Overview

An enterprise-style **Playwright + TypeScript API automation framework** using a feature-based vertical-slice architecture.

The framework validates REST API functionality including:

- User CRUD operations
- Authentication
- Request validation
- Response validation
- HTTP status validation

### 🛠️ Key Features

- REST API Automation
- Playwright APIRequest
- API Client Abstraction
- CRUD Testing
- Authentication Testing
- Typed Request / Response Models
- Custom Fixtures
- Dependency Injection
- Builder Pattern
- API Test Data Generation
- API Seeding
- Environment Configuration
- Allure Reporting
- ESLint
- Prettier
- GitHub Actions

### 🏗️ Architecture

```text
Feature
   │
   ├── Tests
   ├── API Client
   ├── Fixtures
   ├── Builders
   ├── Seeders
   └── Types
          │
          ▼
     Shared Layer
          │
     ┌────┼─────┐
     ▼    ▼     ▼
   Auth  Base  Utils
        Client
          │
          ▼
       ReqRes API
```

### 🎯 Engineering Value

Demonstrates API automation with clean separation between **test cases, API clients, test data, fixtures, builders, and shared infrastructure**.

---

# 🗄️ 4. Playwright TypeScript MySQL Automation

### 🔗 Repository

[**playwright-typescript-mysql-automation**](https://github.com/SangamnathIngalalli/playwright-typescript-mysql-automation)

### 📌 Overview

A Playwright + TypeScript database automation framework for validating **MySQL data, SQL queries, relational integrity, and transactions**.

### 🛠️ Key Features

- MySQL Connectivity
- Connection Pooling
- Parameterized Queries
- CRUD Operations
- SELECT Queries
- Aggregate Functions
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- Simulated FULL OUTER JOIN
- Primary Keys
- Foreign Keys
- Constraints
- Indexes
- Transactions
- COMMIT
- ROLLBACK
- SAVEPOINT
- Referential Integrity

### 🏗️ Database Validation

```text
Playwright Test
      │
      ▼
Database Client
      │
      ▼
     MySQL
      │
 ┌────┼─────────────┐
 ▼    ▼             ▼
CRUD SQL Queries Transactions
 │    │             │
 └────┴─────────────┘
          │
          ▼
    Data Validation
```

### 🎯 Engineering Value

Demonstrates the ability to validate both **application behavior and backend data integrity**.

---

# 🧩 Core Automation Skills

## 🎭 UI Automation

- Playwright
- TypeScript
- Page Object Model
- Component Object Model
- Page Manager Pattern
- Custom Fixtures
- Dependency Injection
- Hooks
- Cross-Browser Testing
- Parallel Execution
- Smoke Testing
- Sanity Testing
- Regression Testing
- Multi-Environment Testing
- Smart / Fallback Locators

## 🔌 API Automation

- REST API Testing
- Playwright APIRequest
- CRUD Testing
- Authentication
- Request / Response Validation
- HTTP Status Validation
- API Client Design
- API Fixtures
- Builders
- Seeders
- Typed API Contracts
- Feature-Based Architecture

## 🗄️ Database Automation

- MySQL
- SQL
- CRUD Validation
- SELECT Queries
- Aggregate Functions
- JOINs
- Foreign Keys
- Constraints
- Indexes
- Transactions
- COMMIT / ROLLBACK / SAVEPOINT
- Connection Pooling
- Parameterized Queries

## 🏗️ Framework Engineering

- Clean Architecture
- Separation of Concerns
- Dependency Injection
- Page Object Model
- Component Object Model
- Builder Pattern
- Factory Pattern
- Repository Pattern
- Strategy Pattern
- Feature-Based Architecture
- Reusable Utilities
- Test Data Management
- Environment Configuration

## 🔄 CI/CD & Quality

- Git
- GitHub
- GitHub Actions
- CI/CD Pipelines
- ESLint
- Prettier
- Winston
- Allure
- Playwright HTML Reports
- JSON Reports
- JUnit XML Reports
- Trace Viewer
- Screenshots
- Video Recording

---

# 🏗️ Automation Architecture

The portfolio demonstrates automation across the complete application stack:

```text
                    Automation Engineering
                              │
             ┌────────────────┼────────────────┐
             │                │                │
             ▼                ▼                ▼
       UI Automation     API Automation   Database Automation
             │                │                │
             ▼                ▼                ▼
        Playwright          REST API            MySQL
             │                │                │
             └────────────────┼────────────────┘
                              ▼
                     Automated Validation
                              │
                              ▼
                           CI/CD
                              │
                              ▼
                       Reports & Feedback
```

---

# 🧪 Testing Capabilities

| Testing Area | Coverage |
|---|---|
| UI Automation | ✅ |
| API Automation | ✅ |
| Database Testing | ✅ |
| End-to-End Testing | ✅ |
| Functional Testing | ✅ |
| Regression Testing | ✅ |
| Smoke Testing | ✅ |
| Sanity Testing | ✅ |
| CRUD Testing | ✅ |
| Authentication Testing | ✅ |
| Cross-Browser Testing | ✅ |
| Parallel Execution | ✅ |
| SQL Validation | ✅ |
| Transaction Testing | ✅ |
| CI/CD Testing | ✅ |

---

# 📊 Reporting & Observability

| Capability | Status |
|---|---|
| Playwright HTML Report | ✅ |
| Allure Report | ✅ |
| JSON Report | ✅ |
| JUnit XML Report | ✅ |
| Winston Logging | ✅ |
| Screenshots | ✅ |
| Trace Support | ✅ |
| Video Recording | ✅ |
| CI/CD Execution | ✅ |

---

# 🔄 CI/CD

The automation frameworks are designed for continuous integration using **GitHub Actions**.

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
    Execute Tests
          │
          ▼
 Generate Reports
          │
          ▼
   Publish Results
```

---

# 📚 Playwright Test Automation Learning Path

The `playwright-test-automation` repository also documents the step-by-step implementation journey:

| Task | Topic |
|---|---|
| Task005 | Playwright Base Framework and playwright.config.ts |
| Task006 | Create Your First Page Object |
| Task007 | Create Page Component Pattern |
| Task008 | Understand and Create Playwright Fixtures |
| Task009 | Multi-tab / Window Testing |
| Task010 | Test Data Files |
| Task011 | Faker.js Setup |
| Task012 | Test Data Builders |
| Task013 | Wait Utility Class |
| Task014 | Basic Playwright Configuration |
| Task015 | Test-Level Retries |
| Task016 | Environment Configuration |
| Task017 | Self-Healing Test Capabilities |

[**View the complete learning task list →**](https://github.com/SangamnathIngalalli/playwright-test-automation/tree/main/docs/Task/Task%20List)

---

# 📈 Engineering Journey

```text
Playwright
    │
    ▼
Page Object Model
    │
    ▼
Reusable Components
    │
    ▼
Fixtures & Dependency Injection
    │
    ▼
Test Data Management
    │
    ▼
Builder Pattern
    │
    ▼
Environment Configuration
    │
    ▼
Resilient Locator Strategy
    │
    ▼
Framework Architecture
    │
    ▼
Enterprise UI Automation
    │
    ▼
API Automation
    │
    ▼
Database Automation
    │
    ▼
Logging & Reporting
    │
    ▼
CI/CD
    │
    ▼
Scalable Automation Engineering
```

---

# 🏆 Key Achievements

- ✅ Built modern Playwright automation frameworks using TypeScript
- ✅ Designed maintainable UI automation architecture
- ✅ Implemented Page Object Model
- ✅ Implemented Component Object Model
- ✅ Implemented custom Playwright Fixtures
- ✅ Applied dependency injection through fixtures
- ✅ Implemented reusable test-data builders
- ✅ Implemented environment-driven configuration
- ✅ Implemented resilient locator strategies
- ✅ Built reusable API client architecture
- ✅ Implemented feature-based API automation
- ✅ Implemented API CRUD and authentication validation
- ✅ Built MySQL database automation and SQL validation
- ✅ Implemented JOIN and transaction validation
- ✅ Implemented professional logging and reporting
- ✅ Implemented cross-browser and parallel execution
- ✅ Integrated automation with GitHub Actions CI/CD
- ✅ Applied clean architecture and software engineering principles

---

# 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Automation | Playwright |
| Language | TypeScript |
| Runtime | Node.js |
| UI | Playwright, POM, Components, Fixtures |
| API | REST API, Playwright APIRequest, ReqRes |
| Database | MySQL, SQL, mysql2 |
| Architecture | Clean Architecture, Design Patterns, Feature-Based Architecture |
| Test Data | JSON, Builders, Dynamic Data |
| Logging | Winston |
| Reporting | Allure, HTML, JSON, JUnit |
| Code Quality | ESLint, Prettier |
| CI/CD | GitHub Actions |
| Version Control | Git / GitHub |

---

# 📁 Additional Project

## 🛒 Playwright NopCommerce Framework

An additional supporting project demonstrating:

- Page Object Model
- Fixtures
- JSON Test Data
- Data Factory
- Cross-Browser Testing
- Reporting

The project remains an additional supporting project because the **Playwright Test Automation** and **Enterprise Playwright Automation Framework** repositories provide stronger evidence of the overall UI automation engineering capabilities.

---

# 👨‍💻 GitHub Portfolio

### GitHub Profile

[**github.com/SangamnathIngalalli**](https://github.com/SangamnathIngalalli)

### ⭐ Featured Repositories

🥇 [**Playwright Test Automation**](https://github.com/SangamnathIngalalli/playwright-test-automation)

🏢 [**Enterprise Playwright Automation Framework**](https://github.com/SangamnathIngalalli/playwright-enterprise-automation-framework)

🔌 [**Playwright ReqRes API Automation**](https://github.com/SangamnathIngalalli/playwright-reqres-api-tests)

🗄️ [**Playwright TypeScript MySQL Automation**](https://github.com/SangamnathIngalalli/playwright-typescript-mysql-automation)

---

# 📬 Contact

Open to opportunities related to:

- QA Automation
- SDET
- Senior QA Automation Engineering
- Test Automation Engineering
- Playwright Automation
- UI Automation
- API Automation
- Database Automation
- Framework Engineering
- CI/CD Automation

---

# ⭐ Thanks for Visiting My Automation Engineering Portfolio!

**Playwright · TypeScript · UI · API · Database · Framework Engineering · CI/CD**
