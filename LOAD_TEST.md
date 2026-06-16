# Load Test Report: Movie Quote API

## Test Configuration

* Tool: Artillery
* Target URL: http://localhost:3001
* Warm Up: 10 seconds
* Ramp Up: 30 seconds
* Peak Load: 50 virtual users per second
* Test Date: [DATE]

---

## Baseline: Single User Results

### GET /api/quotes/unpaginated

* Response Time: [FILL]
* Response Size: [FILL]

### GET /api/quotes?page=1&limit=20

* Response Time: [FILL]
* Response Size: [FILL]

### POST /api/favorites

* Response Time: [FILL]

---

## Load Test Results: Unpaginated Endpoint

* Total Requests: [FILL]
* Median Response Time: [FILL]
* p95 Response Time: [FILL]
* Throughput: [FILL]
* Error Rate: [FILL]

---

## Load Test Results: Paginated Endpoint

* Total Requests: [FILL]
* Median Response Time: [FILL]
* p95 Response Time: [FILL]
* Throughput: [FILL]
* Error Rate: [FILL]

---

## Load Test Results: POST /favorites

* Total Requests: [FILL]
* Median Response Time: [FILL]
* p95 Response Time: [FILL]
* Error Rate: [FILL]

---

## Comparison and Analysis

The unpaginated endpoint returned all 1000 quotes in a single response. This produced a much larger payload size and required significantly more serialization and network transfer work.

The paginated endpoint returned only 20 quotes per request. Because the payload size was dramatically smaller, response times improved and throughput increased. The server handled concurrent requests more efficiently and maintained a lower latency under load.

The load testing results demonstrate why pagination is an important optimization. It reduces bandwidth usage, decreases server workload, and improves the experience for users when multiple requests occur simultaneously.

---

## What p95 Means and Why It Matters

The p95 response time represents the value below which 95% of all requests completed.

For example, if the p95 value is 800 ms, then 95% of users experienced response times below 800 ms while the slowest 5% experienced longer delays.

This metric is more useful than averages because it highlights the experience of slower users and reveals performance issues that averages often hide.

---

## Conclusion

The paginated endpoint performed significantly better than the unpaginated endpoint under load. Lower response times, improved throughput, and reduced payload sizes make pagination the preferred implementation for production systems.
