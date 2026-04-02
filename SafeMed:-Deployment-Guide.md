---

**Group Topic:** AI-Powered Adverse Drug Reaction (ADR) Reporting Platform
**Group Number:** Group 5
**Members:**
- Imadeddin Ouahidi
- Anji Reddy Modugula
- Lohitha Vodnala

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Deployment Requirements](#2-deployment-requirements)
   - 2.1 Software Requirements
   - 2.2 External Services & API Keys
   - 2.3 Network & Port Requirements
3. [Repository Structure](#3-repository-structure)
4. [Environment Configuration](#4-environment-configuration)
5. [Deploying with Docker (Recommended)](#5-deploying-with-docker-recommended)
6. [Deploying without Docker (Manual)](#6-deploying-without-docker-manual)
7. [Deploying the Mobile App](#7-deploying-the-mobile-app)
8. [Seeding Initial Data](#8-seeding-initial-data)
9. [Verifying the Deployment](#9-verifying-the-deployment)
10. [Production Checklist](#10-production-checklist)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. System Overview

SafeMed is a multi-service healthcare application. It is composed of the following services that must all be running for the system to function:

| Service | Technology | Role |
|---|---|---|
| **Frontend** | React 19 | Web user interface |
| **Backend API** | Node.js 20 + Express | REST API server |
| **Consumer** | Node.js 20 | Asynchronous AI processing |
| **MongoDB** | MongoDB 7.0 | Primary database |
| **RabbitMQ** | RabbitMQ 3.12 | Message queue (async events) |
| **MinIO** | MinIO (latest) | File/media object storage |
| **Mobile** | React Native + Expo 54 | iOS and Android app (optional) |

---

## 2. Deployment Requirements

### 2.1 Software Requirements

The following software must be installed on the deployment machine before proceeding:

#### For Docker Deployment (Recommended)

| Software | Minimum Version | Purpose |
|---|---|---|
| **Docker** | 24.0+ | Container runtime |
| **Docker Compose** | 2.20+ | Multi-container orchestration |
| **Git** | Any recent | Cloning the repository |

Install Docker Desktop (includes Docker Compose) from: https://www.docker.com/products/docker-desktop

#### For Manual Deployment (Without Docker)

| Software | Version | Purpose |
|---|---|---|
| **Node.js** | 20.x (LTS) | Backend, frontend, consumer runtime |
| **npm** | 10.x | Package manager |
| **MongoDB** | 7.0 | Database server |
| **RabbitMQ** | 3.12 | Message queue server |
| **MinIO** | Latest | Object storage server |
| **Git** | Any recent | Cloning the repository |

#### For Mobile Deployment

| Software | Version | Purpose |
|---|---|---|
| **Node.js** | 20.x (LTS) | Runtime |
| **Expo CLI** | Latest | Build and run tool |
| **Xcode** | 15+ | iOS builds (macOS only) |
| **Android Studio** | Latest | Android builds |
| **Expo Go app** | Latest | Testing on physical device |

### 2.2 External Services & API Keys

The following external API key is required:

| Service | Required | How to Obtain |
|---|---|---|
| **Google Gemini API** | Yes (for AI features) | Visit https://makersuite.google.com/app/apikey, sign in with a Google account, and create a new API key |

Without the Gemini API key, the application will still run but all AI-powered features (automatic severity classification, multimodal report extraction, red-flag detection) will be disabled.

### 2.3 Network & Port Requirements

The following ports must be available and not blocked by a firewall:

| Port | Service | Protocol |
|---|---|---|
| `3000` | Frontend (Web UI) | HTTP |
| `5001` | Backend API | HTTP |
| `27017` | MongoDB | TCP |
| `5672` | RabbitMQ (AMQP) | TCP |
| `15672` | RabbitMQ Management UI | HTTP |
| `9000` | MinIO API | HTTP |
| `9001` | MinIO Console | HTTP |

---

## 3. Repository Structure

```
GDP-Group5/
└── final_submission/
    └── demo/
        ├── .env.example          ← Environment variable template
        ├── docker-compose.yml    ← Full stack orchestration
        ├── frontend/             ← React web application
        ├── backend/              ← Express.js API server
        ├── consumer/             ← AI background processing service
        └── mobile/               ← React Native mobile app (Expo)
```

---

## 4. Environment Configuration

All services are configured through a single `.env` file at the root of the `demo/` directory.

### Step 1 — Copy the template

```bash
cd final_submission/demo
cp .env.example .env
```

### Step 2 — Edit the `.env` file

Open `.env` in a text editor and update the following values:

```env
# Node Environment — set to "production" for a live deployment
NODE_ENV=production

# MongoDB — change these credentials before deploying to production
MONGO_ROOT_USER=admin
MONGO_ROOT_PASSWORD=your-strong-password-here
MONGO_DB_NAME=adr_system

# RabbitMQ — change these credentials before deploying to production
RABBITMQ_USER=adr_user
RABBITMQ_PASS=your-strong-password-here

# MinIO — change these credentials before deploying to production
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=your-strong-password-here

# JWT — MUST be changed to a long, random secret in production
JWT_SECRET=replace-this-with-a-long-random-secret-string
JWT_EXPIRES_IN=7d

# Gemini AI — paste your API key here
GEMINI_API_KEY=your-gemini-api-key-here

# Frontend URL — update to your domain in production
FRONTEND_URL=http://localhost:3000
```

> **Security Note:** Never commit the `.env` file to version control. The `.gitignore` already excludes it.

---

## 5. Deploying with Docker (Recommended)

This is the simplest and most reliable method. Docker handles all service dependencies automatically.

### Step 1 — Clone the repository

```bash
git clone https://github.com/ImadeddinOuahidi/GDP-Group5.git
cd GDP-Group5/final_submission/demo
```

### Step 2 — Create and configure the environment file

```bash
cp .env.example .env
# Edit .env and add your GEMINI_API_KEY and update passwords
```

### Step 3 — Build and start all services

```bash
docker compose up --build -d
```

This command will:
- Pull all required Docker images (MongoDB, RabbitMQ, MinIO)
- Build the backend, consumer, and frontend images from source
- Start all containers in the background
- Wait for health checks to pass before starting dependent services

> The first run may take 5–10 minutes as Docker downloads images and installs dependencies.

### Step 4 — Seed the database

After all containers are running, populate the medications database:

```bash
# Seed demo users (patient and doctor accounts)
docker exec adr-backend node seed/seedDemoUsers.js

# Seed the medications catalog
docker exec adr-backend node seed/seedMedications.js
```

To reset and re-seed medications from scratch:

```bash
docker exec adr-backend node seed/seedMedications.js --force
```

### Step 5 — Verify all services are running

```bash
docker compose ps
```

All services should show `Up` or `Up (healthy)` status.

### Stopping the application

```bash
docker compose down
```

To stop and also remove all stored data (database, files):

```bash
docker compose down -v
```

### Restarting after changes

If you modify backend or frontend source code:

```bash
docker compose up --build -d
```

---

## 6. Deploying without Docker (Manual)

Use this method if Docker is not available on the target machine.

### Prerequisites

Ensure MongoDB, RabbitMQ, and MinIO are installed and running locally before proceeding.

### Step 1 — Clone the repository

```bash
git clone https://github.com/ImadeddinOuahidi/GDP-Group5.git 
cd GDP-Group5/final_submission/demo
```

### Step 2 — Configure environment variables

```bash
cp .env.example .env
# Edit .env with your credentials and API key
```

### Step 3 — Install and start the Backend

```bash
cd backend
npm install
npm run seed:demo-users
npm run seed:medications
npm start        # production
# or
npm run dev      # development (with auto-reload)
```

The backend will start on port `5000`.

### Step 4 — Install and start the Consumer

Open a new terminal:

```bash
cd consumer
npm install
npm start
```

### Step 5 — Install and start the Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

The frontend will start on port `3001` and be accessible at `http://localhost:3001`.

> **Note:** When running manually, update the `REACT_APP_API_URL` variable to match your backend address:
> ```
> REACT_APP_API_URL=http://localhost:5000/api
> ```

---

## 7. Deploying the Mobile App

### For Development / Testing (Expo Go)

This method allows testing on a physical device without building a native binary.

#### Requirements
- Node.js 20 installed
- Expo Go app installed on the test device (available on App Store and Google Play)
- The test device and the development machine must be on the same Wi-Fi network

#### Steps

```bash
cd mobile
npm install
npx expo start
```

Scan the QR code displayed in the terminal using:
- **iOS:** The native Camera app
- **Android:** The Expo Go app

The mobile app will automatically detect the backend server's IP address from the Expo dev server.

### For Production (Native Build)

To build a standalone `.ipa` (iOS) or `.apk`/`.aab` (Android) for distribution:

#### Install EAS CLI

```bash
npm install -g eas-cli
eas login
```

#### Configure the build

```bash
cd mobile
eas build:configure
```

#### Build for iOS

```bash
eas build --platform ios
```

#### Build for Android

```bash
eas build --platform android
```

> **Note:** iOS builds require an Apple Developer account ($99/year). Android builds require a Google Play Developer account ($25 one-time).

Before building for production, update the API base URL in [mobile/src/config/constants.js](final_submission/demo/mobile/src/config/constants.js):

```js
if (!__DEV__) return 'https://your-production-api-domain.com/api';
```

---

## 8. Seeding Initial Data

The following seed scripts are available inside the backend:

| Command | Description |
|---|---|
| `node seed/seedDemoUsers.js` | Creates demo patient and doctor accounts |
| `node seed/seedMedications.js` | Seeds 76 curated medications across 14 categories |
| `node seed/seedMedications.js --force` | Clears and re-seeds the medications catalog |
| `node seed/seedDemoReports.js` | Seeds sample ADR reports for demo purposes |

**Demo credentials (created by seed):**

| Role | Email | Password |
|---|---|---|
| Patient | patient@demo.com | Demo@123 |
| Doctor | doctor@demo.com | Demo@123 |

---

## 9. Verifying the Deployment

Once all services are running, verify each one:

| Check | URL / Command | Expected Result |
|---|---|---|
| Web frontend | `http://localhost:3000` | Login page loads |
| Backend API | `http://localhost:5001/api/medications` | JSON list of medications |
| RabbitMQ UI | `http://localhost:15672` | RabbitMQ management dashboard |
| MinIO Console | `http://localhost:9001` | MinIO file browser |
| MongoDB | `docker exec adr-mongodb mongosh --eval "db.adminCommand('ping')"` | `{ ok: 1 }` |

---

## 10. Production Checklist

Before going live, ensure the following:

- [ ] All default passwords in `.env` have been replaced with strong, unique values
- [ ] `JWT_SECRET` is set to a long random string (minimum 32 characters)
- [ ] `NODE_ENV` is set to `production`
- [ ] `GEMINI_API_KEY` is a valid, active key
- [ ] `FRONTEND_URL` is set to the actual production domain
- [ ] HTTPS is configured (via a reverse proxy such as Nginx or Traefik)
- [ ] MongoDB, RabbitMQ, and MinIO data volumes are backed up regularly
- [ ] Firewall rules block direct access to ports 27017, 5672, 9000 from the public internet
- [ ] The mobile app's production API URL is updated before building the native binary
- [ ] Demo seed accounts are either removed or have their passwords changed

---

## 11. Troubleshooting

### Containers fail to start

```bash
# View logs for a specific service
docker compose logs backend
docker compose logs mongodb
docker compose logs consumer
```

### Backend cannot connect to MongoDB

Ensure MongoDB is healthy before the backend starts:

```bash
docker compose ps mongodb
# Should show: Up (healthy)
```

If not healthy, check MongoDB logs:

```bash
docker compose logs mongodb
```

### Medications not appearing in the app

Re-run the seed script:

```bash
docker exec adr-backend node seed/seedMedications.js --force
```

### Mobile app cannot reach the backend

- Confirm the phone and laptop are on the same Wi-Fi network
- Confirm the backend is running and accessible at `http://<your-machine-ip>:5001`
- Restart the Expo server: `npx expo start --clear`

### Port already in use

```bash
# Find and kill the process using the port (e.g. 5001)
lsof -i :5001
kill -9 <PID>
```

### Reset everything and start fresh

```bash
docker compose down -v   # removes all containers and data volumes
docker compose up --build -d
docker exec adr-backend node seed/seedDemoUsers.js
docker exec adr-backend node seed/seedMedications.js
```
