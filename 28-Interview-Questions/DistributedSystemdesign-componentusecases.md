
# Beginner

| Topic                                            | One-Line Quick Reference                                                                |
| ------------------------------------------------ | --------------------------------------------------------------------------------------- |
| **Thundering Herd**                              | Many clients hit the same resource simultaneously, overwhelming the system.             |
| **Cache Stampede**                               | Many requests rebuild an expired cache simultaneously, overloading the database.        |
| **N+1 Query Problem**                            | One query triggers many additional database queries, causing poor performance.          |
| **Hot Partition / Hot Key**                      | One partition or key receives excessive traffic, becoming a bottleneck.                 |
| **Single Point of Failure (SPOF)**               | Failure of one component causes the entire system to fail.                              |
| **Retry Storm**                                  | Excessive retries during failures create additional load and worsen outages.            |
| **Backpressure**                                 | Producers generate data faster than consumers can process it.                           |
| **Duplicate Requests / Idempotency Gap**         | Repeated requests execute the same operation multiple times due to missing idempotency. |
| **Stale Cache / Read-after-Write Inconsistency** | Recently updated data is not immediately reflected in the cache.                        |



# Intermediate

| Topic                                  | One-Line Quick Reference                                                               |
| -------------------------------------- | -------------------------------------------------------------------------------------- |
| **Distributed Rate Limiting**          | Enforces request limits consistently across multiple servers or instances.             |
| **Leader Election**                    | Distributed nodes choose one leader to coordinate operations and maintain consistency. |
| **Distributed Locking & Lease Expiry** | Ensures exclusive access to shared resources with automatic lock expiration.           |
| **Quorum Reads vs Quorum Writes**      | Majority-based read/write operations provide consistency across replicas.              |
| **Fan-out on Write**                   | User feeds are precomputed and pushed during writes for faster reads.                  |
| **Fan-out on Read**                    | User feeds are generated dynamically during reads to reduce write overhead.            |
| **Out-of-Order Event Processing**      | Events are processed in a different order than they were produced.                     |
| **Dead Letter Queue (DLQ)**            | Stores failed messages separately to prevent blocking normal processing.               |
| **Poison Message**                     | A malformed or repeatedly failing message that cannot be processed successfully.       |
| **Zero-Downtime Schema Migration**     | Database schema changes are deployed without interrupting running applications.        |
| **Circuit Breaker**                    | Stops requests to unhealthy services to prevent repeated failures.                     |
| **Cascading Failure Control**          | Prevents failures in one service from propagating throughout the system.               |



# Advanced

| Topic                                 | One-Line Quick Reference                                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Split a Monolith Safely**           | Gradually migrate a monolithic application into independent microservices with minimal risk.                      |
| **Multi-Region Failover**             | Automatically redirects traffic to another region when one region fails.                                          |
| **Active-Active Conflict Resolution** | Resolves conflicting updates when multiple regions accept writes simultaneously.                                  |
| **Change Data Capture (CDC)**         | Captures database changes and propagates them to downstream systems.                                              |
| **Dual Writes**                       | Writes the same data to multiple systems simultaneously, risking inconsistency.                                   |
| **Search Index Freshness**            | Measures how quickly newly updated data appears in search results.                                                |
| **Ranking Quality**                   | Measures how accurately search results match user intent.                                                         |
| **Rebalancing Shards**                | Redistributes data across partitions to eliminate hotspots and improve load distribution.                         |
| **Skewed Traffic**                    | Uneven request distribution causes certain nodes or partitions to become overloaded.                              |
| **Noisy Neighbor Problem**            | One tenant consumes excessive shared resources, affecting others in a multi-tenant system.                        |
| **Watermarks**                        | Define how long stream processors wait for delayed events before closing a window.                                |
| **Late-Arriving Events**              | Events that arrive after their expected processing time in stream processing.                                     |
| **Exactly-Once Processing**           | Guarantees every message affects the system only once, despite failures.                                          |
| **Practical Deduplication**           | Uses idempotency or unique identifiers to eliminate duplicate processing instead of true exactly-once guarantees. |


