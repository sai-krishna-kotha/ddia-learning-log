# Faults, Failures, and Fault Tolerance

## 1. Definitions

### Fault
A fault occurs when a component of the system deviates from its expected behavior.

Examples:
- Disk crash
- Network timeout
- Bug in code
- Server overload

---

### Failure
A failure occurs when the system as a whole stops providing correct service to the user.

Examples:
- API returns wrong data
- Website goes down
- Payment fails incorrectly

---

## 2. Key Distinction

> Fault ≠ Failure

- Fault = internal issue  
- Failure = user-visible problem  

A system can have faults **without failing**, if designed properly.

---

## 3. Goal of System Design

> Prevent faults from turning into failures

This is the core idea behind **reliability engineering**.

---

## 4. Fault Tolerance

A system is fault-tolerant if it:
- Anticipates failures
- Continues to operate despite faults

Also called:
- Resilient systems

---

## 5. Why Faults Are Inevitable

It is impossible to reduce faults to zero because:

- Hardware fails (disks, memory)
- Networks are unreliable
- Humans make mistakes
- Software has bugs

Example:
In a system with 10,000 disks → ~1 disk failure per day

---

## 6. Design Philosophy

> Build reliable systems from unreliable components

Instead of preventing faults:
- Detect them
- Isolate them
- Recover from them

---

## 7. Common Fault-Tolerance Techniques

### Replication
- Multiple copies of data
- If one fails → others serve

### Retries
- Retry failed operations (e.g., network calls)

### Redundancy
- Multiple servers instead of one

### Monitoring & Alerts
- Detect failures early

---

## 8. Real-World Example

When you request data:

1. Request goes to server A  
2. Server A fails (fault)  
3. Load balancer routes to server B  
4. User still gets response  

→ Fault occurred, but no failure

---

## 9. Key Insight

> Systems don’t fail because faults happen  
> Systems fail because faults are not handled properly