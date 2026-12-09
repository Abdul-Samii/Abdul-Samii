<p align="center">
  <img src="assets/header.png" width="100%" alt="Abdul Sami — Cloud, DevOps and Site Reliability Engineering">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/absami/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://dev.to/sami-abd">Engineering blog</a> &nbsp;·&nbsp;
  <a href="https://github.com/Abdul-Samii/project-zero">PROJECT ZERO</a>
</p>

## About me

I'm a software engineer focused on cloud infrastructure, platform engineering and site reliability. I have 3+ years of professional experience, from building backend services to operating containerized workloads and automating cloud deployments.

I'm particularly interested in what happens when systems are under pressure: resource contention, cascading failures, latency and the trade-offs behind reliable infrastructure.

- Master's in Computer Science for Networks at Télécom SudParis, Institut Polytechnique de Paris.
- Previously Software Engineer at Devsinc and Top Rated Plus freelancer on Upwork.
- Looking for a six-month end-of-studies internship in Cloud, DevOps, SRE or Platform Engineering from March 2027.

## Featured experiment — PROJECT ZERO

<a href="https://github.com/Abdul-Samii/project-zero"><img src="assets/project-zero.webp" width="100%" alt="PROJECT ZERO: reserving one of four database connections improved read completion from 0.71% to 99.3% during a booking spike"></a>

**Scaling intelligence, not infrastructure.**

A local ticket-booking system built to explore performance and reliability within a fixed API + database budget of 1 vCPU and 1 GiB RAM.

| Experiment | Measured result |
| :--- | :--- |
| Connection isolation | Read completion: 0.71% → 99.30% during a booking spike (~140×) |
| Mixed workload (before persistent idempotency) | 10,087 successful requests/sec in the best run |
| Adaptive resource allocation | CPU quotas redistributed at runtime without container restarts |
| Failure injection | 49/49 logical bookings recovered without duplicates |

These are separate experiments. The integrated performance targets remain unmet. The repository documents both the improvements and the regressions.

[Explore the repository](https://github.com/Abdul-Samii/project-zero) · [Read the engineering write-up](https://dev.to/sami-abd/1-vcpu-1-gib-ram-no-scaling-out-heres-what-actually-helped-2ann)

## Engineering toolkit

| Area | Technologies |
| :--- | :--- |
| Cloud & Infrastructure as Code | AWS, GCP, Terraform |
| Containers & Platforms | Kubernetes, Docker, Helm |
| Delivery & Automation | Jenkins, GitLab CI, Argo CD, Git, Bash |
| Observability | Prometheus, Grafana, Alertmanager, OpenTelemetry, Elasticsearch, Kibana |
| Systems & Networking | Linux, TCP/IP, DNS, HTTP, IAM |
| Backend & Data | Go, Python, Node.js, PostgreSQL, Kafka |

## Experience beyond personal projects

- **Cloud infrastructure:** Provisioned AWS environments with Terraform and supported containerized deployments for international clients.
- **Production reliability:** Managed Kubernetes workloads, standardized Jenkins pipelines and worked on monitoring and incident troubleshooting.
- **Distributed systems:** Designed an event-driven security analytics platform using AWS EKS, Kafka and centralized observability at Télécom SudParis.
- **Backend engineering:** Worked on Go services for a license management platform and AWS deployments for an AI-powered education SaaS.

## Let's connect

I'm happy to discuss infrastructure experiments, production reliability, distributed systems and engineering opportunities.

[LinkedIn](https://www.linkedin.com/in/absami/) · [DEV Community](https://dev.to/sami-abd)