# Quick Interview Keywords (Remember in 30 Seconds)

| Topic               | Keyword                    |
| ------------------- | -------------------------- |
| Thundering Herd     | Simultaneous traffic spike |
| Cache Stampede      | Cache expiry overload      |
| N+1 Query           | Too many DB calls          |
| Hot Partition       | Uneven load                |
| SPOF                | One failure breaks all     |
| Retry Storm         | Retries amplify failures   |
| Backpressure        | Producer > Consumer        |
| Idempotency         | Safe retries               |
| Stale Cache         | Old data served            |
| Rate Limiting       | Traffic control            |
| Leader Election     | One coordinator            |
| Distributed Lock    | Mutual exclusion           |
| Quorum              | Majority consistency       |
| Fan-out Write       | Fast reads                 |
| Fan-out Read        | Cheap writes               |
| Out-of-Order Events | Event sequencing           |
| DLQ                 | Failed message storage     |
| Circuit Breaker     | Fail fast                  |
| Schema Migration    | Zero downtime              |
| Multi-Region        | Disaster recovery          |
| Active-Active       | Conflict resolution        |
| CDC                 | Change replication         |
| Dual Writes         | Inconsistency risk         |
| Search Freshness    | Index latency              |
| Rebalancing         | Even distribution          |
| Noisy Neighbor      | Resource contention        |
| Watermarks          | Event-time handling        |
| Exactly Once        | Processing guarantee       |

## Interview Formula (Works for Every Topic)

When an interviewer asks about any of these concepts, structure your answer as:

**Definition → Cause → Impact → Solution → Real-world Example**

Example for **Backpressure**:

* **Definition:** Producers generate data faster than consumers can process it.
* **Cause:** Slow downstream systems or traffic spikes.
* **Impact:** Queue buildup, memory growth, high latency, failures.
* **Solution:** Rate limiting, bounded queues, Kafka, reactive streams, autoscaling.
* **Example:** Kafka consumers lagging behind producers during peak campaign traffic.


Yes. This is actually the format used by Staff/Principal engineers for interview revision. Keep every topic to **6 lines**.

---
# 1. Thundering Herd

**Definition:** Many clients hit the same resource simultaneously, overwhelming the system.

**Cause:** Cache expiry, flash sale, service restart.

**Impact:** CPU spike, DB overload, latency, outage.

**Solution:** Request coalescing, Redis lock, TTL jitter, rate limiting, queueing.

**Real-world Example:** IPL ticket booking, Flipkart Big Billion Days, WhatsApp campaign starts at 9 AM.


---
# 2. Cache Stampede

**Definition:** Multiple requests simultaneously rebuild an expired cache.

**Cause:** Popular cache key expires.

**Impact:** Database receives thousands of identical queries.

**Solution:** Cache warming, Redis lock, TTL jitter, stale cache.

**Real-world Example:** Product details cache expires during Amazon sale.

---

# 3. N+1 Query Problem

**Definition:** One query triggers many additional database queries.

**Cause:** ORM lazy loading.

**Impact:** Slow APIs, increased DB load.

**Solution:** JOINs, eager loading, batch fetching.

**Real-world Example:** Fetch 100 customers → 100 separate order queries.

---

# 4. Hot Partition / Hot Key

**Definition:** One partition receives most of the traffic.

**Cause:** Poor partition key.

**Impact:** One node overloaded while others remain idle.

**Solution:** Better partition key, consistent hashing, repartitioning.

**Real-world Example:** All messages use CustomerID=123.

---

# 5. Single Point of Failure (SPOF)

**Definition:** One failed component brings down the entire system.

**Cause:** Single DB, cache, server, or load balancer.

**Impact:** Complete service outage.

**Solution:** HA, replication, clustering, failover.

**Real-world Example:** Single Redis node crashes.

---

# 6. Retry Storm

**Definition:** Massive retries increase load during failures.

**Cause:** Clients retry immediately.

**Impact:** Service never recovers.

