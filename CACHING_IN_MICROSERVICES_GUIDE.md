# Caching in Backend Microservices Architecture (TFS & AWS Perspective)

This guide explains how **caching** works in modern Java/Spring Boot microservices, where caches sit in a production architecture, the read/write patterns you will implement in code, the failure modes that break production systems, and how **Amazon ElastiCache (Redis)** fits into a Toyota Financial Services (TFS) AWS stack.

## Scope Guide (What a Backend Engineer Actually Needs)

| Tag | Meaning |
|---|---|
| ✅ **Core BE** | You design, code, configure, and debug this directly. High-priority interview topic. |
| 🟡 **Good to know** | Helps with system design and production triage; DevOps usually manages the infrastructure. |
| ❌ **Beyond scope** | Owned by DevOps / Cloud Infrastructure teams. High-level awareness is plenty. |

---

## 1. What Is Caching & Why Microservices Need It — ✅ Core BE

A **cache** is a high-speed temporary storage layer (almost always in **RAM**) that stores a copy of frequently accessed data so future requests can be served **without** hitting slow databases or making expensive network calls to other microservices.

### Why RAM Beats Disk & Network

| Data Source | Typical Latency | Relative Speed |
|---|---|---|
| Local In-Memory Cache (JVM RAM - Caffeine) | ~0.05 ms (microseconds) | Fastest |
| Distributed Cache (Redis / ElastiCache over VPC) | ~1–3 ms | ~10–50x faster than DB |
| Relational Database (Amazon RDS PostgreSQL) | ~10–50 ms (complex joins: 100ms+) | Baseline |
| Cross-Microservice HTTP Call (Service A -> B -> DB) | ~50–250 ms | Slowest |

### The 3 Reasons Enterprises Cache
1.  **Lower Latency:** Customer mobile dashboards load in 5 ms instead of 200 ms.
2.  **Database Protection:** RDS PostgreSQL has strict CPU and `max_connections` limits. Offloading 85–95% of repetitive `SELECT` queries to Redis prevents database meltdowns during peak traffic (e.g., 1st of the month when millions of customers check their car loan).
3.  **Lower Cost & Higher Resilience:** Scaling read-heavy traffic with Redis is far cheaper than scaling giant RDS instances.

### Core Vocabulary
*   **Cache Hit:** The requested data is found in the cache and returned immediately.
*   **Cache Miss:** The data is not in the cache; the service fetches it from the database, saves a copy in the cache, and returns it.
*   **Cache Hit Ratio:** `Hits / (Hits + Misses)`. A healthy read-heavy cache targets **80%–95%+**.
*   **TTL (Time-To-Live):** Expiration timer (e.g., 5 minutes). Every cached entry should have a TTL so stale data eventually heals itself.

---

## 2. Where Caching Lives: The Multi-Layer Cache Hierarchy — ✅ / 🟡

Caching doesn't happen in only one place. In a full enterprise web application, a single request passes through multiple potential cache layers:

```mermaid
flowchart TD
    Client["1. Client Cache (Browser / iOS App Memory)"] --> CDN["2. Edge / CDN Cache (CloudFront - Static Assets)"]
    CDN --> GW["3. API Gateway Cache (REST API GET Responses)"]
    GW --> L1["4. L1 Local Cache (Caffeine inside Spring Boot JVM)"]
    L1 --> L2["5. L2 Distributed Cache (Amazon ElastiCache Redis)"]
    L2 --> DB[("6. Database Buffer Cache (Amazon RDS PostgreSQL)")]
```

| Layer | Examples | Scope | Best For | Tag |
|---|---|---|---|---|
| **1. Client Cache** | HTTP `Cache-Control`, `ETag`, Mobile storage | Single user | Static UI data, user preferences | 🟡 |
| **2. CDN Cache** | AWS CloudFront, Cloudflare | Global edge | Images, JS/CSS bundles, public brochures | 🟡 |
| **3. API Gateway Cache** | AWS API Gateway REST cache | Per API stage | Public or low-volatility GET endpoints | 🟡 |
| **4. L1 App In-Memory** | **Caffeine** (Java) | Single Pod's JVM RAM | Static reference data (US states, error codes, JWKS keys) | ✅ |
| **5. L2 Distributed Cache** | **Redis / ElastiCache**, Memcached | Shared across all Pods | User profiles, loan summaries, rate limiting, sessions | ✅ |
| **6. Database Internal Cache** | PostgreSQL Shared Buffers | Inside RDS | Handled automatically by PostgreSQL | 🟡 |

