# Sourav Saha

Backend engineer. I build APIs and distributed services in Java, Spring Boot and Go, and run them on AWS, OCI and Kubernetes.

I have 4 years of experience on production backend systems at Oracle and Amazon:

- **Oracle Cloud Infrastructure, Compute:** APIs for the lifecycle and status of bare metal and VM instances, the serial console connection service, and the tooling that brings the service up in new regions.
- **Oracle Health:** workflow orchestration and payer integrations for an intelligent prior authorization platform, with Kafka-based processing and LLM-assisted questionnaire filling.
- **Amazon, Product Safety and Compliance:** work allocation and orchestration services on AWS and DynamoDB.

M.Tech in Computer Science, IIT Kharagpur.

### Tech

Java · Spring Boot · Go · REST · Microservices · Kafka · Redis · PostgreSQL · DynamoDB · AWS · OCI · Kubernetes · Docker · Terraform

### Selected projects

- **[Text-to-Learn](https://github.com/Sourav108/text-to-learn):** an asynchronous course generation pipeline. Spring Boot API, Go workers, Kafka with a transactional outbox, PostgreSQL and Redis, with idempotent event handling, retries and dead-lettering, provider failover behind circuit breakers, and live progress over server-sent events.
- **[Serial System](https://github.com/Sourav108/serial-system):** a horizontally scalable serial number service in Java with a C++ client. Stateless instances allocate contiguous ranges through row-level locking in a shared database, checked by a concurrent test across two instances.
- **[Redis patterns](https://github.com/Sourav108/redis-distributed-systems):** Spring Boot modules for distributed locks, a sliding-window rate limiter in Lua, cache stampede protection and atomic inventory reservation, with tests.
- **Nifty Weekly Pulse:** a weekly market snapshot of the Nifty 50, built as a Python data pipeline. A scheduled GitHub Action fetches daily prices incrementally, computes RSI, distance from the 200-day moving average, biggest movers and sector moves, and renders a static site with a chart page per stock that Vercel deploys after each run. An offline test suite checks the indicator maths and confirms a clean rebuild matches byte for byte.
- **[URL Shortener](https://github.com/Sourav108/url-shortener):** a Spring Boot and MySQL service for short-code generation and redirects, with problem+json errors.

### Writing

I write about system design and software design at [sourav-saha.in](https://sourav-saha.in).

[sourav-saha.in](https://sourav-saha.in) · [LinkedIn](https://www.linkedin.com/in/souravsaha40)
