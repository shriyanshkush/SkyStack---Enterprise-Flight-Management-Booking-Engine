# ✈️ SkyStack — Enterprise Flight Management & Booking Engine

[![Node.js Version](https://img.shields.io/badge/Node.js-v14%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-v4.18-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-v6.10-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-v5.3-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Developer](https://img.shields.io/badge/Developer-Shriyansh%20Kushwaha-FF6B6B?style=for-the-badge)](#-developer--maintainer)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg?style=for-the-badge)](LICENSE)

---

## 📌 Executive Summary

**SkyStack** is a high-performance, enterprise-grade flight management and seat reservation engine developed by **Shriyansh Kushwaha**. Built with **Node.js**, **Express**, **MongoDB**, and **Redis**, SkyStack is designed for microservice modularity, high-concurrency seat reservation control using MongoDB ACID transactions, JWT-backed stateless security, and cloud logging integration (AWS Kinesis Firehose / Kibana).

---

## ✨ Key Features

- 🔐 **Stateless JWT Authentication & Security** — Secure user onboarding (`/register`) and authentication (`/login`) with bcrypt salted password hashing and time-scoped JWT issuance.
- ✈️ **Automated Flight Scheduling** — Dynamic flight creation with configurable aircraft seat layouts (1 to 300 seats) and seat map auto-generation.
- 💺 **Atomic Seat Reservation Engine** — High-concurrency seat booking powered by MongoDB sessions & transactional rollbacks (`$set`, `$inc`) preventing race conditions and double-booking.
- 🔄 **Administrative Reset Controls** — Protected administrative endpoints for instant flight seat map re-initialization.
- ⚡ **Redis High-Speed Caching Layer** — Multi-tier query caching utilizing `ioredis` for ultra-low latency response cycles.
- 🐳 **Dockerized Deployment Ready** — Multi-stage Docker containerization support with built-in `/healthCheck` endpoints for Kubernetes / AWS ECS container health monitoring.
- 📊 **AWS Kinesis Firehose & Kibana Logging** — Real-time structured request/response log streaming for cloud visualization and audit tracking.
- 🧪 **Automated Integration Testing** — Comprehensive test coverage suite using Jest and Supertest.

---

## 🏗️ Architecture & System Design

### High-Level System Architecture

```mermaid
flowchart TD
    Client[📱 Client App / Web Interface] -->|HTTP / JSON| ExpressApp[🌐 Express.js API Gateway]
    
    subgraph Core Engine [SkyStack Platform Engine]
        ExpressApp --> AuthMiddleware[🛡️ Auth & CORS Middleware]
        AuthMiddleware --> Routers[🚦 API Routers]
        
        Routers --> LoginService[🔐 Login & User Service]
        Routers --> FlightService[✈️ Flight Management Service]
        Routers --> SeatService[💺 Seat Reservation Service]
        
        LoginService --> MongoUsers[(🍃 MongoDB: Users)]
        FlightService --> MongoFlights[(🍃 MongoDB: Flights)]
        FlightService --> MongoSeats[(🍃 MongoDB: Seats)]
        
        SeatService -->|ACID Transaction| MongoSeats
        SeatService -->|Atomic Inc| MongoFlights
        
        Routers --> CacheUtil[⚡ Redis Cache Layer]
        CacheUtil --> RedisDB[(🔴 Redis Storage)]
    end
    
    ExpressApp --> Logger[📝 Logger Middleware]
    Logger -->|Log Streams| Firehose[☁️ AWS Kinesis Firehose]
    Firehose --> Kibana[📊 Kibana Analytics Dashboard]
```

### Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        string name
        string email UK
        string password
    }

    FLIGHT {
        ObjectId _id PK
        string airlines
        number numOfSeats
        number numOfBookedSeats
    }

    SEAT {
        ObjectId _id PK
        number seatNumber
        boolean available
        ObjectId flightId FK
        string passengerId
        string passengerName
        number passengerAge
        number passengerPhone
    }

    USERS ||--o{ SEAT : "reserves"
    FLIGHT ||--|{ SEAT : "contains"
```

---

## 🛠️ Technology Stack

| Domain | Technology | Rationale / Purpose |
| :--- | :--- | :--- |
| **Runtime Engine** | Node.js (v14+) | Asynchronous, event-driven JavaScript runtime for high concurrency |
| **Framework** | Express.js | Enterprise routing, middleware pipeline, and REST API foundation |
| **Primary Database** | MongoDB | Document-oriented database with native ACID session transaction support |
| **Caching Layer** | Redis (`ioredis`) | In-memory key-value cache for sub-millisecond query execution |
| **Security & Cryptography**| `jsonwebtoken` & `bcryptjs` | Stateless JWT tokens and salt-hashed password protection |
| **Containerization** | Docker | Immutable deployment packaging and cloud orchestration readiness |
| **Log Analytics** | AWS Kinesis Firehose | Cloud-native stream processing for audit trail & Kibana visualization |
| **Testing Suite** | Jest & Supertest | Automated test execution and API contract validation |

---

## 📂 Project Directory Structure

```
SkyStack/
├── __tests__/                  # Unit & integration tests
│   ├── flights.test.js          # Flight booking & schedule tests
│   ├── seats.test.js            # Seat transaction concurrency tests
│   └── users.test.js            # User authentication tests
├── config/                     # Configuration management
│   └── config.json              # Environment database & secret configs
├── middleware/                 # Request processing pipeline
│   ├── authMiddleware.js        # JWT token verification middleware
│   └── loggerMiddleware.js      # Centralized request/response logger
├── mongodbModels/              # Database models & connections
│   ├── connection.js            # MongoDB connection manager
│   ├── Flight.js                # Flight schema model
│   ├── Seat.js                  # Seat schema model
│   └── Users.js                 # User schema model
├── router/                     # API Route controllers
│   ├── flightRouter.js          # Flight management endpoints
│   ├── loginRouter.js           # Authentication & registration endpoints
│   └── seatRouter.js            # Seat booking & reset endpoints
├── services/                   # Core business logic layer
│   ├── flightService.js         # Flight generation & seat map population logic
│   ├── loginService.js          # User sign-up & authentication logic
│   └── seatService.js           # Atomic seat reservation & transaction logic
├── utils/                      # External integrations & helper utilities
│   ├── fetchDummyToken.js       # Test helper token generator
│   ├── firehoseUtil.js          # AWS Kinesis Firehose logger utility
│   └── redisUtil.js             # Redis client initialization & cache helper
├── app.js                      # Express application setup & middleware assembly
├── server.js                   # HTTP server launcher
├── Dockerfile                  # Production container definition
├── package.json                # Project dependencies & scripts
└── README.md                   # Technical documentation
```

---

## 📡 API Reference & Specifications

### 🔑 Authentication Endpoints

#### 1. Register New User
- **Endpoint**: `POST /register`
- **Auth Required**: No
- **Request Body**:
```json
{
  "name": "Shriyansh Kushwaha",
  "email": "shriyansh@example.com",
  "password": "SecurePassword123"
}
```
- **Success Response (200 OK)**:
```json
{
  "success": 1,
  "userCreated": {
    "_id": "64c9f1a2b3e4d50012a34567",
    "name": "Shriyansh Kushwaha",
    "email": "shriyansh@example.com"
  },
  "authToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### 2. User Login
- **Endpoint**: `POST /login`
- **Auth Required**: No
- **Request Body**:
```json
{
  "email": "shriyansh@example.com",
  "password": "SecurePassword123"
}
```
- **Success Response (200 OK)**:
```json
{
  "success": 1,
  "authToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### ✈️ Flight Management Endpoints

#### 1. Schedule Flight
- **Endpoint**: `POST /flight/scheduleFlight`
- **Auth Required**: Yes (`Authorization: Bearer <token>`)
- **Request Body**:
```json
{
  "airlines": "SkyStack Express",
  "numOfSeats": 150
}
```
- **Success Response (200 OK)**:
```json
{
  "success": 1,
  "flight": {
    "_id": "64c9f2b3c4d5e600789a0123",
    "airlines": "SkyStack Express",
    "numOfSeats": 150,
    "numOfBookedSeats": 0
  },
  "seats": [ ... ]
}
```

---

### 💺 Seat Reservation Endpoints

#### 1. Reserve Seat
- **Endpoint**: `POST /seat/reserve`
- **Auth Required**: Yes (`Authorization: Bearer <token>`)
- **Request Body**:
```json
{
  "flightId": "64c9f2b3c4d5e600789a0123",
  "seatNumber": 12,
  "passengerName": "Shriyansh Kushwaha",
  "passengerAge": 24,
  "passengerPhone": 9876543210
}
```
- **Success Response (200 OK)**:
```json
{
  "success": 1,
  "message": "Seat is successfully booked",
  "seat": {
    "_id": "64c9f2b3c4d5e600789a0124",
    "seatNumber": 12,
    "available": false,
    "flightId": "64c9f2b3c4d5e600789a0123",
    "passengerId": "64c9f1a2b3e4d50012a34567",
    "passengerName": "Shriyansh Kushwaha",
    "passengerAge": 24,
    "passengerPhone": 9876543210
  }
}
```

#### 2. Reset All Flight Seats (Admin Only)
- **Endpoint**: `POST /seat/reset`
- **Auth Required**: Yes (Admin Email Authorization: `admin@sukasaair.com`)
- **Request Body**:
```json
{
  "flightId": "64c9f2b3c4d5e600789a0123"
}
```
- **Success Response (200 OK)**:
```json
{
  "success": 1,
  "message": "Reset Successful",
  "updatedSeats": { ... }
}
```

---

### 🩺 System Health Check

#### 1. Health Status
- **Endpoint**: `GET /healthCheck`
- **Auth Required**: No
- **Response**: `"I am healthy"`

---

## ⚡ Quick Start & Installation Guide

### Prerequisites

Ensure you have the following installed on your system:
- **Node.js** (v14.0.0 or higher)
- **MongoDB** (v4.4 or higher with Replica Set support for ACID transactions)
- **Redis Server** (v6.0 or higher)
- **Git** & **npm**

### Step 1: Local Installation

```bash
# Clone the repository
git clone https://github.com/shriyanshkushwaha/SkyStack.git
cd SkyStack-main/SkyStack-main

# Install dependencies
npm install
```

### Step 2: Environment Configuration

Inspect and update `config/config.json` to match your local setup:

```json
{
  "test": {
    "mongodb": {
      "MONGO_URI": "mongodb://localhost:27017/SukasaAir"
    },
    "redis": {
      "host": "localhost",
      "port": 6379
    },
    "authSecret": "your_jwt_secret_key_here"
  }
}
```

### Step 3: Launch Services

```bash
# Start MongoDB (ensuring Replica Set mode if using transactions)
mongod

# Start Redis
redis-server

# Run SkyStack backend engine in development mode
npm run dev

# Run in production mode
npm start
```

Default Application Port: `http://localhost:8081`

---

## 🐳 Docker Containerization

To run SkyStack inside a Docker container:

```bash
# Build the Docker image
docker build -t skystack-engine .

# Run the container mapping port 8081
docker run -d -p 8081:8081 --name skystack-app skystack-engine
```

---

## 🧪 Testing Suite

SkyStack includes an automated test suite powered by **Jest** and **Supertest**.

```bash
# Run test suite with coverage report
npm test
```

---

## 👤 Developer & Maintainer

Developed with ❤️ by **Shriyansh Kushwaha**.

| Developer | Role & Focus Areas | Profile |
| :--- | :--- | :--- |
| **Shriyansh Kushwaha** | **Lead Developer & System Architect**<br>• Core System Architecture & Backend Platform Engine<br>• Real-time Seat Reservation & Transactional Optimization<br>• Microservices Architecture, API Infrastructure & Documentation | [![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat&logo=github)](https://github.com/) |

---

## 📜 License

This project is open-source and released under the **[ISC License](LICENSE)**.

```
Copyright (c) 2026 Shriyansh Kushwaha
```