**Solution:** Exponential backoff, jitter, circuit breaker.

**Real-world Example:** Payment API returns 500 → every client retries instantly.

---

# 7. Backpressure

**Definition:** Producers generate data faster than consumers process it.

**Cause:** Slow consumers.

**Impact:** Queue growth, memory issues, latency.

**Solution:** Flow control, Kafka, Reactive Streams, bounded queues.

**Real-world Example:** Kafka producer sends 1M msgs/min while consumer handles only 100K.

---

# 8. Duplicate Requests / Idempotency Gap

**Definition:** Same request executes multiple times.

**Cause:** Retries, network timeout.

**Impact:** Duplicate payments/orders/messages.

**Solution:** Idempotency key, Redis, unique constraint.

**Real-world Example:** User refreshes payment page twice.

---

# 9. Stale Cache / Read-after-Write

**Definition:** Cache serves outdated data after an update.

**Cause:** Cache not refreshed.

**Impact:** Users see old information.

**Solution:** Cache invalidation, write-through, short TTL.

**Real-world Example:** Price updated in DB but cache still shows old value.

---

# 10. Distributed Rate Limiting

**Definition:** Restricts request rates across multiple servers.

**Cause:** Traffic spikes or abuse.

**Impact:** Server overload.

**Solution:** Redis counters, Token Bucket, Sliding Window.

**Real-world Example:** Login API limited to 100 requests/min.

---

# 11. Leader Election

**Definition:** Distributed nodes elect one coordinator.

**Cause:** Multiple nodes require coordination.

**Impact:** Duplicate processing if no leader exists.

**Solution:** ZooKeeper, etcd, Raft.

**Real-world Example:** Kubernetes elects a controller leader.

---

# 12. Distributed Locking

**Definition:** Only one node accesses a shared resource at a time.

**Cause:** Concurrent processing.

**Impact:** Duplicate execution, race conditions.

**Solution:** Redis RedLock, ZooKeeper, etcd.

**Real-world Example:** Only one scheduler triggers monthly billing.

---

# 13. Quorum Reads vs Writes

**Definition:** Majority replicas participate in reads/writes for consistency.

**Cause:** Replicated databases.

**Impact:** Balance between consistency and availability.

**Solution:** Choose R + W > N.

**Real-world Example:** Cassandra, DynamoDB.

---

# 14. Fan-out on Write

**Definition:** Feed generated during writes.

**Cause:** Optimize read performance.

**Impact:** Fast reads, expensive writes.

**Solution:** Push updates during write.

**Real-world Example:** Instagram timeline.

---

# 15. Fan-out on Read

**Definition:** Feed generated during reads.

**Cause:** Reduce write cost.

**Impact:** Slow reads, cheaper writes.

**Solution:** Pull updates on demand.

**Real-world Example:** Twitter/X for celebrity accounts.

---

# 16. Out-of-Order Event Processing

**Definition:** Events arrive in a different order than produced.

**Cause:** Network delays, retries.

**Impact:** Incorrect state.

**Solution:** Sequence numbers, event time, buffering.

**Real-world Example:** Debit event processed before credit.

---

# 17. Dead Letter Queue (DLQ)

**Definition:** Stores failed messages separately.

**Cause:** Processing failures.

**Impact:** Queue blockage avoided.

**Solution:** Retry then move to DLQ.

**Real-world Example:** Invalid JSON in Kafka.

---

# 18. Poison Message

**Definition:** A message that always fails processing.

**Cause:** Corrupt data or application bug.

**Impact:** Infinite retry loop.

**Solution:** DLQ, retry limit.

**Real-world Example:** Missing mandatory field.

---

# 19. Zero-Downtime Schema Migration

**Definition:** Change database schema without downtime.

**Cause:** Production upgrades.

**Impact:** Prevent service interruption.

**Solution:** Expand → Migrate → Contract.

**Real-world Example:** Add nullable column before code deployment.

---

# 20. Circuit Breaker

**Definition:** Stops requests to unhealthy services.

**Cause:** Downstream failures.

**Impact:** Prevents cascading failures.

