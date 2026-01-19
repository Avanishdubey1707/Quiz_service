# 📝 Quiz Service – Quiz Application (Microservice)

## 📌 Overview
The **Quiz Service** is a **Spring Boot microservice** responsible for managing quizzes in the Quiz Application.  
It handles quiz creation, retrieval, and management, and communicates with the **Question Service** to fetch questions related to a quiz.

This service was **extracted from a monolithic Spring Boot quiz application** as part of a migration to a **microservices architecture**.

---

## 🏗️ Architecture
- **Architecture Type:** Microservice
- **Framework:** Spring Boot
- **Build Tool:** Maven
- **Database:** MySQL (or H2 – update as applicable)
- **Communication:** REST APIs
- **Service Discovery:** Eureka Client (optional / future scope)

Each microservice is **independently deployable** and follows **domain-driven separation**.

---

## 📂 Project Structure