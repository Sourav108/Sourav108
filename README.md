# Sourav Saha

Backend engineer building APIs, distributed services and cloud infrastructure in Java, Spring Boot and Go.

I have 4 years of experience building and running production systems at Oracle and Amazon. I am most interested in backend infrastructure, distributed systems, and platforms in healthtech and fintech.

### Experience

- **Oracle Cloud Infrastructure, Compute:** APIs for the lifecycle and status of bare metal and VM instances, and the serial console connection service. I reworked the region build order into a dependency graph so new regions come up faster, fixed recurring region build failures in Terraform, and did the proof of concept and rollout for a Redis to Valkey migration on encrypted clusters.
- **Oracle Health:** workflow orchestration and payer integrations for an intelligent prior authorization platform, with Kafka-based processing and LLM-assisted questionnaire filling.
- **Amazon, Product Safety and Compliance:** work allocation and orchestration services on AWS and DynamoDB.
- **HCL Technologies:** C++ and PL/SQL for manufacturing execution systems.

M.Tech in Computer Science, IIT Kharagpur.

### Tech

- **Languages:** Java, Go, C++, SQL
- **Backend:** Spring Boot, REST, microservices, Kafka, Redis
- **Data:** PostgreSQL, DynamoDB
- **Cloud and infrastructure:** AWS, OCI, Kubernetes, Docker, Terraform

### Selected projects

- **Text-to-Learn** ([code](https://github.com/Sourav108/text-to-learn)): an asynchronous course generation pipeline. Spring Boot API, Go workers, Kafka with a transactional outbox, PostgreSQL and Redis, with idempotent event handling, retries and dead-lettering, provider failover behind circuit breakers, and live progress over server-sent events.
- **Nifty Weekly Pulse** ([live site](https://nifty-weekly-pulse.vercel.app) · [code](https://github.com/Sourav108/nifty-weekly-pulse)): a weekly market snapshot of the Nifty 50, built as a data pipeline. A scheduled GitHub Action fetches daily prices incrementally, computes RSI, distance from the 200-day moving average, biggest movers and sector moves, and renders a static site with a chart page per stock that Vercel deploys after each run. An offline test suite checks the indicator maths and confirms a clean rebuild matches byte for byte.
- **Redis patterns** ([code](https://github.com/Sourav108/redis-distributed-systems)): Spring Boot modules for distributed locks, a sliding-window rate limiter in Lua, cache stampede protection and atomic inventory reservation, with tests.
- **URL Shortener** ([code](https://github.com/Sourav108/url-shortener)): a Spring Boot and MySQL service for short-code generation and redirects, with problem+json errors.

### Writing

I write about system design and software design at [sourav-saha.in](https://sourav-saha.in).

[sourav-saha.in](https://sourav-saha.in) · [LinkedIn](https://www.linkedin.com/in/souravsaha40)
