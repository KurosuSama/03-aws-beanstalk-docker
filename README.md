# AWS Elastic Beanstalk Docker Stack

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

Automated deployment pipeline for a Java application using **AWS Elastic Beanstalk (Docker Platform)**.

## Project Objective

The goal of this project is to leverage Docker for deploying a Java application to AWS. Unlike standard PaaS deployments that rely on pre-configured server environments, this approach uses containers to ensure the application runs exactly the same way in the cloud as it does locally.

### Technical Comparison: Standard Platform vs. Docker Platform

| Feature | Standard Beanstalk (Tomcat) | Docker Beanstalk |
| :--- | :--- | :--- |
| **Dependency Management** | **Coupled.** The application relies on the specific Java/Tomcat version provided by the AWS host. Upgrading Java requires changing AWS infrastructure settings. | **Decoupled.** The Java version and runtime environment are defined inside the `Dockerfile`. The infrastructure simply runs the container without needing specific tuning. |
| **Configuration** | **Mutable.** Server configurations (like `web.xml` or OS libs) often need to be managed separately or via `.ebextensions`. | **Immutable.** The entire runtime environment (OS, JVM, App Server) is baked into the Docker image definition. |
| **Environment Parity** | **Simulated.** Developers run code on local OS environments that may differ significantly from the Amazon Linux production servers, leading to "works on my machine" issues. | **Guaranteed.** The exact same Docker container used in production is used for local development, ensuring 100% consistency across environments. |

## Technology Stack

**Cloud Infrastructure (AWS):**
* **App Platform:** Elastic Beanstalk (Docker)
* **Load Balancer:** AWS Application Load Balancer (ALB)
* **Database:** Amazon RDS (MySQL)
* **Message Broker:** Amazon MQ (RabbitMQ)
* **Cache:** Amazon ElastiCache (Memcached)
* **Monitoring & Logs:** Amazon CloudWatch

**CI/CD & DevOps:**
* **Pipeline:** GitHub Actions
* **Artifact Storage:** Amazon S3
* **Build Tool:** Maven

### Configuration & Secrets

Sensitive configuration and credentials are strictly separated from the codebase. All critical data is encrypted and managed via GitHub Secrets, which are injected into the application environment during the deployment process.

**Required GitHub Secrets:**

* **AWS Permissions:**
    * `AWS_ACCESS_KEY_ID`
    * `AWS_SECRET_ACCESS_KEY`

* **Application Services:**
    * `DB_END`, `DB_USER`, `DB_PASS` (RDS Connection)
    * `MQ_URL`, `MQ_USER`, `MQ_PASS` (Amazon MQ Message Broker)
    * `MEM_HOST` (ElastiCache Endpoint)

The deployment process is fully automated and triggered by changes to the `main` branch:

1.  **Build & Test:** The workflow initializes the runner and compiles the Java application using Maven to generate the `.war` artifact.
2.  **Container Context:** Unlike traditional deployments, the pipeline bundles the `.war`, `Dockerfile`, and `docker-compose.yml` into a deployment package.
3.  **Versioned Upload:** The package is uploaded to Amazon S3 into a unique directory based on the GitHub Run ID. This guarantees zero overlaps between versions.
4.  **Deployment:** Elastic Beanstalk pulls the bundle, builds the Docker image on the instances (or pulls from registry), and performs a zero-downtime update.