As a Backend Engineer, **Layers 4 and 5 (Caffeine + Redis)** are the ones you write code for.

---

## 3. Local (In-Memory) vs Distributed Caching in Microservices — ✅ Core BE

### 3.1 Local In-Memory Cache (Caffeine) — And Why It Breaks in Kubernetes
If you put a `HashMap` or Caffeine cache inside your Spring Boot app, each Kubernetes Pod has its **own separate RAM**.

```mermaid
flowchart TD
    ALB["Load Balancer"] --> P1["Pod 1: Local Cache says Balance = $15,000 (STALE!)"]
    ALB --> P2["Pod 2: Processed Payment, Local Cache says Balance = $14,500"]
    ALB --> P3["Pod 3: Local Cache says Balance = $15,000 (STALE!)"]
```

*   **The Problem:** If a user pays $500 and the request hits Pod 2, Pod 2 updates its local memory — but Pod 1 and Pod 3 still hold the old `$15,000` balance! When the user refreshes the app, they see `$14,500`, refresh again and see `$15,000`. Also, when a Pod restarts, its cache is wiped ("cold cache").
*   **When Local Cache IS Great:** Data that almost never changes (e.g., list of 50 US states, Toyota vehicle model codes, JWT public keys) with a short TTL (e.g., 5 minutes).

### 3.2 Distributed Cache (Redis / ElastiCache) — The Microservices Standard
With **Redis**, all Pods talk to **one shared external in-memory store**:

```mermaid
flowchart TD
    P1["loan-service Pod 1"] --> Redis[("Shared Redis / Amazon ElastiCache")]
    P2["loan-service Pod 2"] --> Redis
    P3["loan-service Pod 3"] --> Redis
    Redis -.->|"On Cache Miss"| RDS[("Loan RDS PostgreSQL")]
```

*   **Consistent view:** All Pods see the exact same cached value immediately.
*   **Survives deploys:** Rolling out a new version of `loan-service` doesn't wipe the cache.
*   **Shared across services (carefully):** While microservices own their own databases, Redis is also used for shared infrastructure needs like **API Gateway Rate Limiting** (which we already built!) and **Distributed Locks**.

### 3.3 Two-Level Hybrid Caching (L1 + L2)
For ultra-high-traffic endpoints, teams combine both: check **L1 (Caffeine, 30s TTL)** first -> on miss check **L2 (Redis, 10m TTL)** -> on miss query **RDS**. This protects Redis from "hot key" overload while keeping network hops minimal.

---

## 4. Core Caching Patterns (Read & Write Strategies) — ✅ Core BE

Interviewers love asking which caching pattern you would choose for a given use case.

### 4.1 Cache-Aside (Lazy Loading) — **The Default in Spring Boot (90% of apps)**
Your application code explicitly coordinates both the cache and the database. Data is loaded into Redis **only when requested** ("lazy").

```mermaid
sequenceDiagram
    autonumber
    actor User as Customer App
    participant Svc as LoanService (Spring Boot)
    participant Redis as Redis Cache
    participant DB as Loan RDS PostgreSQL

    Note over User,DB: Scenario A: Cache Hit (Fast Path - ~2ms)
    User->>Svc: GET /loans/ACC-1001
    Svc->>Redis: GET loan:ACC-1001
    Redis-->>Svc: Found! (Balance = $14,500)
    Svc-->>User: 200 OK

    Note over User,DB: Scenario B: Cache Miss (Populate Path - ~25ms)
    User->>Svc: GET /loans/ACC-2002
    Svc->>Redis: GET loan:ACC-2002
    Redis-->>Svc: null (Cache Miss)
    Svc->>DB: SELECT * FROM loans WHERE account = ACC-2002
    DB-->>Svc: Loan Entity
    Svc->>Redis: SET loan:ACC-2002 (TTL = 5 min)
    Svc-->>User: 200 OK
```

