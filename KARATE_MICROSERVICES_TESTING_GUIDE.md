# Karate DSL — Complete Guide to API & Microservices Test Automation

This guide explains **Karate DSL** from the ground up — starting with zero assumptions so someone who has never touched Karate can understand **what it is, what problems it solves, how it works internally, and how to automate real-world Spring Boot & Kafka microservices** (mapped directly to our Toyota Financial Services stack).

## Scope Guide (What a Backend Engineer Actually Needs)

| Tag | Meaning |
|---|---|
| ✅ **Core BE / SDET-BE** | You write, review, and debug these tests on the job (especially in Java microservices teams). |
| 🟡 **Good to know** | Useful for system design, performance testing, or CI/CD debugging. |
| ❌ **Beyond scope** | Dedicated QA/Platform engineering territory (building custom reporting dashboards or CI runners from scratch). |

---

## 0. Start Here: What Is Karate? (Beginner's Glossary) — ✅ Core BE

If you have **never heard of Karate before**, start here so every term in this document clicks immediately.

### What is Karate in plain English?
**Karate** is an open-source **Java-based test automation framework** designed specifically for **testing APIs and Microservices**.

You write tests in plain, readable **`.feature` files** (using English-like `Given / When / Then` syntax), and Karate automatically sends real HTTP requests (`GET`, `POST`, `PUT`, `DELETE`), validates complex JSON responses, runs tests in parallel, and generates rich HTML reports — **without forcing you to write Java boilerplate code for every single step**.

### Plain-English Glossary of Every Karate Term