**Solution:** Open → Half-Open → Closed states.

**Real-world Example:** Netflix Hystrix, Resilience4j.

---

# 21. Cascading Failure

**Definition:** One service failure spreads to dependent services.

**Cause:** Timeouts, retries.

**Impact:** Entire system outage.

**Solution:** Circuit breaker, bulkhead, timeout.

**Real-world Example:** Payment service failure affects checkout.

---

# 22. Split Monolith

**Definition:** Gradually decompose a monolith into microservices.

**Cause:** Scalability and maintainability.

**Impact:** Lower deployment risk.

**Solution:** Strangler Fig Pattern.

**Real-world Example:** Amazon's migration from monolith.

---

# 23. Multi-Region Failover

**Definition:** Redirect traffic to another region during outages.

**Cause:** Regional failures.

**Impact:** High availability.

**Solution:** DNS failover, Global Load Balancer.

**Real-world Example:** AWS Route 53 failover.

---

# 24. Active-Active Conflict Resolution

**Definition:** Resolve concurrent updates from multiple regions.

**Cause:** Simultaneous writes.

**Impact:** Data inconsistency.

**Solution:** CRDTs, version vectors, last-write-wins.

**Real-world Example:** Multi-region banking.

---

# 25. Change Data Capture (CDC)

**Definition:** Streams database changes to downstream systems.

**Cause:** Keep systems synchronized.

**Impact:** Real-time replication.

**Solution:** Debezium, Kafka Connect.

**Real-world Example:** Sync MySQL to Elasticsearch.

---

# 26. Dual Writes

**Definition:** Writing to two systems in the same transaction.

**Cause:** Database + message broker update.

**Impact:** Risk of inconsistent state.

**Solution:** Outbox Pattern, CDC.

**Real-world Example:** Save order + publish Kafka event.

---

# 27. Search Index Freshness

**Definition:** Delay before new data appears in search.

**Cause:** Asynchronous indexing.

**Impact:** Users don't see recent updates.

**Solution:** Incremental indexing, CDC.

**Real-world Example:** LinkedIn profile update not immediately searchable.

---

# 28. Ranking Quality

**Definition:** Relevance of search results to user intent.

**Cause:** Weak ranking algorithms.

**Impact:** Poor user experience.

**Solution:** BM25, vector search, ML ranking.

**Real-world Example:** Google Search.

---

# 29. Rebalancing Shards

**Definition:** Redistribute data evenly across partitions.

**Cause:** Uneven traffic.

**Impact:** Hotspots, latency.

**Solution:** Consistent hashing, shard migration.

**Real-world Example:** Kafka partition rebalance.

---

# 30. Noisy Neighbor

**Definition:** One tenant consumes excessive shared resources.

**Cause:** Shared infrastructure.

**Impact:** Other tenants experience degraded performance.

**Solution:** Resource quotas, isolation, throttling.

**Real-world Example:** Shared Kubernetes cluster.

---

# 31. Watermarks

**Definition:** Define how long stream processors wait for late events.

**Cause:** Event-time processing.

**Impact:** Accurate window computation.

**Solution:** Event-time watermarks.

**Real-world Example:** Apache Flink.

---

# 32. Late-Arriving Events

**Definition:** Events arrive after their expected processing window.

**Cause:** Network delay or retries.

**Impact:** Incorrect aggregations if ignored.

**Solution:** Watermarks, allowed lateness.

**Real-world Example:** IoT sensor uploads delayed by connectivity.

---

# 33. Exactly-Once Processing

**Definition:** Ensures each message affects the system only once.

**Cause:** Duplicate delivery risks.

**Impact:** Prevents duplicate business operations.

**Solution:** Kafka transactions, idempotent producers, transactional consumers.

**Real-world Example:** Banking transaction processing.

---

# 34. Practical Deduplication

**Definition:** Eliminates duplicate processing using unique business identifiers instead of strict exactly-once guarantees.

**Cause:** At-least-once delivery.

**Impact:** Simpler, scalable duplicate prevention.