*   **Pros:** Simple (`@Cacheable`), only caches data that is actually read, resilient if Redis dies (app falls back to DB).
*   **Cons:** First request is always a slow cache miss; data can become stale until TTL expires or explicitly evicted.

### 4.2 Write-Through
Every time the app writes data, it writes to the **cache and the database synchronously** in the same request.
*   **Pros:** Cache is almost never stale.
*   **Cons:** Slower writes (two network calls); wastes Redis RAM caching data that might never be read again.

### 4.3 Write-Behind (Write-Back)
The app writes **only to the cache** and immediately returns `200 OK` to the user. A background process flushes batched updates to the database asynchronously seconds later.
*   **Pros:** Blazing-fast writes (great for video view counts, analytics, gaming leaderboards).
*   **Cons:** **Risk of data loss** if Redis crashes before flushing to DB. **NEVER use Write-Behind for financial payments or loan balances!**

### 4.4 Read-Through
Similar to Cache-Aside, except your application talks **only to the cache**; the cache provider itself has a plugin that queries the database on a miss (less common with plain Redis, common with libraries like Caffeine's `LoadingCache` or AWS DAX for DynamoDB).

### Pattern Comparison Summary

| Pattern | Consistency | Write Speed | Risk of Data Loss | Best TFS Use Case |
|---|---|---|---|---|
| **Cache-Aside (Lazy)** | Eventual (via TTL / Evict) | Fast (DB only + Evict) | None | **Loan summaries, customer profiles (Default)** |
| **Write-Through** | High | Slower (Cache + DB) | None | Config/metadata that is immediately read after write |
| **Write-Behind** | Eventual | Ultra-fast | **High** | Clickstream metrics, non-critical telemetry (NEVER money) |
| **Read-Through** | Eventual | N/A | None | DynamoDB Accelerator (DAX) / Caffeine loader |

---

## 5. Cache Eviction Policies (When Redis RAM Fills Up) — ✅ Core BE

RAM is expensive and finite. When Redis reaches `maxmemory`, it must decide which keys to delete to make room for new ones:

| Policy | How It Works | When to Use |
|---|---|---|
| **LRU (Least Recently Used)** | Evicts keys that haven't been accessed for the longest time. | **Default choice** for most microservices (`allkeys-lru` or `volatile-lru`). |
| **LFU (Least Frequently Used)** | Evicts keys accessed the fewest total times. | Keeps "evergreen" popular data even if it wasn't hit in the last second. |
| **TTL (`volatile-ttl`)** | Evicts keys that are closest to expiring anyway. | Time-sensitive caches. |
| **No Eviction (`noeviction`)** | Refuses new writes with an error when full. | Rate limiters or distributed locks where silently dropping a key breaks correctness! |

---

## 6. Hard Problems in Distributed Caching (Senior Interview Gold) — ✅ Core BE

Knowing `@Cacheable` gets you a junior role. Knowing how to prevent these **5 production disasters** gets you a senior role.

### 6.1 Cache Invalidation & Event-Driven Eviction (Kafka + Redis)
When a customer pays their Toyota loan, `payment-service` records the payment, and `loan-service` updates the loan balance. If `loan-service` caches loan details in Redis, how do we prevent the customer from seeing their old balance?

```mermaid
sequenceDiagram
    autonumber
    participant Pay as payment-service
    participant Kafka as Amazon MSK (Kafka)
    participant Loan as loan-service
    participant RDS as Loan RDS PostgreSQL
    participant Redis as ElastiCache Redis

    Pay->>Kafka: Publish PaymentProcessedEvent (ACC-1001, $500)
    Kafka->>Loan: Consume Event (@KafkaListener)
    Loan->>RDS: UPDATE loans SET balance = balance - 500
    RDS-->>Loan: Committed
    Loan->>Redis: DEL loan:ACC-1001 (Evict Stale Cache!)
    Note over Loan,Redis: Next GET /loans/ACC-1001 reloads fresh balance from RDS
```

> **Golden Rule — Evict, Don't Update!**
> On a write, **delete (`DEL` / `@CacheEvict`)** the key from Redis *after* the database commit succeeds rather than trying to overwrite Redis with the new object. If two updates happen concurrently, overwriting Redis can race and leave the older value stuck in cache. Deleting forces the next read to pull the true committed state from PostgreSQL.

### 6.2 Cache Stampede (Thundering Herd)
*   **What happens:** A very popular key (e.g., today's Toyota promotional APR rates) expires at exactly `12:00:00`. At `12:00:01`, 2,000 concurrent requests get a Cache Miss at the same millisecond and all 2,000 slam PostgreSQL simultaneously -> **RDS CPU hits 100% and crashes**.
*   **Fixes:**
    1.  **TTL Jitter:** Never give all keys the exact same TTL. Add randomness: `TTL = 300s + random(0..60s)`.
    2.  **Mutex / Single-Flight Lock:** Only **1 thread** acquires a short lock to query RDS and repopulate Redis; the other 1,999 threads wait ~50ms and read the newly populated cache (in Spring: `@Cacheable(sync = true)` per JVM, or a Redis distributed lock across Pods).
    3.  **Background Refresh:** Refresh hot reference data on a scheduled job *before* it expires.

### 6.3 Cache Penetration
*   **What happens:** A hacker or buggy client continuously requests IDs that don't exist (`GET /loans/INVALID-99999`). Because it's not in Redis, every request misses cache and hits RDS directly.
*   **Fixes:**
    1.  **Input Validation (`@Valid`):** Reject malformed account numbers at the Controller/Gateway before touching Redis or RDS.
    2.  **Cache Empty/Null Results (Short TTL):** Store a sentinel `"NOT_FOUND"` marker in Redis for 30–60 seconds so repeated lookups for the same missing ID stop at Redis.
    3.  **Bloom Filter (🟡):** A tiny probabilistic data structure in front of the cache that instantly says *"this ID definitely does not exist."*

### 6.4 Cache Avalanche
*   **What happens:** Either tens of thousands of keys expire at the exact same timestamp, OR the Redis cluster crashes completely — sending 100% of read traffic straight to RDS all at once.
*   **Fixes:**
    1.  Randomize TTLs (jitter).
    2.  Run **Multi-AZ ElastiCache with automatic failover**.
    3.  Protect RDS with **Rate Limiting** and **Circuit Breakers** (Resilience4j).

### 6.5 Hot Keys
*   **What happens:** One single Redis key gets extreme traffic (e.g., 50,000 reads/sec), maxing out the CPU of a single Redis shard while other shards sit idle.
*   **Fixes:** Put a short-TTL **L1 Caffeine cache** in front of Redis for that key, or replicate the key across shards (`hotkey#1`, `hotkey#2`).

---

## 7. What to Cache (and What NEVER to Cache) at TFS — ✅ Core BE

| ✅ Great Candidates to Cache | ❌ Do NOT Trust Cache Alone For |
|---|---|
| Customer loan dashboard summary (evicted on payment event) | Executing the actual payment balance deduction (always read/lock from RDS inside `@Transactional`) |
| Interest rate tables, dealer directories, vehicle trim catalogs | Real-time payoff quote settlement calculations |
| OAuth/Cognito JWKS public keys (for JWT verification) | Sensitive PCI/SSN data stored in plain text |
| API Gateway rate-limiting counters (Redis token bucket) | Long-term system of record (Redis is volatile RAM — RDS is always the source of truth) |
| Fast-path Idempotency check (backed by RDS `UNIQUE` constraint) | Highly unique, one-time-only queries (wastes RAM, 0% hit rate) |

---

## 8. Spring Boot + Redis Implementation Guide — ✅ Core BE

Spring makes **Cache-Aside** clean using annotations (`@Cacheable`, `@CacheEvict`, `@CachePut`), backed by `spring-boot-starter-data-redis`.

### 8.1 Configure Redis Cache with TTL & JSON Serialization
Always configure **JSON serialization** and a **default TTL**. By default, Spring uses Java binary serialization (unreadable in Redis CLI and fragile when classes change) and sets **no expiration** (infinite TTL = memory leak!).

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {
        return RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(5))                 // Mandatory safety TTL
            .disableCachingNullValues()                      // Or allow selectively for penetration defense
            .prefixCacheNameWith("tfs:loan-service:v1:")     // Namespace + Schema Version!
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new GenericJackson2JsonRedisSerializer() // Human-readable JSON in Redis
                )
            );
    }
}
```

> **Pro tip — Key Naming & Versioning:** Notice `tfs:loan-service:v1:`. If you deploy a new version of `LoanResponse` with renamed fields, bumping `v1` -> `v2` prevents old cached JSON from crashing new Pods with deserialization exceptions during a rolling update!

### 8.2 Using Annotations in `LoanService`

```java
@Service
public class LoanService {