| Term | Plain-English Meaning |
|---|---|
| **DSL (Domain-Specific Language)** | A mini-language tailored for one specific job. Karate's DSL is tailored for HTTP APIs & JSON (`url`, `path`, `method post`, `status 201`, `match`). |
| **Feature File (`.feature`)** | The test file where you write your API test scenarios (similar to Cucumber, **except you don't write Java step definitions**). |
| **Scenario** | One single test case inside a `.feature` file (e.g., *"Process a valid loan payment"*). |
| **Scenario Outline** | A data-driven test template that runs the same scenario multiple times using an `Examples:` table of inputs & expected statuses. |
| **Background** | Setup steps at the top of a `.feature` file that run before every Scenario in that file (e.g., setting `url` and common headers). |
| **`karate-config.js`** | A global JavaScript setup file that runs automatically at startup to load environment URLs (`local`, `dev`, `qa`), timeouts, and auth tokens. |
| **Matcher (`match`)** | Karate's built-in assertion engine that deeply compares JSON/XML responses and supports **fuzzy matchers** like `#uuid`, `#number`, `#notnull`. |
| **Embedded Expression (`#(var)`)** | Syntax to plug a variable directly inside a JSON request or expected response (e.g., `"amount": #(paymentAmount)`). |
| **Java Interop (`Java.type(...)`)** | Karate's superpower to call any plain Java class right inside a `.feature` file (for querying PostgreSQL/H2, reading Kafka topics, or generating tokens). |
| **`call` / `callonce` / `callSingle`** | Ways to reuse another `.feature` file as a helper function (e.g., calling `get-jwt-token.feature` once for the entire test suite). |
| **`retry until`** | Built-in smart polling that keeps calling an endpoint until an async event finishes (essential for Kafka microservices — replaces flaky `Thread.sleep`). |
| **Karate Mock** | A lightweight fake HTTP server written in a `.feature` file that pretends to be a downstream dependency (like an External Bank API) during testing. |
| **Runner (`TestRunner.java`)** | A tiny JUnit 5 Java class (5–10 lines) that tells Maven/IntelliJ which `.feature` files to run and how many parallel threads to use. |

---

## 1. What Problems Does Karate Solve? — ✅ Core BE

Before Karate, Java teams typically chose between **Postman** or **Cucumber + RestAssured**. Both had painful limitations at microservices scale:

```mermaid
flowchart TD
    subgraph Traditional ["Traditional Approach: Cucumber + RestAssured (High Boilerplate)"]
        T1["1. .feature File (English text)"] --> T2["2. Java Step Definitions (Glue code)"]
        T2 --> T3["3. Java POJO / DTO Models (Jackson mapping)"]
        T3 --> T4["4. RestAssured HTTP Client + Hamcrest Assertions"]
        T4 --> T5["5. Custom JUnit Parallel & Reporting Setup"]
    end

    subgraph KarateWay ["Karate DSL Approach (Zero Glue Code)"]
        K1["1. .feature File (Built-in HTTP + JSON + Matchers)"] --> K2["2. Karate Engine (Runs in Parallel + HTML Report)"]
    end
```

### The 6 Real-World Problems Karate Solves
1.  **Eliminates Step-Definition Boilerplate:** No writing 50 lines of Java glue code, POJOs, and ObjectMappers just to send one JSON `POST` request and check 5 fields.
2.  **Native JSON & Schema Validation:** JSON is a first-class citizen in Karate — you write raw JSON right in the test (no escaping quotes `"\"amount\": 500"` like in Java strings!).
3.  **Solves Async / Eventual Consistency Testing:** Microservices communicate via Kafka/SQS. Karate's built-in `retry until` polls cleanly without brittle `Thread.sleep(5000)` hacks.
4.  **Unified Tool for Functional, Contract, Mock, and Load Tests:** You can write one `.feature` file and reuse the **exact same file** as a **Gatling performance/load test** (🟡) or spin up a **Karate Mock** server.
5.  **Built-in Multi-Threaded Parallel Execution:** Running 200 API tests sequentially takes 10 minutes; Karate's `Runner.path(...).parallel(8)` cuts that down to ~1 minute out of the box with zero extra frameworks.
6.  **Git-Friendly & CI/CD Native:** Unlike Postman collections (messy JSON blobs stored in a GUI), Karate `.feature` files live right alongside your Spring Boot code in Git, get peer-reviewed in Pull Requests, and run via standard `mvn test`.

---

## 2. How Karate Works Internally (Architecture) — ✅ Core BE

Even though you write `.feature` files that look like Gherkin and use JavaScript snippets, **Karate runs entirely on the JVM** (Java Virtual Machine).

```mermaid
flowchart TD
    Dev["Developer / CI Pipeline (mvn test -Dkarate.env=qa)"] --> JUnit["JUnit 5 Runner (TestRunner.java)"]

    subgraph Engine ["Karate Core Execution Engine (JVM)"]
        Pool["Parallel Thread Pool (Executes Scenarios Concurrently)"]
        Parser["Feature File Parser (Reads .feature & Examples)"]
        Config["karate-config.js Loader (Loads Env URLs & Global Auth)"]
        JS["GraalVM JS Runtime (Evaluates Expressions, def, Functions)"]
        HTTP["Built-in HTTP Client (Apache HttpClient / Armeria)"]
        Match["Deep JSON / XML Assertion & Fuzzy Match Engine"]
        Bridge["Java Interop Bridge (Java.type Calls)"]
    end

    subgraph Targets ["System Under Test (Microservices Stack)"]
        GW["API Gateway (Port 9000)"]
        Pay["payment-service"]
        Loan["loan-service"]
        Kafka{{"Kafka Broker / DLQ"}}
        DB[("PostgreSQL / H2 DB")]
    end

    Reports["Output: Karate HTML Report, JUnit XML, Cucumber JSON"]

    JUnit --> Pool
    Pool --> Config
    Pool --> Parser
    Parser --> JS
    JS --> HTTP
    JS --> Match
    JS --> Bridge

    HTTP -->|"Real HTTP/HTTPS Calls"| GW
    GW --> Pay
    GW --> Loan
    Bridge -->|"JDBC / Kafka Consumer"| Kafka
    Bridge -->|"JDBC Query"| DB

    Pool --> Reports
```

### How Each Internal Component Works
1.  **JUnit 5 Runner (`TestRunner.java`):** Maven (`mvn test`) triggers JUnit 5, which hands control to Karate's `Runner` with your thread count and tag filters (e.g., `@smoke`, `~@ignore`).
2.  **`karate-config.js` Loader:** Runs once per scenario (while `karate.callSingle()` caches heavy setup like JWT login across *all* threads!). Reads `-Dkarate.env` and returns a JSON object of global variables (`baseUrl`, `loanUrl`, `authToken`).
3.  **Feature Parser:** Parses `.feature` files into executable steps — unlike Cucumber, Karate has its **own native parser** (no Cucumber runtime dependency).
4.  **GraalVM JavaScript Runtime:** Executes inline JavaScript (`* def total = a + b`, functions, JSON manipulation) right inside the JVM — you do **not** need Node.js installed!
5.  **HTTP Client:** Executes real HTTP/HTTPS requests, manages cookies, timeouts, TLS certificates, redirects, and logs full request/response pairs into the report.
6.  **Match Engine:** Recursively compares actual JSON responses against expected schemas/values, evaluating fuzzy matchers (`#uuid`, `#string`, `#number`, `#? _ > 0`).
7.  **Java Interop Bridge:** Lets any step call compiled Java classes in `src/test/java` — giving Karate full access to Kafka clients, JDBC drivers, AWS SDK, or encryption utilities.
8.  **Report Generator:** Automatically writes a clean, standalone HTML report (`target/karate-reports/karate-summary.html`) showing every HTTP request, header, JSON body, response time, and exact diff on failure.

---

## 3. Step-by-Step: How Karate Automates an API — ✅ Core BE

Let's trace the exact lifecycle of running a single API test against our `payment-service`.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer / CI
    participant Runner as Karate Runner (JUnit 5)
    participant Cfg as karate-config.js
    participant Auth as Auth Feature (callSingle)
    participant GW as API Gateway + payment-service
    participant Matcher as Karate Match Engine

    Dev->>Runner: mvn test -Dkarate.env=local
    Runner->>Cfg: Initialize environment config
    Cfg->>Auth: Fetch JWT token ONCE (cached for all tests)
    Auth-->>Cfg: Bearer eyJhbGci...
    Cfg-->>Runner: { baseUrl: "http://localhost:9000", token: "..." }

    Runner->>GW: POST /api/v1/payments (Headers + JSON body)
    GW-->>Runner: 201 Created + JSON PaymentResponse

    Runner->>Matcher: Validate status == 201 & response schema
    alt All assertions pass
        Matcher-->>Runner: PASS (Green in HTML report)
    else Field mismatch or wrong status
        Matcher-->>Runner: FAIL (Shows exact JSON path diff!)
    end
```

### 3.1 Typical Project Folder Structure

```text
tfs-api-tests/
├── pom.xml                                  # Only 1 main dependency: karate-junit5!
└── src/test/
    ├── java/com/tfs/tests/
    │   ├── TestRunner.java                  # Runs all features in parallel
    │   └── helpers/
    │       ├── KafkaHelper.java             # Java Interop: inspect Kafka / DLQ
    │       └── DbHelper.java                # Java Interop: verify RDS / H2 rows
    └── resources/
        ├── karate-config.js                 # Env URLs (local / dev / qa) & global headers
        ├── features/
        │   ├── common/
        │   │   └── auth-token.feature       # Reusable helper to fetch JWT
        │   ├── payments/
        │   │   ├── create-payment.feature   # Happy path & contract tests
        │   │   ├── payment-validation.feature # Negative @Valid 400 tests
        │   │   └── idempotency.feature      # Duplicate 409 conflict tests
        │   ├── e2e/
        │   │   ├── payment-to-loan-kafka.feature  # Async Kafka E2E test
        │   │   └── dlq-resiliency.feature         # Poison pill -> DLQ test
        │   └── gateway/
        │       └── rate-limiter.feature     # Burst -> 429 test
        └── payloads/
            └── valid-payment.json           # External reusable JSON template
```

### 3.2 `karate-config.js` (Switching Environments Without Touching Tests)

```javascript
function fn() {
  var env = karate.env || 'local'; // Default to local if -Dkarate.env is not passed
  karate.log('Running Karate tests against environment:', env);

  var config = {
    baseUrl: 'http://localhost:9000',
    paymentDirectUrl: 'http://localhost:8081',
    loanDirectUrl: 'http://localhost:8082'
  };

  if (env === 'dev') {
    config.baseUrl = 'https://api-dev.toyotafinancial.internal';
  } else if (env === 'qa') {
    config.baseUrl = 'https://api-qa.toyotafinancial.internal';
  }

  // Global timeouts (milliseconds)
  karate.configure('connectTimeout', 5000);
  karate.configure('readTimeout', 10000);

  // Example: Fetch JWT token ONCE for the entire test run (across all threads)
  // var auth = karate.callSingle('classpath:features/common/auth-token.feature', config);
  // karate.configure('headers', { Authorization: 'Bearer ' + auth.accessToken });

  return config;
}
```

### 3.3 The Core Karate Keywords (Cheat Sheet)

| Keyword | What It Does | Example |
|---|---|---|
| `url` | Sets base URL | `* url baseUrl` |
| `path` | Appends URL path segments | `Given path '/api/v1/payments', paymentId` |
| `param` | Adds query parameter (`?status=PAID`) | `And param status = 'PROCESSED'` |
| `header` / `headers` | Sets HTTP request headers | `And header Idempotency-Key = key` |
| `request` | Sets JSON/XML request payload | `And request { accountNumber: 'ACC-1001', amount: 100 }` |
| `method` | Sends the HTTP call (`get`, `post`, `put`, `delete`) | `When method post` |
| `status` | Asserts HTTP response status code | `Then status 201` |
| `def` | Defines a variable (string, JSON, JS function) | `* def paymentId = response.paymentId` |
| `read(...)` | Loads an external JSON/CSV/JS file | `* def body = read('classpath:payloads/valid-payment.json')` |
| `set` | Modifies a field inside a JSON variable | `* set body.amount = -50` |
| `match` | Deeply asserts response fields & contracts | `And match response.status == 'PROCESSED'` |

---

## 4. Karate's Secret Weapon: Matchers & Contract Testing — ✅ Core BE

In microservices, checking only `status 201` is weak. You want to validate the **entire JSON API contract** (exact fields, data types, formats, and business rules) in a few lines.

### Essential Match Operators

| Operator | Meaning | Example |
|---|---|---|
| `==` | Exact match (every field must match; fails if unexpected fields appear!) | `match response == { id: '#uuid', status: 'PROCESSED' }` |
| `contains` | Partial match (checks listed fields, ignores extra fields) | `match response contains { status: 'PROCESSED' }` |
| `contains only` | Array contains exact elements in **any order** | `match response.roles contains only ['USER', 'ADMIN']` |
| `each` | Runs the assertion on **every element** of a JSON array | `match each response.payments == { id: '#uuid', amount: '#number' }` |
| `!contains` | Asserts a field or item is NOT present (great for security checks!) | `match response !contains { password: '#present' }` |

### Built-In Fuzzy Matchers (Schema Validation Without Writing JSON Schema!)

| Fuzzy Matcher | Validates |
|---|---|
| `#string` / `#number` / `#boolean` | Exact JSON primitive type |
| `#uuid` | Valid UUID format (`550e8400-e29b-41d4-a716-446655440000`) |
| `#notnull` / `#null` / `#present` / `#notpresent` | Presence or nullability of fields |
| `#array` / `#object` | JSON array or object |
| `#[5]` / `#[]` | Array of exact size 5 / any array |
| `#regex [A-Z]{3}-[0-9]{4}` | Custom regular expression (e.g., `ACC-1001`) |
| `#? _ > 0` | Custom JS predicate (e.g., balance must be positive!) |
| `##string` | **Optional** field: may be missing or null, OR if present must be a string |

### Example: Data-Driven Negative Validation Test (`Scenario Outline`)
Testing our Spring Boot `@Valid` bouncer and `GlobalExceptionHandler` (`400 Bad Request`):

```gherkin
Feature: Payment Input Validation (@Valid + GlobalExceptionHandler)

  Background:
    * url baseUrl

  Scenario Outline: Reject invalid payment payloads with 400 Bad Request
    * def payload = { accountNumber: '<account>', amount: <amount>, currency: '<currency>' }
    Given path '/api/v1/payments'
    And header Idempotency-Key = java.util.UUID.randomUUID() + ''
    And request payload
    When method post
    Then status 400
    And match response contains { error: '#notnull' }

    Examples:
      | account  | amount | currency |
      |          | 500.00 | USD      |
      | ACC-1001 | -10.00 | USD      |
      | ACC-1001 | 0      | USD      |
      | ACC-1001 | 500.00 |          |
```

---

## 5. Automating Real Microservices Patterns in Karate — ✅ Core BE

### 5.1 Chaining Requests & Testing Idempotency (`201` -> `409 Conflict`)
Karate lets you capture values from Response 1 and send them into Request 2 seamlessly:

```gherkin
Scenario: Prevent double charge using the same Idempotency-Key
  * def uniqueKey = 'idem-' + java.util.UUID.randomUUID()
  * def body = { accountNumber: 'ACC-1001', amount: 250.00, currency: 'USD' }

  # First payment succeeds
  Given path '/api/v1/payments'
  And header Idempotency-Key = uniqueKey
  And request body
  When method post
  Then status 201

  # Replaying the exact same key is rejected with 409 Conflict
  Given path '/api/v1/payments'
  And header Idempotency-Key = uniqueKey
  And request body
  When method post
  Then status 409
```

### 5.2 Testing Async Event-Driven Microservices (Kafka + `retry until`)
In our architecture, `POST /api/v1/payments` saves the payment and publishes a Kafka event, and `loan-service` updates the balance asynchronously. **Never use `Thread.sleep()`** — use Karate's `retry until`!

```mermaid
sequenceDiagram
    autonumber
    participant Karate as Karate E2E Test
    participant GW as API Gateway
    participant Pay as payment-service
    participant Kafka as Kafka Topic
    participant Loan as loan-service

    Karate->>GW: 1. GET /api/v1/loans/ACC-1001 (Record initial balance = $10,000)
    GW->>Loan: Fetch current loan
    Loan-->>Karate: { balance: 10000 }

    Karate->>GW: 2. POST /api/v1/payments ($500)
    GW->>Pay: Process payment
    Pay->>Kafka: Publish PaymentProcessedEvent
    Pay-->>Karate: 201 Created

    Kafka-->>Loan: Consume event & deduct $500 in DB

    loop Karate retry until (max 10 tries, every 1s)
        Karate->>GW: 3. GET /api/v1/loans/ACC-1001
        GW->>Loan: Query updated balance
        Loan-->>Karate: { balance: 9500 } -> Match! Stop retrying
    end
```

```gherkin
Scenario: Payment asynchronously reduces loan balance via Kafka
  # 1. Read starting loan balance
  Given path '/api/v1/loans/ACC-1001'
  When method get
  Then status 200
  * def expectedBalance = response.balance - 500

  # 2. Submit payment
  Given path '/api/v1/payments'
  And header Idempotency-Key = java.util.UUID.randomUUID() + ''
  And request { accountNumber: 'ACC-1001', amount: 500, currency: 'USD' }
  When method post
  Then status 201

  # 3. Poll loan-service until Kafka consumer updates the balance
  * configure retry = { count: 10, interval: 1000 }
  Given path '/api/v1/loans/ACC-1001'
  And retry until response.balance == expectedBalance
  When method get
  Then status 200
```

### 5.3 Reusing Helper Features (`call` vs `callonce` vs `callSingle`)
Don't copy-paste login or setup steps into 50 files! Call a shared `.feature` file:

| Function | When It Runs | Best Used For |
|---|---|---|
| `karate.call('helper.feature')` | Every time that line runs | Creating a fresh test payment or loan inside a scenario |
| `karate.callonce('helper.feature')` | Once per `.feature` file (in `Background:`) | Seeding test data needed by all scenarios in one file |
| `karate.callSingle('auth.feature')` | **Once for the entire JVM test suite** (shared across all parallel threads!) | Logging into Cognito / fetching a JWT token |

### 5.4 Java Interop (Verifying Databases & Kafka DLQ)
When HTTP alone isn't enough (e.g., verifying a poison-pill message landed in Kafka's `.DLT` topic, or checking an audit row in PostgreSQL), call a plain Java class:

