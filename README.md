# Healthcare Provider Portal: Performance Engineering Lab

This project demonstrates my foundation in Performance Engineering during my tenure in the Healthcare domain. Instead of just "running tests," this lab focuses on identifying bottlenecks in high-compliance EHR (Electronic Health Record) systems.

## 🏥 The Scenario
Testing a Provider Portal where 5,000+ practitioners concurrently access patient records, upload medical imaging (DICOM), and process claims.

## 🛠 Tech Stack
* **Tool:** Apache JMeter 5.x
* **Protocol:** HTTP/S, REST API
* **Analysis:** Performance Center / LoadRunner (Historical context)
* **Monitoring:** CloudWatch & custom logs

## 🧪 Test Types Included
1. **Load Test:** Validating 2.0s response times under "Average Daily Volume."
2. **Stress Test:** Finding the "Breakpoint" where the Claims Database starts throwing 500-series errors.
3. **Endurance (Soak) Test:** 8-hour execution to identify memory leaks in the Patient Search module.

## 🧠 Decision Log & Analysis (The "Human" Touch)
* **Why JMeter?** While we used LoadRunner for legacy systems, I introduced JMeter for our microservices move to reduce licensing costs and integrate better with Jenkins.
* **The Bottleneck Found:** During testing, I identified a significant latency in the `GET /patient/records` endpoint. It turned out to be a missing database index on the `ProviderID` column, not a code issue.
* **Correlation Strategy:** Handled complex session tokens and HIPAA-compliant headers using Regular Expression Extractors and JSON Path Post-Processors to maintain state across secure clinical workflows.

---

## 📂 Project Highlights
* Check `/scripts` for the `.jmx` file containing the Thread Group logic.
* Check `/results` for a sample HTML dashboard generated from a 500-user ramp-up.
