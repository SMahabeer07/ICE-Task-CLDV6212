# Cloud Development: Group Full Stack Web App Assignment

## Overview

As a **group**, you will research a real-world problem and solve it by building, testing, securing, containerizing, and deploying a **full-stack web application**. Your application must use **Docker** to containerize both the frontend and backend, and **Docker Compose** to run the whole stack locally.

Your work will live in a **public GitHub repository** that demonstrates how your group collaborates using Git feature branches, Pull Requests and professional DevOps workflows. This repository is designed to go straight onto your **GitHub portfolio** to demonstrate your end-to-end cloud development skills to prospective employers.

> 💸 **Free tiers only.** You must complete this entire assignment **without paying for anything**. See [Section 3](#3-free-tier-rules) for the rules.

---

## 1. The Problem You Are Solving

Conduct research into a **real-world issue** that needs solving, then address it with a full-stack web application.

- The problem can come from any domain (e.g., logistics, e-commerce, healthcare, education, or finance).
- You may also design a realistic business scenario (e.g., a real estate broker needing a platform to track client listings and sales pipelines).
- Your research must clearly justify **why the problem matters**, **who it affects**, and **how your application provides a solution**.

---

## 2. Technical Requirements

### 2.1 Backend

The backend **must be built with .NET**. You may choose **one** of the following architectural approaches:

| Option | Description |
|--------|-------------|
| **Azure HTTP Triggers** | Serverless API endpoints using Azure Functions |
| **ASP.NET Core Web API** | A RESTful Web API service |

> If you choose Azure Functions, follow the class guide for containerizing a Functions app. It differs slightly from a standard Web API.

### 2.2 Frontend

You may choose **any modern frontend framework**. Options include:

- Blazor (.NET WebAssembly or Server)
- ASP.NET Core MVC
- Modern JavaScript / TypeScript framework (React, Vite, Vue, Next.js)

### 2.3 Containerization & Orchestration (Docker & Docker Compose)

*A quick refresher on what we expect. You have covered this in class.*

- A valid `Dockerfile` for the **backend** and a separate `Dockerfile` for the **frontend**, each in its own directory
- A root `docker-compose.yml` that orchestrates both services (and an optional database container)
- The full stack must start locally with a single command:

  ```bash
  docker compose up --build
  ```

- Services communicate using Docker network aliases, and configuration is passed through environment variables
- Commit a **`.env.example`** file listing the variables your app needs (with dummy values), and add your real `.env` to `.gitignore`

> **Note:** Docker Compose is for running your stack **locally**. When you deploy, your frontend and backend are deployed as **separate containerized services** on your hosting platform (see [Section 5](#5-deployment)).

### 2.4 Database & Data Persistence

Your application must **securely persist data** using a database or cloud storage provider that has a **free tier**, for example:

- PostgreSQL (e.g., Supabase or Neon free tiers)
- MongoDB (e.g., Atlas free tier)
- A containerized database managed within your `docker-compose.yml` (for **local** development)

> ⚠️ **Deployed data must survive a redeploy.** Free hosting platforms often wipe a container's filesystem when the service restarts, so a database running inside a container is **not** suitable for your live deployment. Use a hosted free-tier database for the deployed app, and keep the Compose database for local use.
>
> Also note that some free databases **pause when inactive** or **expire after a set period**. Check the limits of your chosen provider, and confirm your database is awake and working before your presentation.

### 2.5 API Documentation and Testing

You must provide **one** of the following:

- **Swagger / Swashbuckle** API documentation integrated into the backend application, **or**
- A **Postman Collection** included in the repository and executed automatically within your CI/CD pipeline

### 2.6 Third-Party Services

You are encouraged to integrate external services and APIs **as long as you stay on a free tier**, for example:

- **Supabase / Firebase** (authentication, database)
- **Third-party REST APIs** with free plans (e.g., SendGrid, Twilio, OpenWeather)
- **Payment APIs in test/sandbox mode only** (e.g., Stripe test mode). You must never process real payments.

---

## 3. Free Tier Rules

**Your group must not spend any money on this assignment.**

- Use only services with a genuine **free plan**.
- If a service asks for **credit card or payment details** to sign up, **do not use it**. Choose an alternative.
- Never upgrade a plan, buy credits, or start a "free trial" that converts to a paid plan.
- Free tiers have limits (sleeping services, monthly usage caps, database expiry). **Design around them**, and check them before you commit to a provider. Free tier terms change, so always verify the current limits on the provider's own pricing page.
- The following are free for **public** repositories and are what we expect you to use for your pipeline and images:
  - GitHub Actions
  - GitHub Container Registry or Docker Hub (free plan)
  - CodeQL, Dependabot and secret scanning
  - Trivy (open source)

---

## 4. CI/CD Pipeline (GitHub Actions)

Your project must feature an automated **GitHub Actions** CI/CD pipeline to ensure software stability, security, and continuous delivery.

Your workflow file should automate:

- [ ] **Build & Test:** Compiling the applications and running unit tests or Postman API tests
- [ ] **Docker Build:** Validating multi-container builds via `docker compose build`, or building and pushing frontend/backend images to a free container registry (e.g., Docker Hub or GitHub Container Registry)
- [ ] **Security Scanning:** Running vulnerability and dependency checks on your source code or Docker images (e.g., CodeQL, Trivy, Snyk free plan, or Secret Scanning)
- [ ] **Automated Deployment:** Deploying updates or your containerized services to your live hosting environment upon merging to the `main` branch

> ⚠️ **Security Note:** Never commit sensitive credentials, API keys, database connection strings, or registry tokens into source control. Store all sensitive variables in **GitHub Repository Secrets**.

---

## 5. Deployment

Your full-stack application must be **deployed live as containerized services** on a **free** hosting platform that runs Docker containers.

- **Render** (free web services deployed from a Dockerfile, no credit card required) is a suitable option. Be aware of its free tier behaviour:
  - Free services **spin down after a period of inactivity**, so the first request can take up to about a minute to respond
  - There is a **monthly cap on free instance hours**, and services are suspended if it is used up
  - Its free PostgreSQL database **expires after a fixed period**, so use a different free database for your final deployment
- You may use another platform if it is **genuinely free and does not require payment details**. Confirm with your lecturer before committing to it.

> 🕐 **Before you present:** open your live site a few minutes early so sleeping services and paused databases are awake for your demo.

---

## 6. Version Control and Git Workflow

*A quick refresher. You have practised this in your POE tasks.*

Your repository **must be public** so it can serve as a portfolio piece, and your commit history must demonstrate an industry-standard Git workflow:

- **Do not commit directly to `main`**. Turn on **branch protection** for `main` to enforce this.
- Use **feature branches** for active development
- Use **Pull Requests (PRs)** to merge code into `main`, with a **teammate reviewing** each PR before it is merged

### Group collaboration requirements

- **Every group member** must have their own branches, commits and Pull Requests in the repository
- Each group member must **review** at least one PR from another member
- Use meaningful branch names and commit messages so contributions are easy to trace
- Your individual contribution will be assessed from your repository history, so make sure your commits are made under your **own GitHub account**

---

## 7. Presentation & Live Demo

Your group will present your final deliverable to the class. **All group members must take part.** Your presentation must cover:

1. **The Problem & Solution:** The real-world issue, target users, and architectural choices
2. **Live Application Demo:** Demonstrating key features, user flows, and backend/frontend interactions
3. **Containerization & DevOps Walkthrough:** Demonstrating your Dockerfile configurations, local multi-container spin-up via `docker compose up`, and the automated GitHub Actions pipeline
4. **Collaboration:** Your branches and Pull Request history

**Presentation time limit:** `[to be confirmed by your lecturer]`

---

## 8. README Requirements

Your repository's `README.md` must include:

- The problem, target users and why it matters (your research)
- An architecture diagram or clear description of how the services fit together
- The **live URL** of your deployed application
- Setup instructions to run the project locally with `docker compose up --build`
- A list of the environment variables required (referring to `.env.example`)
- A list of group members and their main contributions

---

## 9. Submission Checklist

- [ ] Problem research and user justification documented in `README.md`
- [ ] `README.md` includes live URL, architecture description, local setup steps and group members
- [ ] .NET backend implemented (Azure Functions or ASP.NET Core Web API)
- [ ] Frontend application integrated with backend endpoints
- [ ] Backend Dockerfile and Frontend Dockerfile created and functional
- [ ] Root `docker-compose.yml` configured to orchestrate both services (and optional local database)
- [ ] `.env.example` committed and real `.env` excluded via `.gitignore`
- [ ] Persistent storage/database configured, connected, and surviving redeploys
- [ ] API documentation (Swagger) or automated Postman test collection
- [ ] GitHub Actions pipeline configured (Build, Test, Docker Build, Security, Deploy)
- [ ] Secrets managed via GitHub Repository Secrets (no hardcoded credentials)
- [ ] Branch protection on `main`, with feature branches and Pull Request history from **every** group member
- [ ] Application deployed live as containerized services using **free tiers only**
- [ ] Presentation prepared with live demo, with all members participating

---

## 10. Assessment

| Section | Marks |
|---------|-------|
| Problem research and justification | `[ ]` |
| Backend and frontend functionality | `[ ]` |
| Docker and Docker Compose | `[ ]` |
| CI/CD pipeline (build, test, security, deploy) | `[ ]` |
| Database and data persistence | `[ ]` |
| Git workflow and group collaboration | `[ ]` |
| Live deployment | `[ ]` |
| Presentation and demo | `[ ]` |
| **Total** | `[ ]` |
