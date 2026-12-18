<p align="center">
  <img src="./assets/banner.svg" alt="Ajay Chakravarthy G — DevOps Engineer | GitLab CI/CD · Kubernetes · AWS · DevSecOps" width="100%" />
</p>

<p align="center">
  <a href="https://ajaychakravarthyg.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-ajaychakravarthyg.github.io-1F5FD6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://ajaychakravarthyg.github.io/AjayChakravarthyG_DevOps_resume.pdf">
    <img src="https://img.shields.io/badge/Resume-Download%20PDF-0B7550?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Download Resume PDF" />
  </a>
  <a href="https://www.linkedin.com/in/g-ajay-chakravarthy/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:ajay.chakravarthyg@gmail.com">
    <img src="https://img.shields.io/badge/Email-ajay.chakravarthyg%40gmail.com-1F2937?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email" />
  </a>
</p>

---

### About Me

I'm a **DevOps Engineer** with **~3 years of hands-on experience** building and operating CI/CD platforms, Kubernetes infrastructure, and DevSecOps guardrails for regulated digital banking platforms at **[Tagit](https://ajaychakravarthyg.github.io/)** (promoted **twice in 2 years**: *Trainee → Associate → DevOps Engineer*).

Most of my day-to-day production work lives in private enterprise GitLab instances — migrating legacy Jenkins setups to modular GitLab CI/CD, running multi-AZ **Amazon EKS** and on-prem **Rancher RKE2** clusters, enforcing compliance-grade supply-chain security, and building AI-assisted engineering workflows. My public GitHub showcases the same engineering discipline across containerization, security-gated CI/CD, and microservice architecture.

- **Open to:** DevOps · Cloud · DevSecOps · SRE · Platform · Release Engineering roles
- **Locations:** Chennai, Bangalore, Hyderabad, Coimbatore (India)

---

### Production Delivery Architecture & Impact

<p align="center">
  <img src="./assets/pipeline.svg" alt="Production Fintech CI/CD, DevSecOps and GitOps Architecture" width="100%" />
</p>

| Area | Production Highlights |
| :--- | :--- |
| **CI/CD Platform** | Migrated from **Jenkins to GitLab CI/CD** with a central orchestrator triggering **15+ downstream pipelines**; authored reusable self-service CI templates used by **50+ developers** across 3 banking products (Java/Maven, Angular, Android & iOS via CocoaPods + Firebase App Distribution). |
| **AWS & Containers** | Built and operate a high-memory Ubuntu EC2 GitLab Runner handling parallel jobs for 50+ devs; automated **Amazon ECR** image builds and deployed microservices to **Amazon EKS** (multi-AZ, internal ALB, CloudFront/WAF) alongside on-prem **Rancher RKE2** via **Argo CD** GitOps. |
| **DevSecOps** | Engineered a **change-aware monorepo security pipeline** scanning only modified components — **cutting scan time by 70%**; integrated **SonarQube** (JaCoCo gates), **Semgrep**, **Mend SCA** client reports, **Trivy**, **SBOM** generation, and **Cosign** image signing. |
| **AI-Assisted DevOps** | Built an **AI code-review bot** (Claude + Gemini APIs) posting structured review threads on GitLab MRs (**80% reduction in manual review time**), plus one-command **Claude Code** product-install workflows pulling releases from Nexus into full Docker stacks. |
| **Observability & Ops** | Configured **Prometheus, Grafana, Elasticsearch, Kibana & Fleet Server** alerting for CPU/memory, disk, pod restarts, and downtime; provide on-call support for Production, Pre-Prod, and SIT banking environments. |

---

### Featured Public Repositories

> Focused on reproducible builds, supply-chain security gates, and clean multi-service container setups.

