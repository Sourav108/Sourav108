# Sourav Saha

[![Website](https://img.shields.io/badge/sourav--saha.in-0A66C2?style=flat-square&logo=googlechrome&logoColor=white)](https://sourav-saha.in) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/souravsaha40)

Backend engineer building APIs, distributed services and cloud infrastructure in Java, Spring Boot and Go.

I have 4 years of experience building and running production systems at Oracle and Amazon. I am most interested in backend infrastructure, distributed systems, and platforms in healthtech and fintech.

Now I am going deep on LLMs. I am building **SahityaGPT**, a small GPT written and trained from scratch on public-domain poetry in English, Hindi and Bengali, and an [LLM Tools learning path](https://sourav-saha.in/tools/llm-tools) on my site: 22 steps with tools that run in the browser, starting with a working tokenizer.

### Experience

- **Oracle Cloud Infrastructure, Compute:** APIs for the lifecycle and status of bare metal and VM instances, and the serial console connection service. I reworked the region build order into a dependency graph so new regions come up faster, fixed recurring region build failures in Terraform, and did the proof of concept and rollout for a Redis to Valkey migration on encrypted clusters.
- **Oracle Health:** workflow orchestration and payer integrations for an intelligent prior authorization platform, with Kafka-based processing and LLM-assisted questionnaire filling.
- **Amazon, Product Safety and Compliance:** work allocation and orchestration services on AWS and DynamoDB.

M.Tech in Computer Science, IIT Kharagpur.

### Tech

**Languages**  
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Backend**  
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![REST](https://img.shields.io/badge/REST-555555?style=flat-square) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Data**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)

**Cloud and infrastructure**  
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square) ![OCI](https://img.shields.io/badge/OCI-C74634?style=flat-square) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

### Selected projects

- **Text-to-Learn** ([code](https://github.com/Sourav108/text-to-learn)): an asynchronous course generation pipeline. Spring Boot API, Go workers, Kafka with a transactional outbox, PostgreSQL and Redis, with idempotent event handling, retries and dead-lettering, provider failover behind circuit breakers, and live progress over server-sent events.
- **Nifty Weekly Pulse** ([live site](https://nifty-weekly-pulse.vercel.app) · [code](https://github.com/Sourav108/nifty-weekly-pulse)): a weekly market snapshot of the Nifty 50, built as a data pipeline. A scheduled GitHub Action fetches daily prices incrementally, computes RSI, distance from the 200-day moving average, biggest movers and sector moves, and renders a static site with a chart page per stock that Vercel deploys after each run. An offline test suite checks the indicator maths and confirms a clean rebuild matches byte for byte.
- **Redis patterns** ([code](https://github.com/Sourav108/redis-distributed-systems)): Spring Boot modules for distributed locks, a sliding-window rate limiter in Lua, cache stampede protection and atomic inventory reservation, with tests.
- **URL Shortener** ([code](https://github.com/Sourav108/url-shortener)): a Spring Boot and MySQL service for short-code generation and redirects, with problem+json errors.

### Writing

I write about system design and software design at [sourav-saha.in](https://sourav-saha.in).
