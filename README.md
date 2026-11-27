## Canary Release Traffic Sampling Adequacy for Regression Detection

## Project Overview

This capstone project investigates the effectiveness of Canary release traffic sampling for detecting software performance regressions using the EasyCart full-stack application.

The system uses two application versions: a stable Baseline version and a Canary version. A configurable traffic router distributes incoming requests between these versions based on a specified traffic percentage.

A controlled latency regression is introduced into the Canary application to evaluate regression detection. When the average Canary response latency exceeds a predefined threshold after collecting sufficient samples, the system automatically redirects new traffic to the stable Baseline version.

## Project Objectives

- Implement a configurable Canary release framework.
- Evaluate traffic distribution at different Canary percentages.
- Monitor application performance using real-time metrics.
- Simulate controlled performance regressions.
- Implement threshold-based regression detection.
- Demonstrate automated rollback to the stable application.
- Investigate the relationship between traffic percentage, sample size and regression detection capability.

## Key Features

- Configurable Canary traffic allocation from 0% to 100%.
- Randomized traffic routing.
- Independent Baseline and Canary application instances.
- Real-time performance monitoring.
- Controlled latency regression simulation.
- Automated regression detection and rollback.
- REST APIs for configuration and statistics.
- Grafana dashboards for performance visualization.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, Vite |
| Backend | Java, Spring Boot |
| Database | MySQL |
| Traffic Router | Java, Spring Boot REST API |
| Instrumentation | Spring Boot Actuator, Micrometer |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Version Control | Git and GitHub |

## System Architecture

The system follows a configurable traffic routing architecture.

Client → Traffic Router → Baseline / Canary → Performance Monitoring → Regression Detection → Automated Rollback

Prometheus collects application metrics exposed through Spring Boot Actuator and Micrometer. Grafana visualizes the collected metrics, while the traffic router evaluates Canary latency and performs automated rollback.

## Application Ports

| Service | Port | URL |
|---|---|---|
| Baseline Backend | 8081 | http://localhost:8081 |
| Canary Backend | 8082 | http://localhost:8082 |
| Traffic Router | 8083 | http://localhost:8083 |
| React Frontend | 5173 | http://localhost:5173 |
| Prometheus | 9090 | http://localhost:9090 |
| Grafana | 3000 | http://localhost:3000 |

## Prerequisites

- Java JDK
- Maven
- Node.js and npm
- MySQL Server
- Prometheus
- Grafana
- Git
- IntelliJ IDEA or Visual Studio Code

## Installation and Execution

1. Clone the GitHub repository.
2. Open the project in IntelliJ IDEA or Visual Studio Code.
3. Configure the MySQL database and application properties.
4. Start the Baseline Spring Boot application on port 8081.
5. Start the Canary Spring Boot application on port 8082.
6. Start the traffic router on port 8083.
7. Install frontend dependencies using `npm install`.
8. Start the frontend using `npm run dev`.
9. Start Prometheus and Grafana.
10. Configure the Canary traffic percentage and execute synthetic login requests.

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/users/login | Routes login requests to Baseline or Canary |
| GET | /api/router/config | Retrieves current routing configuration |
| POST | /api/router/config?percentage=10 | Updates Canary traffic percentage |
| GET | /api/router/stats | Retrieves routing statistics and rollback metrics |
| GET | /actuator/health | Checks application health |
| GET | /actuator/prometheus | Exposes performance metrics when enabled |

## Experimental Results

### Traffic Sampling Evaluation

| Configured Canary Traffic | Total Requests | Canary Requests | Observed Canary Traffic |
|---|---|---|---|
| 10% | 30 | 3 | 10.00% |
| 30% | 30 | 12 | 40.00% |
| 50% | 30 | 17 | 56.67% |

The observed traffic percentages vary because the system uses probabilistic random routing.

### Regression Detection and Rollback

| Parameter | Recorded Result |
|---|---|
| Latency Threshold | 300 ms |
| Canary Latency Samples | 5 |
| Average Canary Latency | 542.1 ms |
| Total Requests | 260 |
| Baseline Requests | 255 |
| Canary Requests | 5 |
| Actual Canary Traffic | 1.92% |
| Rollback Triggered | True |
| Configured Canary Traffic After Rollback | 0% |

The experimental results demonstrate that the system detected the controlled latency regression and automatically stopped new traffic allocation to the Canary version.

## Performance Monitoring

The monitoring framework supports observation of:

- Login request distribution.
- HTTP request rate.
- Response latency.
- JVM heap memory usage.
- CPU utilization.
- Application health.
- HTTP response status.
- Regression detection and rollback status.

## Automated Rollback Mechanism

1. Incoming requests are distributed between Baseline and Canary.
2. Canary response latency is measured.
3. A minimum of five Canary latency samples is collected.
4. Average Canary latency is compared against the 300 ms threshold.
5. If the average latency exceeds the threshold, rollback is triggered.
6. The configured Canary traffic percentage is reduced to 0%.
7. New requests are redirected to the stable Baseline application.

## Project Limitations

- The framework operates in a local, single-machine environment.
- Statistical sampling adequacy requires additional experimental trials.
- Production-scale performance has not been validated.
- False-positive and false-negative detection rates require further evaluation.
- Comprehensive security and concurrent workload testing remain future work.

## Future Enhancements

- Adaptive Canary traffic allocation.
- Statistical regression detection algorithms.
- Dynamic latency thresholds.
- Error-rate-based regression detection.
- Docker and Kubernetes deployment.
- CI/CD pipeline integration.
- Automated performance testing.
- Cloud-based deployment.
- Advanced monitoring and alerting.

## Team Members

| Name | University ID |
|---|---|
| A. Raghuram | 2300033413 |
| Ch. Akhil | 2300033509 |
| Omer | 2300032300 |
| S. Guna Sekhar | 2300039164 |

## Faculty Guide

**V. Srinivasa Rao  
Professor, Department of CSE-2**

## Institution

Koneru Lakshmaiah Education Foundation  
(Deemed to be University)

Department of Computer Science and Engineering

Academic Year: 2026–2027

## Sustainable Development Goal

SDG 9 – Industry, Innovation and Infrastructure.

The project contributes to the development of reliable digital infrastructure by demonstrating controlled software deployment, performance monitoring and automated recovery mechanisms.

## Conclusion

The proposed Canary release framework demonstrates configurable traffic sampling, application performance monitoring, latency-based regression detection and automated rollback. It provides an experimental foundation for investigating safer software release strategies and improving software deployment reliability.


**Developed as a B.Tech Computer Science and Engineering Capstone Project.**