| Project | Engineering & DevOps Focus | Stack & Links |
| :--- | :--- | :--- |
| **[rentify](https://github.com/ajaychakravarthyg/rentify)** | **Full-stack DevSecOps CI/CD & supply-chain pipeline**: Gitleaks secret scanning, Hadolint Dockerfile linting, Trivy IaC + container CVE gates (SARIF → Security tab), PostGIS integration tests, Docker Compose + Playwright E2E suite, non-root runtime verification, CycloneDX SBOMs, GHCR publishing, and **SLSA build provenance attestation**. | `GitHub Actions` `Trivy` `Gitleaks` `Hadolint` `SBOM` `SLSA` `PostGIS` `FastAPI` `React` `Docker` |
| **[weather-forecast-app](https://github.com/ajaychakravarthyg/weather-forecast-app)** | **Static React SPA + build-once, scan-before-push DevSecOps CI/CD**: zero-backend direct Open-Meteo client (zero cold start) deployed to **GitHub Pages** on push/release and packaged into hardened Alpine **Nginx** with **Trivy** (`CRITICAL/HIGH`) CVE gates, **SARIF** Security tab uploads, **CycloneDX SBOM** generation, weekly CVE rescans, and **GHCR** publishing. | `GitHub Actions` `GitHub Pages` `Trivy` `SBOM` `GHCR` `Nginx` `Docker` `React` · **[Live Demo](https://ajaychakravarthyg.github.io/weather-forecast-app/)** |
| **[Booking-App (Staylo)](https://github.com/ajaychakravarthyg/Booking-App)** | **3-tier, 5-microservice hotel booking platform** with edge JWT verification, Spring Cloud Gateway + Eureka service discovery, circuit breakers, concurrency-safe PostgreSQL availability locking, Docker Compose orchestration, and `Makefile` workflow automation. | `Docker Compose` `Spring Cloud` `Java 21` `PostgreSQL 16` `React 18` `Makefile` |
| **[ajaychakravarthyg.github.io](https://github.com/ajaychakravarthyg/ajaychakravarthyg.github.io)** | **Zero-dependency DevOps portfolio** with automated **GitHub Actions → GitHub Pages** deployment, light/dark theme persistence, structured Schema.org metadata, and downloadable CV. | `GitHub Actions` `GitHub Pages` `HTML/CSS` · **[Live Site](https://ajaychakravarthyg.github.io/)** |

---

### Technical Toolkit

| Domain | Tools & Technologies |
| :--- | :--- |
| **CI/CD & GitOps** | `GitLab CI/CD` `GitLab Runner` `GitHub Actions` `Argo CD` `Jenkins` `Maven` `Gradle` `Nexus` `xcodebuild` |
| **Cloud (AWS)** | `EKS` `ECR` `EC2` `ELB / ALB` `CloudFront & WAF` `VPC` `IAM` `RDS / Aurora` `S3` `Auto Scaling` `CloudWatch` `CloudTrail` `AWS CLI` |
| **Containers & Orchestration** | `Kubernetes` `Rancher RKE2` `Docker` `Podman` `Docker Compose` |
| **DevSecOps & Supply Chain** | `SonarQube` `Semgrep` `Trivy` `Mend (SCA)` `OWASP ZAP` `OSV` `Dependency-Check` `Docker Scout` `Cosign` `SBOM (CycloneDX)` |
| **Observability & Reliability** | `Prometheus` `Grafana` `Elasticsearch` `Kibana` `Fleet Server` `Incident Management` `RCA` |
| **IaC, Scripting & AI Tooling** | `Terraform` `Ansible` `Bash` `Python` `YAML` `Linux (Ubuntu, RHEL, CentOS)` `Git` `Claude Code` `Claude / Gemini APIs` |

---

<p align="center">
  <b>Looking for a DevOps / Cloud / DevSecOps / SRE engineer who owns CI/CD, Kubernetes, and security end-to-end?</b><br />
  <a href="https://ajaychakravarthyg.github.io/">View Full Portfolio</a> &nbsp;·&nbsp;
  <a href="https://ajaychakravarthyg.github.io/AjayChakravarthyG_DevOps_resume.pdf">Download Resume</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/g-ajay-chakravarthy/">Message on LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:ajay.chakravarthyg@gmail.com">ajay.chakravarthyg@gmail.com</a>
</p>