```gherkin
Scenario: Invalid account payment routes event to Kafka Dead Letter Queue
  * def KafkaHelper = Java.type('com.tfs.tests.helpers.KafkaHelper')

  Given path '/api/v1/payments'
  And header Idempotency-Key = java.util.UUID.randomUUID() + ''
  And request { accountNumber: 'NON-EXISTENT-999', amount: 100, currency: 'USD' }
  When method post
  Then status 201

  # Verify message arrived on payment-events.DLT after retries exhausted
  * def dltRecord = KafkaHelper.waitForMessage('payment-events.DLT', 'NON-EXISTENT-999', 15)
  * match dltRecord != null
```

### 5.5 Component Isolation with Karate Mocks — 🟡 Good to know
What if `payment-service` calls an external **Credit Bureau** or **ACH Bank API** that is slow, costs money per call, or goes down in QA?

```mermaid
flowchart LR
    Test["Karate Test Suite"] -->|"Real HTTP"| Pay["payment-service (Under Test)"]
    Pay -->|"Points to localhost:8090 in QA"| Mock["Karate Mock Server (bank-mock.feature)"]
    Mock -->|"Returns deterministic 200 or 503"| Pay
```

You write a 10-line `.feature` mock that simulates both happy paths (`200 Approved`) and edge cases (`503 Bank Down` or `5-second timeout`) so you can reliably test your Circuit Breakers and Retries!

