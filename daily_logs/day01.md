# Day 01 — Foundations of Data Systems

## 1. Data-Intensive vs Compute-Intensive

Modern applications are mostly **data-intensive**, not compute-intensive.

- **Compute-intensive systems**
  - Bottleneck: CPU
  - Example: scientific simulations, video rendering

- **Data-intensive systems**
  - Bottleneck: data volume, I/O, network
  - Focus: storing, retrieving, processing large amounts of data

**Insight:**
Most backend systems today are data-intensive → system design is about handling data efficiently.

---

## 2. Batch Processing vs Stream Processing

### Batch Processing
- Processes large volumes of data at once
- Runs periodically (e.g., daily jobs)
- High throughput, not real-time

**Example:**
- Generating daily analytics reports

---

### Stream Processing
- Processes data continuously in real-time
- Handles events as they arrive
- Low latency

**Example:**
- Live notifications, fraud detection

---

## 3. Data Systems Abstraction

Traditionally:
- Database → storage  
- Cache → fast access  
- Queue → async communication  

Modern view:
> All of these are **data systems**

### Why?

- They all store/process data
- Boundaries between them are blurred

**Examples:**
- Redis → cache + database + message queue  
- Kafka → message queue + durable storage  

**Insight:**
There is no single tool that solves everything.  
Real systems are built by **combining multiple specialized tools**.

---

## 4. Database vs Message Queue

### Similarity
- Both store data temporarily

### Differences

| Aspect | Database | Message Queue |
|------|--------|--------------|
| Access Pattern | Query-based (random access) | Sequential / stream |
| Performance | Optimized for reads/writes | Optimized for throughput |
| Use Case | Persistent storage | Async communication |

---

## 5. System Design Reality

A single system cannot handle all requirements efficiently.

So:
- Work is broken into smaller tasks
- Each task is handled by a specialized system
- Systems are connected via application logic

**Example Architecture:**
- DB → long-term storage  
- Redis → caching  
- Queue → background jobs  

---

## 6. Three Core System Design Principles

### 1. Reliability
System should:
- Work correctly even when things go wrong
- Handle faults (hardware/software/human errors)
- Maintain expected performance

**In short:**
> Continue working correctly under failure conditions

---

### 2. Scalability
System should:
- Handle growth in:
  - users
  - data
  - traffic

**Goal:**
Maintain performance as system grows

---

### 3. Maintainability
System should:
- Be easy to understand
- Be easy to modify and extend
- Allow multiple engineers to work efficiently

---

## 7. Reliability Deep Dive

A system is reliable if:

- It behaves as expected
- It tolerates user mistakes
- It performs well under expected load
- It prevents unauthorized access and abuse

---

## 8. Faults vs Failures

- **Fault**
  - A component deviates from expected behavior
  - Example: disk crash, bug, network issue

- **Failure**
  - System stops providing correct service to users

**Key Insight:**
> Fault ≠ Failure

Goal:
> Prevent faults from becoming failures

---

## 9. Fault Tolerance

- Systems cannot eliminate faults completely
- Instead, they are designed to **tolerate faults**

**Terms:**
- Fault-tolerant  
- Resilient  

**Principle:**
> Build reliable systems using unreliable components

---

## 10. Real-World Reality

Failures are inevitable at scale:

- Hard disk MTTF: ~10–50 years  
- In a system with 10,000 disks → ~1 disk fails per day  

**Insight:**
Large-scale systems must assume:
> Failures happen all the time

---

## Key Takeaways

- Modern systems are **data-intensive**
- Systems are built by **combining multiple data tools**
- Reliability, scalability, maintainability are core design pillars
- Faults are inevitable → systems must be fault-tolerant
- Real-world system design = handling failure gracefully