    private final LoanRepository loanRepository;

    // 1. Cache-Aside Read: Check Redis first; on miss, run method & save to Redis
    @Cacheable(value = "loans", key = "#accountNumber")
    public LoanResponse getLoanByAccount(String accountNumber) {
        Loan loan = loanRepository.findByAccountNumber(accountNumber)
            .orElseThrow(() -> new ResourceNotFoundException("Loan not found"));
        return LoanResponse.from(loan);
    }

    // 2. Evict on Write: Update PostgreSQL, then DELETE stale entry from Redis
    @Transactional
    @CacheEvict(value = "loans", key = "#accountNumber")
    public void applyPayment(String accountNumber, BigDecimal amount) {
        Loan loan = loanRepository.findByAccountNumber(accountNumber)
            .orElseThrow(() -> new ResourceNotFoundException("Loan not found"));
        loan.deductBalance(amount);
        loanRepository.save(loan);
    }
}
```

### 8.3 Two Crucial Spring Boot Gotchas
1.  **Self-Invocation Bypass (Spring AOP Proxy Trap):** If method `A()` inside `LoanService` calls `this.getLoanByAccount(id)` inside the *same* class, `@Cacheable` is **completely ignored** because Spring AOP proxies only intercept calls coming from *outside* the bean!
2.  **Graceful Degradation (Cache Failure Must Not Crash the API):** By default, if Redis goes down, `@Cacheable` throws `RedisConnectionFailureException` and returns HTTP `500` even though PostgreSQL is completely healthy! Implement a custom `CachingConfigurer` with a `CacheErrorHandler` that **logs the Redis error and silently falls through to the database**.

---

## 9. Caching on AWS: Amazon ElastiCache (Redis / Valkey) — ✅ / 🟡

In AWS production at TFS, your local Redis Docker container is replaced by **Amazon ElastiCache** (running **Redis** or **Valkey**, the Linux Foundation open-source Redis-compatible engine).

```mermaid
flowchart TD
    subgraph EKS ["Amazon EKS Cluster"]
        P1["loan-service Pod 1"]
        P2["loan-service Pod 2"]
        GW["Rate Limiter / Gateway"]
    end

    subgraph ElastiCache ["Amazon ElastiCache (Multi-AZ Replication Group)"]
        Pri[("Primary Node - AZ 1 (Reads & Writes)")]
        Rep1[("Read Replica 1 - AZ 2 (Reads / Auto-Failover)")]
        Rep2[("Read Replica 2 - AZ 3 (Reads)")]
        Pri -->|"Async Replication"| Rep1
        Pri -->|"Async Replication"| Rep2
    end

    RDS[("Amazon RDS PostgreSQL (Source of Truth)")]

    P1 -->|"SET / DEL"| Pri
    P2 -->|"GET"| Rep1
    GW -->|"Token Bucket"| Pri
    P1 -.->|"Cache Miss / Fallback"| RDS