**Solution:** Idempotency keys, Redis, database unique constraints.

**Real-world Example:** Payment gateway uses Transaction ID to ignore duplicate requests.

---

This compact format (Definition → Cause → Impact → Solution → Real-world Example) is ideal for building a **Principal Engineer System Design Quick Revision Handbook**. It allows you to revise 30+ concepts in under 30 minutes while still recalling enough detail to answer interview follow-up questions confidently.


This structure consistently demonstrates the depth expected in Senior, Staff, and Principal Engineer interviews.


This is a solid list, but for **Senior/Staff/Principal (L5/L6/SMTS/E5)** interviews it is still **not complete**.

Since you're targeting **Principal Software Engineer / Staff Engineer / AI Engineer**, here's the expanded checklist I recommend.

---

# 1. Caching Problems

* Cache Stampede
* Thundering Herd
* Cache Avalanche
* Cache Penetration
* Cache Breakdown
* Read-after-write consistency
* Write-through vs Write-behind
* Write-around cache
* Cache invalidation
* Multi-level cache
* Distributed cache consistency
* Hot keys

---

# 2. Database Problems

* N+1 Queries
* Query optimization
* Slow queries
* Index selection
* Covering indexes
* Composite indexes
* Pagination (Offset vs Cursor)
* Database sharding
* Partition pruning
* Read replicas
* Replication lag
* Quorum reads
* Quorum writes
* Multi-master replication
* CDC
* Dual writes

---

# 3. Distributed Systems

* CAP theorem
* PACELC theorem
* Leader election
* Consensus (Raft/Paxos)
* Split brain
* Distributed locking
* Lease expiry
* Clock skew
* Vector clocks
* Lamport clocks
* Gossip protocol
* Membership detection
* Heartbeats

---

# 4. Messaging Systems

* Retry storm
* Backpressure
* Dead Letter Queue
* Poison messages
* At-most once
* At-least once
* Exactly once
* Practical deduplication
* Idempotency
* Ordering guarantees
* Partition ordering
* Consumer lag
* Rebalancing
* Kafka ISR
* Kafka transactions
* Outbox pattern
* Saga pattern

---

# 5. Scalability

* Horizontal scaling
* Vertical scaling
* Load balancing
* Sticky sessions
* Consistent hashing
* Hot partitions
* Auto scaling
* Rate limiting
* Token bucket
* Leaky bucket
* Sliding window
* Bulkhead pattern
* Circuit breaker
* Graceful degradation

---

# 6. Stream Processing

* Watermarks
* Event time
* Processing time
* Late arriving events
* Windowing
* Session windows
* Tumbling windows
* Sliding windows
* Event replay
* Checkpointing

---

# 7. Search Systems

* Search indexing
* Index freshness
* Ranking quality
* Inverted index
* Elasticsearch sharding
* Synonyms
* Autocomplete
* Faceted search

---

# 8. Storage Systems

* Object storage
* Block storage
* File storage
* LSM Tree
* B+ Tree
* Bloom filters
* HyperLogLog
* Count-Min Sketch
* Merkle Tree

---

# 9. Reliability

* Single point of failure
* Failover
* Multi-region deployment
* Active-active
* Active-passive
* Disaster recovery
* RPO
* RTO
* Chaos engineering
* Health checks
* Self-healing

---

# 10. Microservices

* API Gateway
* Service discovery
* Sidecar
* Service mesh
* Distributed tracing
* OpenTelemetry
* Correlation IDs
* Timeouts
* Retries
* Compensation
* Saga
* CQRS
* Event sourcing

---

# 11. Deployment

* Blue-Green deployment
* Canary deployment
* Rolling deployment
* Feature flags
* Zero downtime deployment
* Schema migration
* Backward compatibility
* Forward compatibility

---

# 12. Multi-Tenant Systems

* Noisy neighbor
* Tenant isolation
* Resource quotas
* Data isolation
* Shared DB vs Separate DB
* Schema per tenant

---

# 13. AI / LLM System Design (Very Important in 2026)