---

## 6. Running Karate in Parallel & CI/CD — ✅ Core BE

### 6.1 The JUnit 5 Parallel Runner (`TestRunner.java`)

```java
package com.tfs.tests;

import com.intuit.karate.Results;
import com.intuit.karate.Runner;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class TestRunner {

    @Test
    void runAllParallel() {
        Results results = Runner.path("classpath:features")
                .tags("~@ignore")
                .parallel(5); // Run 5 scenarios concurrently
        assertEquals(0, results.getFailCount(), results.getErrorMessages());
    }
}
```

### 6.2 How Karate Fits Into an Enterprise CI/CD Pipeline

```mermaid
flowchart LR
    PR["1. Dev Opens PR / Merges to Develop"] --> Build["2. Build & Deploy Service to QA EKS"]
    Build --> Smoke["3. mvn test -Dkarate.env=qa -Dkarate.options='--tags @smoke'"]
    Smoke --> Reg["4. Parallel Regression Suite (8 Threads)"]
    Reg --> Gate{"All Tests Pass?"}
    Gate -->|"Yes"| Promote["5. Promote Docker Image to Prod"]
    Gate -->|"No"| Fail["5. Block Pipeline & Publish Karate HTML Report"]
```

---

## 7. Best Practices & Common Pitfalls — ✅ Core BE

