 
# E Wallet Payment System

![E_Wallet_Payment_System](https://user-images.githubusercontent.com/105907169/203858500-b46d1c83-03c3-4842-b3f4-bdeefaa22d43.jpg)



## **WEB SERVICE : REST A.P.I.**


# 💸 AI-Powered Digital Wallet with Fraud Detection

A **comprehensive and secure digital wallet application** built using **Java Spring Boot microservices** and a **Python-based AI fraud detection system**.  
It provides seamless wallet management, secure authentication, and real-time fraud monitoring — ensuring **speed, scalability, and trust**.

---

## ✨ Core Features

- 🔐 **Secure User Management:** End-to-end registration, authentication, and role-based authorization using **Spring Security + JWT**.  
- 💰 **Wallet Operations:** Create wallets, check balances, and perform instant fund transfers.  
- 💳 **Transaction Processing:** Robust credit/debit handling with detailed transaction history.  
- 🧾 **Payment Gateway Integration:** Integrated with **Razorpay** for adding funds, featuring strong error handling and reconciliation logic.  
- 🤖 **AI-Powered Fraud Detection:**  
  - Built with **Python + Isolation Forest (Scikit-learn)**.  
  - Analyzes transactions asynchronously in real-time via **RabbitMQ**.  
  - Flags suspicious activity without slowing transaction processing.  
- 🌐 **Centralized API Gateway:** Unified entry point with routing, load balancing, and JWT validation.  
- 🔍 **Service Discovery:** Dynamic registration and lookup via **Netflix Eureka**.  

---

## 🏛️ System Architecture

This project follows a **distributed microservices architecture** for scalability, resilience, and modularity.

**Key Microservices:**
| Service | Description |
|----------|--------------|
| `api-gateway` | Handles routing, load balancing, and JWT authentication. |
| `service-registry` | Implements service discovery using **Netflix Eureka**. |
| `user-service` | Manages users, authentication, and JWT token generation. |
| `wallet-service` | Handles wallet creation, balance, and fund transfers. |
| `transaction-service` | Logs and manages financial transactions, publishing events to **RabbitMQ**. |
| `fraud-detection-service` | Python microservice that consumes transaction events and flags anomalies via **Isolation Forest ML model**. |

**Communication:**  
- REST APIs for synchronous requests.  
- RabbitMQ for asynchronous event handling.

---

## 🧠 AI Fraud Detection Workflow

1. A new transaction is processed by the `transaction-service`.  
2. The transaction details are published to a **RabbitMQ** queue.  
3. The `fraud-detection-service` consumes this event asynchronously.  
4. The pre-trained **Isolation Forest** model analyzes the transaction for anomalies (amount, frequency, time, etc.).  
5. Suspicious activity triggers alerts or temporary account locks via the `user-service`.  

---

## 🛠️ Tech Stack

| Category | Technologies |
|-----------|---------------|
| **Backend** | Java 17, Spring Boot 3, Spring Security, Spring Cloud, Flask (Python), Maven |
| **Database** | PostgreSQL, H2 (testing) |
| **Security** | JWT, BCrypt password hashing |
| **AI/ML** | Scikit-learn (Isolation Forest), Pandas |
| **DevOps** | Docker, Docker Compose, GitHub Actions (CI/CD), AWS (conceptual) |
| **Messaging Queue** | RabbitMQ |
| **API Docs** | Swagger / OpenAPI |
| **Tools** | Git, Postman, IntelliJ IDEA |

---

## 🔐 Security Overview

- **Authentication:** Stateless **JWT tokens** generated upon successful login.  
- **Authorization:** Role-based access control for restricted endpoints (e.g., USER, ADMIN).  
- **Password Encryption:** **BCrypt** algorithm for hashing before DB storage.  
- **API Gateway Protection:** Internal services hidden behind the gateway, which validates all tokens.

---

## 🚀 Getting Started

### ✅ Prerequisites

- Java 17+
- Apache Maven
- Docker & Docker Compose
- PostgreSQL instance
- RabbitMQ server

### ⚙️ Setup & Installation

```bash
# Clone repository
git clone https://github.com/your-username/e-wallet-backend.git
cd e-wallet-backend

# Update configurations
# Modify application.yml or application.properties files with DB and RabbitMQ credentials

# Build project
mvn clean install -DskipTests

# Run using Docker Compose
docker-compose up --build

 