```

### Key ElastiCache Concepts
*   **Multi-AZ Automatic Failover (🟡):** If the Primary node in `us-east-1a` dies, ElastiCache automatically promotes a Read Replica in `us-east-1b` to Primary and updates DNS within seconds.
*   **Cluster Mode Disabled vs Enabled (🟡):**
    *   *Disabled:* 1 Primary + up to 5 Read Replicas. All data fits in one node's RAM (simplest, great for most microservices).
    *   *Enabled (Sharded):* Splits keys across multiple shards (hash slots) for massive datasets (terabytes of RAM) and higher write throughput.
*   **Security (🟡 / ❌):** Lives strictly inside **Private Subnets** (no public IP), protected by **Security Groups** (port `6379` open only to EKS Pods), with **TLS encryption in transit** and **AUTH token / IAM authentication**.
*   **Ownership Split:**
    *   ❌ **DevOps owns:** Provisioning ElastiCache, choosing node sizes, VPC subnets, Security Groups, patching.
    *   ✅ **YOU own:** Choosing what to cache, key naming & versioning, TTLs, invalidation logic, JSON serialization, and graceful fallback if Redis is unreachable.

---

## 10. Caching Production Triage Playbook — ✅ Core BE

| Symptom | Likely Root Cause | How to Triage & Fix |
|---|---|---|
| **User sees old loan balance right after paying** | Missing `@CacheEvict` on payment event, or Kafka consumer lag delayed the eviction, or local L1 cache stale on another Pod. | Check Kafka consumer lag; verify `@CacheEvict` runs *after* DB commit (`@TransactionalEventListener` or after commit); inspect key in Redis (`TTL` / value). |
| **API returns HTTP 500 when Redis restarts** | No `CacheErrorHandler` configured, so `RedisConnectionFailureException` bubbles up. | Implement `CacheErrorHandler` to log & swallow Redis errors so reads fall back to RDS gracefully. |
| **`SerializationException` / `ClassCastException` during rolling deploy** | New Pod added/renamed a field in `LoanResponse` and failed to deserialize JSON written by an old Pod. | Include a version prefix in cache keys (`v1:` -> `v2:`) or configure Jackson `FAIL_ON_UNKNOWN_PROPERTIES = false`. |
| **RDS CPU still high despite adding Redis** | Very low Cache Hit Ratio (keys rarely reused, TTL too short, or `@Cacheable` bypassed via self-invocation). | Check ElastiCache CloudWatch metrics `CacheHits` vs `CacheMisses`; audit key design and AOP self-calls. |
| **Sudden DB latency spikes every hour on the hour** | **Cache Stampede / Avalanche** — keys loaded at startup all had identical TTLs and expired together. | Add random TTL jitter (`+ 0..20%`) and enable lock/single-flight for hot keys. |
| **ElastiCache memory at 100% + rising `Evictions` metric** | Caching huge objects, missing TTLs, or caching one-off unrepeatable queries. | Audit key prefixes/sizes, enforce mandatory TTLs, cache compact DTOs instead of full JPA Entities! |

> **Never cache raw JPA `@Entity` objects!** Always cache small, immutable **DTOs** (`LoanResponse`). JPA Entities carry Hibernate lazy-loading proxies that throw `LazyInitializationException` during JSON serialization and bloat Redis memory.

---

## 11. Quick Interview Summary — ✅ Core BE

1.  **Local (Caffeine) vs Distributed (Redis):** Local cache is fastest but goes out of sync across Kubernetes Pods; **Redis (ElastiCache)** is the microservices standard for shared, consistent caching.
2.  **Cache-Aside (Lazy Loading)** is the default Spring Boot pattern: read cache -> on miss load DB & store with TTL -> on write update DB & **evict** cache (never write-behind for financial data!).
3.  **Event-Driven Invalidation:** In microservices, when `payment-service` publishes a Kafka event, `loan-service` updates RDS and evicts the loan key from Redis.
4.  **Defend against failures:** Add **TTL jitter** (prevent stampedes), **versioned JSON keys** (safe rolling updates), **DTOs not Entities**, and a **`CacheErrorHandler`** (fall back to RDS if Redis is down).
