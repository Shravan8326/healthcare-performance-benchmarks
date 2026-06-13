# ⚡ Healthcare Performance Benchmarks

> **JMeter & LoadRunner** performance engineering suite for high-compliance Healthcare EHR systems — load, stress, endurance & spike testing with bottleneck analysis and release readiness reporting.

---

## 📌 Overview

Built at Deloitte to validate the performance and stability of a high-traffic healthcare provider portal serving patient registration, appointment scheduling, doctor search, and real-time report access under peak outpatient traffic conditions.

**Key outcomes:**
- 📈 35% improvement in peak response time post-optimization
- 🔍 Identified critical bottlenecks in API response, DB queries & session handling
- 📊 Structured benchmarking reports feeding release readiness decisions
- 🧪 Simulated 10,000+ concurrent users across all critical business flows

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Primary Load Tool | Apache JMeter |
| Enterprise Load Tool | LoadRunner |
| Protocol | HTTP/HTTPS, REST API |
| Monitoring | JMeter Listeners, Server-side metrics |
| Reporting | HTML Reports, JTL files, CSV analysis |
| CI Integration | Jenkins |

---

## 🏗️ Test Suite Structure

```
healthcare-performance-benchmarks/
├── jmeter/
│   ├── test-plans/
│   │   ├── patient_registration_load.jmx       # Patient registration flow
│   │   ├── appointment_scheduling_stress.jmx    # Appointment scheduling
│   │   ├── doctor_search_endurance.jmx          # Doctor search endurance
│   │   ├── report_access_spike.jmx              # Report access spike test
│   │   └── full_portal_regression.jmx           # Full portal combined
│   ├── data/
│   │   ├── patient_data.csv                     # Test data for data-driven runs
│   │   └── appointment_slots.csv
│   └── scripts/
│       └── run_tests.sh                         # CLI runner script
├── reports/
│   ├── baseline/                                # Baseline benchmark results
│   └── post-optimization/                       # Results after fixes
├── analysis/
│   └── bottleneck_analysis.md                   # Root cause analysis docs
└── README.md
```

---

## 🧪 Test Scenarios

### 1. Load Test — Patient Registration
Simulates normal peak traffic of concurrent users registering through the portal.

| Parameter | Value |
|---|---|
| Concurrent Users | 500 |
| Ramp-up Period | 5 minutes |
| Test Duration | 30 minutes |
| Think Time | 2–5 seconds |
| Target Response Time | < 2 seconds |

### 2. Stress Test — Appointment Scheduling
Pushes the system beyond normal capacity to find the breaking point.

| Parameter | Value |
|---|---|
| Start Users | 100 |
| Step Increment | +100 every 5 min |
| Max Users | 2,000 |
| Pass Criteria | < 5% error rate |

### 3. Endurance Test — Doctor Search
Validates system stability over an extended period to detect memory leaks or degradation.

| Parameter | Value |
|---|---|
| Concurrent Users | 300 |
| Test Duration | 8 hours |
| Monitoring | Memory, CPU, DB connections |

### 4. Spike Test — Report Access
Validates system recovery from sudden traffic surges.

| Parameter | Value |
|---|---|
| Baseline Users | 100 |
| Spike Users | 2,000 (instant) |
| Spike Duration | 2 minutes |
| Recovery Check | Response back to baseline < 3 min |

---

## 📊 Bottleneck Findings & Fixes

| # | Bottleneck Identified | Layer | Impact | Fix Applied | Improvement |
|---|---|---|---|---|---|
| 1 | N+1 query on patient lookup | Database | High | Query optimization + indexing | 40% DB response improvement |
| 2 | Session creation overhead | Application | High | Session pooling implemented | 25% throughput increase |
| 3 | Uncompressed API payloads | API | Medium | GZIP compression enabled | 30% payload size reduction |
| 4 | No API response caching | API | Medium | Redis cache layer added | 50% reduction in repeat calls |
| 5 | Synchronous report generation | Application | High | Async processing queue | 35% peak response time improvement |

---

## 📈 Results — Before vs After Optimization

| Metric | Before | After | Improvement |
|---|---|---|---|
| Peak Response Time | 4.2s | 2.7s | **35% faster** |
| Throughput (req/sec) | 180 | 290 | **61% increase** |
| Error Rate (peak load) | 8.3% | 0.9% | **89% reduction** |
| 95th Percentile Latency | 6.1s | 3.4s | **44% faster** |

---

## 🚀 Running the Tests

### Prerequisites
```
Apache JMeter 5.5+
Java 11+
```

### Quick Start
```bash
# Clone repo
git clone https://github.com/Shravan8326/healthcare-performance-benchmarks.git
cd healthcare-performance-benchmarks

# Run load test (CLI mode)
jmeter -n -t jmeter/test-plans/patient_registration_load.jmx \
       -l results/load_results.jtl \
       -e -o reports/html/

# Run full portal regression
bash jmeter/scripts/run_tests.sh full
```

---

## 👤 Author

**Redapaka Sravan Kumar**
Performance Engineer | JMeter | LoadRunner | Healthcare Domain
[LinkedIn](www.linkedin.com/in/sravan-redapaka-26s) · [GitHub](https://github.com/Shravan8326)
