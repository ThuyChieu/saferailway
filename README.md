# Safe Railway – Test Automation Framework

## 📌 Project Overview

Safe Railway is a web application testing project focused on railway
ticket reservation and management.

The project covers both manual and automated testing, with an automation
framework developed using Java, Selenium WebDriver, and TestNG to support
reusable, data-driven, and parallel test execution.

## 🛠️ Technologies and Tools

| Technology | Purpose |
|------------|---------|
| Java | Programming language |
| Selenium WebDriver | Browser automation |
| TestNG | Test execution and management |
| Maven | Dependency and build management |
| JSON | Test data management |
| ExtentReports | HTML test reporting |
| Git | Version control |

## ✨ Key Features

- Page Object Model (POM)
- Data-driven testing using JSON and TestNG DataProvider
- Parallel test execution using ThreadLocal WebDriver
- Cross-browser testing with Chrome and Firefox
- External configuration using Properties files
- Automatic retry of failed test cases
- HTML test reports with execution details
- Test isolation through browser cookie management
- Command-line parameter configuration

## 📋 Testing Scope

The project covers the following functional areas:

- User registration
- Login and logout
- Password management
- Train timetable
- Ticket booking
- Ticket cancellation
- Ticket management
- Input validation and boundary value testing

## 🏗️ Framework Design

### 1. Page Object Model

Each web page is represented by a dedicated Java class that encapsulates
element locators and page-specific actions.

Common operations, such as logging in, are reused across multiple test
cases to reduce code duplication and simplify maintenance.

### 2. Data-Driven Testing

Test inputs and expected results are stored in external JSON files.

Two TestNG data providers retrieve test data by test class or test method,
allowing the same test procedure to execute with multiple input
combinations.

### 3. Parallel Test Execution

ThreadLocal is used to manage independent WebDriver instances for
concurrent test execution.

Browser cookies are cleared before each test to reduce interference
between test cases.

### 4. Configuration Management

Configuration parameters are managed through an external Properties
file, allowing browser settings and retry limits to be modified without
changing the source code.

### 5. Automatic Retry

Failed test cases can be automatically re-executed using TestNG's
IRetryAnalyzer and IAnnotationTransformer interfaces.

The maximum number of retries can be configured externally.

### 6. Test Reporting

ExtentReports generates time-stamped HTML reports containing test
execution steps, corresponding input data, execution results, and
exception details to support failure analysis.

## 💻 System Requirements

- Java Development Kit (JDK 11 or later recommended)
- Apache Maven
- Google Chrome or Mozilla Firefox
- Compatible WebDriver
- Git

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ThuyChieu/saferailway.git
cd saferailway
```

### 2. Configure the test environment

Update the configuration file:

```text
src/test/resources/config/config.properties
```

### 3. Configure the TestNG suite

Define the test classes and parallel execution settings in:

```text
src/test/resources/testng.xml
```

### 4. Execute the tests

Run the test suite using Maven:

```bash
mvn clean test
```

To specify the browser and data provider thread count:

```bash
mvn clean test -Dsurefire.suiteXmlFiles=src/test/resources/testng.xml -Dbrowser=chrome -Ddataproviderthreadcount=2
```

### 5. View test reports

After execution, HTML reports can be accessed in:

```text
resources/output
```

## 👩‍💻 Individual Contribution

- Planned testing activities based on functional requirements.
- Designed manual test cases using boundary value analysis and
  functional testing techniques.
- Designed and implemented the test automation framework and test scripts.
- Developed reusable page objects and data-driven testing components.
- Analyzed test failures and verified defect fixes across two builds.

## 👤 Author

**Mai Thuy Chieu**

University of Danang – University of Economics  
Management Information Systems