* RAG consistency
* Embedding drift
* Prompt caching
* Semantic caching
* Vector DB sharding
* Hybrid search
* Agent memory
* Multi-agent orchestration
* Context engineering
* Tool calling
* MCP
* A2A
* AI observability
* Guardrails
* Hallucination detection
* Prompt injection
* Model routing
* vLLM scaling
* GPU scheduling
* Token streaming
* AI cost optimization

---

# 14. Security

* Authentication
* Authorization
* JWT
* OAuth2
* OIDC
* mTLS
* Secret management
* Encryption at rest
* Encryption in transit
* Rate limiting
* DDoS mitigation
* WAF

---

# 15. Performance

* p99 latency
* Throughput
* Tail latency
* Head-of-line blocking
* Connection pooling
* Thread pools
* Async I/O
* Backpressure
* JVM GC tuning
* Memory leaks

---

# 16. Observability

* Metrics
* Logs
* Traces
* Distributed tracing
* OpenTelemetry
* Grafana
* Prometheus
* Jaeger
* Alerting
* SLO
* SLA
* Error budgets

---

## Top 50 Must-Master Topics for Principal Engineer Interviews

If you have limited time, prioritize these:

1. Consistent Hashing
2. Sharding
3. CAP Theorem
4. PACELC
5. Quorum Reads/Writes
6. Leader Election
7. Distributed Locking
8. Idempotency
9. Retry Strategies
10. Circuit Breaker
11. Backpressure
12. Rate Limiting
13. Cache Stampede
14. Cache Invalidation
15. Hot Partition
16. CDC
17. Saga Pattern
18. Outbox Pattern
19. CQRS
20. Event Sourcing
21. Kafka Partitioning
22. Consumer Rebalancing
23. Exactly-Once Processing
24. Watermarks
25. Stream Windowing
26. Multi-Region Failover
27. Active-Active Replication
28. Search Indexing
29. Bloom Filters
30. HyperLogLog
31. Merkle Trees
32. Vector Databases
33. RAG Architecture
34. AI Agent Memory
35. Context Engineering
36. Prompt Injection Defense
37. AI Observability
38. Semantic Caching
39. vLLM Inference
40. Kubernetes Autoscaling
41. OpenTelemetry
42. Distributed Tracing
43. Zero-Downtime Deployment
44. Schema Migration
45. Feature Flags
46. Service Mesh
47. Multi-Tenant Isolation
48. Tail Latency Optimization
49. Disaster Recovery (RPO/RTO)
50. Chaos Engineering

For your interview goals (Principal Software Engineer and AI Engineer), mastering these topics—and being able to explain trade-offs,
failure modes, and mitigation strategies—is typically more valuable than memorizing dozens of end-to-end designs like "Design Twitter" or "Design Uber."


# 🚀 Production System Design Scenarios (40 Interview Questions)

A curated collection of **40 production-grade system design interview scenarios** covering scalability, distributed systems, microservices, databases, caching, messaging, consistency, and real-world architecture challenges.

---

# Table of Contents