| ✅ Do This | ❌ Avoid This |
|---|---|
| Make every scenario **independent** with its own unique `UUID` / test account so parallel execution never collides | Relying on Scenario 1 to create data for Scenario 2 (breaks completely in parallel runs!) |
| Use `retry until` for Kafka / async eventual consistency | Using `java.lang.Thread.sleep(5000)` (slow and flaky in CI) |
| Keep secrets/passwords out of `karate-config.js` — read them via `java.lang.System.getenv('API_SECRET')` | Hardcoding QA/Prod credentials in Git |
| Use tags (`@smoke`, `@regression`, `@kafka`, `@ratelimit`) to run fast checks on PRs and full suites nightly | Running destructive or rate-limit burst tests in parallel with normal functional tests (separate `@ratelimit` so it doesn't cause random `429`s in other tests!) |
| Reuse `karate.callSingle()` for JWT auth tokens | Calling the login endpoint 200 times (triggers auth rate limits and slows the suite) |

---

## 8. Quick Interview Summary — ✅ Core BE

1.  **What Karate is:** A JVM-based API & microservices test automation framework using readable `.feature` files with **zero step-definition glue code**, built-in JSON fuzzy matching, parallel execution, mocking, and Gatling load-test reuse.
2.  **How it works under the hood:** JUnit 5 invokes Karate's parallel engine, which loads `karate-config.js`, runs expressions on an embedded **GraalVM JS runtime**, executes HTTP requests, deeply validates JSON contracts, bridges to Java via `Java.type(...)` for Kafka/DB checks, and generates standalone HTML reports.
3.  **Why it excels for microservices:** Cleanly validates full JSON contracts (`#uuid`, `each`), handles async Kafka eventual consistency with `retry until`, isolates services with Karate Mocks, and runs right inside CI/CD via `mvn test -Dkarate.env=qa`.
