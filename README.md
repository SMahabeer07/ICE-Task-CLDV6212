# Cloud Development: Full Stack Web App Assignment

## Overview

You will research a real-world problem and solve it by building, testing, securing and deploying a **full stack web application**. Your work will live in a **public GitHub repository** that shows how you collaborate using Git branches, similar to your POE tasks.

This repository is more than an assignment. It can go straight onto your **GitHub portfolio** to demo your skills to prospective employers and strengthen your **LinkedIn profile**.

---

## 1. The Problem You Are Solving

Conduct research into a **real-world issue** that needs to be solved, then solve it with a full stack web app.

- The problem can come from any domain, for example **logistics**, **e-commerce**, and so on.
- You may also make up your own scenario. For example: *a real estate broker who wants an app to track and manage his/her sales.*

Your research should clearly justify why the problem matters and who it affects.

---

## 2. Technical Requirements

### 2.1 Backend

- The backend **must be built with .NET**.

You may choose **one** of the following approaches:

| Option | Description |
|--------|-------------|
| **Azure HTTP Triggers** | The Azure Functions HTTP triggers we have been working on in class |
| **Web API** | An API similar to the ones you have been working on in PROG |

### 2.2 Frontend

You may use **any frontend you wish**. We will be learning **Blazor (.NET)** in class, but the following are also acceptable:

- Blazor (.NET)
- ASP.NET Core MVC Web App
- Any React framework (React, Vite, Vue)

### 2.3 API Documentation and Testing

You may choose **either** of the following:

- **Swashbuckle / Swagger** API documentation included in the project, **or**
- A **Postman collection** that is run automatically via your CI/CD pipeline

### 2.4 Third-Party Services

You may integrate any services you wish, including (but not limited to):

- Supabase
- Firebase
- DigitalOcean
- AWS

---

## 3. CI/CD Pipeline (GitHub Actions)

Your pipeline must be built with **GitHub Actions**, and you must use it **to great effect** to ensure your web app is **stable and secure**. Your pipeline should be doing things such as:

- [ ] Building the application
- [ ] Executing your **Postman tests** (if you chose the Postman option)
- [ ] **Deploying** the application
- [ ] Running **security tests**
- [ ] Any other checks that demonstrate stability and security

---

## 4. Deployment

Your website must be **deployed live** to a hosting platform such as:

- Render
- Netlify
- Another comparable platform

---

## 5. Version Control and Collaboration

- Your repository **can be public**, and this is encouraged so it can be added to your portfolio.
- The repository must **show collaboration** in the same way as your POE tasks, using **Git branches**.
- Your commit history and branch structure will be part of what demonstrates your workflow.

---

## 6. Presentation

In your presentation you will cover the following:

1. **The problem** you are solving
2. **How you decided to solve it**
3. **A demo of the actual web app**, showing:
   - The features
   - The pipeline
   - The tests
   - The **live website** working

---

## 7. Submission Checklist

- [ ] Researched a real-world problem (or a well-justified made-up scenario)
- [ ] .NET backend (Azure HTTP triggers **or** Web API)
- [ ] Frontend of your choice (Blazor, ASP.NET Core MVC, or React/Vite/Vue)
- [ ] API documentation (Swagger/Swashbuckle) **or** Postman collection run in the pipeline
- [ ] GitHub Actions pipeline running tests, deployment and security checks
- [ ] Git branches used to show collaboration
- [ ] Application deployed live (Render, Netlify, etc.)
- [ ] Public GitHub repository
- [ ] Presentation prepared: problem, solution approach, and live demo