- [Part 1: Scaling Your Backend](#part-1-scaling-your-backend)
- [Part 2: Microservices & APIs](#part-2-microservices--apis)
- [Part 3: Data Consistency & Replication](#part-3-data-consistency--replication)
- [Part 4: System Design Patterns](#part-4-system-design-patterns)
- [Part 5: Advanced Topics & Interview Prep](#part-5-advanced-topics--interview-prep)

---

# Part 1: Scaling Your Backend

## Handling Millions of Users

### Q1. Design an API for 1 Million Requests per Second
Your backend API must handle **1 million requests per second**.

**Question:**
How would you design the architecture?

---

### Q2. Service Discovery in Auto-Scaling Environments
Service A depends on Services B, C, and D.

All services auto-scale, so IP addresses constantly change.

**Question:**
Why doesn't the system break? How do services discover each other?

---

### Q3. Database Performance Bottleneck
Your database handles:

- 1 million reads
- 1 million writes

Both operations are slow.

Scaling isn't the answer.

**Question:**
How would you improve performance?

---

### Q4. Microservice Communication
Two microservices need to communicate.

**Question:**

- What communication options are available?
- How do you choose between them?

---

### Q5. API Pagination
Your API returns **1 million records**.

**Question:**
How would you design pagination for performance and scalability?

---

### Q6. Monolith to Microservices Migration
A monolith application was extremely fast.

After migrating to microservices over the weekend:

- Same traffic
- Same users
- Performance became much worse

**Question:**
What actually broke?

---

### Q7. Database Sharding Hotspot
You sharded a database by **User ID**.

There are **500 million records**.

One celebrity joins your platform.

Their shard suddenly receives massive traffic.

**Question:**
How do you fix this without downtime?

---

### Q8. Cricket Score System
100 million users refresh the cricket score simultaneously.

Result:

- 100 million database hits
- Within one second

**Question:**
Design a system that survives this load.

---

### Q9. TinyURL Collision
You designed a TinyURL service similar to Bit.ly.

Two users create URLs simultaneously.

Both receive the same short code.

**Question:**
How do you prevent collisions?

---

### Q10. Autocomplete Search
Autocomplete API latency:

- 600 ms
- 10 million concurrent users typing

Users abandon the application.

**Question:**
How do you reduce latency?

---

### Q11. IRCTC vs Flipkart
IRCTC crashes every Tatkal booking.

Flipkart survives Big Billion Days.

Traffic volume is comparable.

**Question:**
What architectural differences explain this?

---

### Q12. Uneven Load Balancing
There are:

- 10 application servers
- One load balancer

One server reaches **95% CPU** while the other nine remain mostly idle.

**Question:**
How can traffic become so uneven?

---

# Part 2: Microservices & APIs

## Service Communication & Data Flow

### Q13. Cascading Failure
Server A crashes.

Traffic shifts to Server B.

Server B crashes.

Eventually every server fails.

**Question:**
What causes this cascading failure?

---

### Q14. Cache Stampede
Redis becomes unavailable for **30 seconds**.

After recovery:

- 1 million requests
- Hit the database within 5 seconds

The database collapses.

**Question:**
How do you prevent cache stampedes?

---

### Q15. Distributed Cache
Three application servers each maintain their own LRU cache.

The load balancer routes the same user to different servers.

**Question:**
Is caching still effective? Why or why not?

---

### Q16. Netflix Recommendation System
Netflix has **300 million users**.

Every watch event updates recommendation models.

**Question:**
How is this typically designed?

---

### Q17. UPI Verification
You send money from PhonePe to Google Pay.

PhonePe cannot directly access Google Pay's database.

**Question:**
How is the UPI ID verified?

---

### Q18. Distributed Tracing
An API request passes through **20 microservices**.

One service fails.

Logs are spread across all services.

**Question:**
How do you identify exactly where the failure occurred?

---

# Part 3: Data Consistency & Replication

## Managing Distributed State & Failures

### Q19. Concurrent Document Editing
Two users edit the same document simultaneously.

One user's changes overwrite the other's.

**Question:**
How do you prevent data loss?

---

### Q20. Git Commit History
GitHub instantly displays:

> This branch is 17 commits behind main.

The repository contains millions of commits.

**Question:**
How does Git compute this efficiently?

---

### Q21. Duplicate Billing
A billing job starts at midnight.

The server crashes at 12:15 AM.

After recovery:

- The job runs again
- 1,000 customers are charged twice

**Question:**
How do you prevent duplicate execution?

---

### Q22. Contradictory Payment Status
A user receives:

- Payment Succeeded
- Five minutes later: Payment Failed

Both messages originate from your system.

**Question:**
How do distributed systems avoid contradictory states?

---

### Q23. JWT Validation
Service A generates JWT tokens.

- Service B validates them.
- Service C logs activity.

A network partition occurs.

The same JWT is:

- Accepted by B
- Rejected by C

**Question:**
How do you ensure consistent validation?

---

### Q24. Shopping Cart Service
Users add items to their shopping cart.

An hour later, the cart disappears.

**Question:**
Design a reliable, persistent, scalable shopping cart service.

---

# Part 4: System Design Patterns

## Architectural Choices & Scalability

### Q25. Global Low-Latency System
Your application serves users in **100 countries**.

Expected latency:

- Less than 100 ms

All data resides in one US data center.

**Question:**
How would you redesign the system?

---

### Q26. Uber Nearby Drivers
Design a system similar to Uber.

You must continuously:

- Update driver locations
- Query nearby drivers efficiently

**Question:**
How would you design it?

---

### Q27. Rate Limiter
Implement rate limiting for a public API.

User tiers:

- Free
- Pro
- Enterprise

**Question:**
How would you build an accurate and scalable rate limiter?

---

### Q28. OLTP vs OLAP
Your SQL database powers both:

- User transactions
- Reporting dashboards

Heavy reporting queries block transactional requests.

**Question:**
How do you separate OLTP and OLAP workloads?

---

### Q29. Order Processing Workflow
A user clicks **Place Order**.

The workflow includes:

1. Inventory
2. Payment
3. Email
4. Shipping

**Question:**
How do you guarantee either all steps succeed or none do?

---

### Q30. Social Media Feed
Design the feed system for an application similar to Instagram.

**Question:**
How do you efficiently generate and deliver personalized feeds?

---

# Part 5: Advanced Topics & Interview Prep

## Production-Grade Distributed Systems

### Q31. Big Data Pipeline
Your platform processes:

- 10 TB of data every day

Real-time analytics are required.

**Question:**
Design the complete data pipeline.

---

### Q32. Multiplayer Game
Design a multiplayer game like Ludo.

Thousands of players need synchronized game state.

**Question:**
How would you achieve real-time synchronization?

---

### Q33. Presence Service
Design a chat application.

Users want to know:

- Online status
- Last seen
- Typing indicator

**Question:**
How would you implement presence?

---

### Q34. DDoS Protection
Your public API receives traffic that is:

- 100× normal

The backend must remain available.

**Question:**
How would you defend the infrastructure?

---

### Q35. CDN Design
Design a global Content Delivery Network.

**Question:**
How would you cache static assets worldwide while minimizing latency?

---

### Q36. CAP Theorem
Explain the CAP Theorem.

**Question:**
During a network partition, how do you choose between:

- Consistency
- Availability

---

### Q37. Notification System
Design a push notification system.

Failures occur during delivery.

**Question:**
How do you guarantee messages are delivered exactly once?

---

### Q38. Password Reset System
Design a secure password reset flow.

Include:

- Request
- Token generation
- Expiration
- Validation
- Password update

**Question:**
How would you build it securely?

---

### Q39. Reverse Proxy vs Load Balancer
Explain:

- Reverse Proxy
- Load Balancer

**Question:**

- What problems does each solve?
- When should each be used?

---

### Q40. Long-Running Background Jobs
Design a system for background processing.

Example:

- Video transcoding
- Image processing
- AI inference

Requirements:

- Reliable
- Scalable
- Fault tolerant

**Question:**
How would you design the processing pipeline?

---

# 📚 Recommended Topics to Master

- Load Balancing
- API Gateway
- Reverse Proxy
- Service Discovery
- Distributed Caching
- Redis
- CDN
- Database Sharding
- Replication
- CQRS
- Event Sourcing
- Kafka
- RabbitMQ
- Pulsar
- gRPC
- REST
- WebSockets
- Consistent Hashing
- Distributed Locking
- CAP Theorem
- PACELC
- Saga Pattern
- Outbox Pattern
- Idempotency
- Circuit Breaker
- Bulkhead
- Retry Pattern
- Distributed Tracing
- OpenTelemetry
- Rate Limiting
- Feature Flags
- Observability
- Kubernetes
- Autoscaling
- Event-Driven Architecture

---

⭐ These 40 production scenarios cover the most frequently asked system design interview questions for **Senior Software Engineer**, **Staff Engineer**, **Principal Engineer**, **Architect**, and **Engineering Manager** roles.

