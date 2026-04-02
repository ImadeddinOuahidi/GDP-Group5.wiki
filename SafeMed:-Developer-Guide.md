---

**Group Topic:** AI-Powered Adverse Drug Reaction (ADR) Reporting Platform
**Group Number:** Group 5
**Members:**
- Imadeddin Ouahidi
- Anji Reddy Modugula
- Lohitha Vodnala

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tools and Services Used](#2-tools-and-services-used)
3. [Setting Up a Development Environment](#3-setting-up-a-development-environment)
4. [Configuring External Services with Your Own Accounts](#4-configuring-external-services-with-your-own-accounts)
5. [Running the Code for Development and Testing](#5-running-the-code-for-development-and-testing)
6. [Project Structure Reference](#6-project-structure-reference)

---

## 1. Project Overview

SafeMed is a full-stack healthcare web and mobile application that allows patients to report adverse drug reactions (ADRs) — unwanted or harmful effects caused by medications — using text, voice recordings, and photos. An AI pipeline automatically extracts structured data from these reports and classifies their severity. Healthcare providers (doctors) can then review, triage, and monitor these reports through a dedicated dashboard.

The system consists of six services that work together:

```
┌─────────────────┐     ┌─────────────────┐
│  Web Frontend   │     │  Mobile App     │
│  (React)        │     │  (React Native) │
└────────┬────────┘     └────────┬────────┘
         │                       │
         └──────────┬────────────┘
                    │ HTTP REST
         ┌──────────▼────────────┐
         │     Backend API       │
         │  (Node.js / Express)  │
         └──┬──────┬──────┬──────┘
            │      │      │
     ┌──────▼─┐ ┌──▼───┐ ┌▼────────┐
     │MongoDB │ │MinIO │ │RabbitMQ │
     │  (DB)  │ │(Files│ │ (Queue) │
     └────────┘ └──────┘ └────┬────┘
                               │
                    ┌──────────▼────────┐
                    │ Consumer Service  │
                    │  (AI Processing)  │
                    └───────────────────┘
```

---

## 2. Tools and Services Used

### Languages

| Language | Where Used |
|---|---|
| JavaScript (ES2022) | Backend, Frontend, Consumer, Mobile |
| JSX | React and React Native components |

### Frameworks and Libraries

#### Backend (`/backend`)

| Tool | Version | Purpose |
|---|---|---|
| Node.js | 20.x | JavaScript runtime |
| Express.js | 4.19.2 | HTTP API framework |
| Mongoose | 7.0+ | MongoDB object modelling |
| jsonwebtoken | 9.0.2 | JWT-based authentication |
| bcryptjs | 2.4.3 | Password hashing |
| express-validator | 7.0.1 | Request input validation |
| Helmet | 8.1.0 | HTTP security headers |
| express-rate-limit | 8.2.1 | Rate limiting |
| express-mongo-sanitize | 2.2.0 | MongoDB injection prevention |
| Multer | 1.4.5 | File upload handling |
| Sharp | 0.34.4 | Image processing |
| fluent-ffmpeg | 2.1.3 | Audio processing |
| Fuse.js | 7.1.0 | Fuzzy search |
| fast-levenshtein | 3.0.0 | String distance matching |
| natural | 8.1.0 | Phonetic NLP matching |
| amqplib | 0.10.4 | RabbitMQ client |
| minio | 8.0.5 | MinIO/S3 client |
| Winston | 3.18.3 | Logging |
| nodemailer | 6.9.16 | Email notifications |
| nodemon | 3.1.9 | Auto-reload in development |

#### Frontend (`/frontend`)

| Tool | Version | Purpose |
|---|---|---|
| React | 19.1.1 | UI framework |
| React Router DOM | 7.9.1 | Client-side routing |
| Material-UI (MUI) | 7.3.4 | UI component library |
| Axios | 1.12.2 | HTTP client |
| Unstated-next | 1.1.0 | Lightweight state management |

#### Mobile (`/mobile`)

| Tool | Version | Purpose |
|---|---|---|
| React Native | 0.81.5 | Mobile UI framework |
| Expo SDK | 54 | Development toolchain |
| React Navigation | 6.x | Screen navigation |
| Expo SecureStore | — | Encrypted local storage |
| Expo Camera | — | Camera access |
| Expo AV | — | Audio/video recording |
| Expo ImagePicker | — | Photo library access |
| Expo Speech Recognition | — | Voice-to-text |

#### Consumer (`/consumer`)

| Tool | Version | Purpose |
|---|---|---|
| Node.js | 20.x | Runtime |
| amqplib | — | RabbitMQ message consumer |
| @google/generative-ai | 0.21.0 | Gemini AI SDK |
| Mongoose | — | Database access |

### Infrastructure Services

| Service | Version | Purpose | Runs via |
|---|---|---|---|
| MongoDB | 7.0 | Primary database | Docker |
| RabbitMQ | 3.12 | Async message queue | Docker |
| MinIO | Latest | File/media object storage | Docker |

### External APIs

| API | Purpose | Required |
|---|---|---|
| Google Gemini API | AI severity analysis, data extraction | Yes (for AI features) |

### Developer Tooling

| Tool | Purpose |
|---|---|
| Docker Desktop | Running infrastructure services locally |
| Docker Compose | Orchestrating all services together |
| Git | Version control |
| VS Code (recommended) | Code editor |
| Postman / Bruno | API testing |

---

## 3. Setting Up a Development Environment

Follow these steps from scratch on a new machine. Steps are written for macOS and Linux. Windows users should use WSL2 or Git Bash for shell commands.

### Step 1 — Install Git

**macOS:**
```bash
xcode-select --install
```

**Ubuntu/Debian:**
```bash
sudo apt update && sudo apt install git -y
```

Verify:
```bash
git --version
```

---

### Step 2 — Install Node.js 20

The recommended way is via `nvm` (Node Version Manager), which lets you switch Node versions easily.

**Install nvm:**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

Restart your terminal, then:
```bash
nvm install 20
nvm use 20
nvm alias default 20
```

Verify:
```bash
node --version   # should print v20.x.x
npm --version    # should print 10.x.x
```

---

### Step 3 — Install Docker Desktop

Docker Desktop includes both Docker and Docker Compose. It is used to run MongoDB, RabbitMQ, and MinIO locally without installing them natively.

Download from: https://www.docker.com/products/docker-desktop

After installing, open Docker Desktop and wait until the whale icon in the taskbar/menu bar shows "Docker Desktop is running".

Verify:
```bash
docker --version         # Docker version 24.x or higher
docker compose version   # Docker Compose version 2.x or higher
```

---

### Step 4 — Clone the Repository

```bash
git clone https://github.com/ImadeddinOuahidi/GDP-Group5.git 

cd GDP-Group5/final_submission/demo
```

---

### Step 5 — Set Up the Environment File

All services read configuration from a single `.env` file. A template is provided:

```bash
cp .env.example .env
```

Open `.env` in your editor. The file looks like this:

```env
NODE_ENV=development

MONGO_ROOT_USER=admin
MONGO_ROOT_PASSWORD=admin123
MONGO_DB_NAME=adr_system

RABBITMQ_USER=adr_user
RABBITMQ_PASS=adr_pass123

MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin123

JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRES_IN=7d

GEMINI_API_KEY=your-gemini-api-key-here

FRONTEND_URL=http://localhost:3000
```

For local development, the default values for MongoDB, RabbitMQ, MinIO, and JWT are fine as-is. You only **need** to fill in `GEMINI_API_KEY` to enable AI features. See [Section 4](#4-configuring-external-services-with-your-own-accounts) for how to get one.

---

### Step 6 — Start the Infrastructure Services

Start MongoDB, RabbitMQ, and MinIO using Docker:

```bash
docker compose up -d mongodb rabbitmq minio
```

Wait about 30 seconds for all three to become healthy, then verify:

```bash
docker compose ps
```

You should see all three services with status `Up (healthy)`.

---

### Step 7 — Install Backend Dependencies

```bash
cd backend
npm install
```

---

### Step 8 — Seed the Database

Populate the database with demo users and medications:

```bash
node seed/seedDemoUsers.js
node seed/seedMedications.js
```

This creates:
- A demo patient account: `patient@demo.com` / `Demo@123`
- A demo doctor account: `doctor@demo.com` / `Demo@123`
- 76 curated medications across 14 categories

---

### Step 9 — Install Frontend Dependencies

Open a new terminal:

```bash
cd frontend
npm install
```

---

### Step 10 — Install Mobile Dependencies (Optional)

Only needed if you want to work on the mobile app:

```bash
cd mobile
npm install
```

You will also need the **Expo Go** app on your phone (download from App Store or Google Play).

---

### Step 11 — Install Expo CLI (Optional, for mobile)

```bash
npm install -g expo-cli
```

---

## 4. Configuring External Services with Your Own Accounts

### Google Gemini API

The Gemini API is used in two places:
1. **Backend** (`/backend/services/aiService.js`) — synchronous extraction of structured fields from user input before a report is saved
2. **Consumer** (`/consumer/src/`) — asynchronous severity classification and red-flag detection after a report is saved

**To use your own Gemini API key:**

1. Go to https://makersuite.google.com/app/apikey
2. Sign in with your Google account
3. Click **"Create API key"**
4. Copy the generated key
5. Open your `.env` file and paste it:
   ```env
   GEMINI_API_KEY=AIza...your-key-here
   ```

That is the only change needed. Both the backend and consumer read `GEMINI_API_KEY` from the environment automatically.

**If you do not add a Gemini API key:** The application will still run. Reports can be submitted manually without AI extraction. The consumer service will log warnings but will not crash.

---

### MongoDB (if using a cloud instance instead of local Docker)

By default, the app uses a local MongoDB container. If you want to use a cloud MongoDB service (e.g. MongoDB Atlas):

1. Create a free cluster at https://www.mongodb.com/cloud/atlas
2. Create a database user and get your connection string, which looks like:
   ```
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/adr_system
   ```
3. In your `.env`, replace the individual Mongo variables with a full URI by editing `/backend/config/config.js`:

   Open `/backend/config/config.js` and find:
   ```js
   uri: process.env.MONGODB_URI ||
     `mongodb://${...}@${...}/${...}`
   ```
   Then set `MONGODB_URI` in your `.env`:
   ```env
   MONGODB_URI=mongodb+srv://youruser:yourpassword@cluster0.xxxxx.mongodb.net/adr_system
   ```

---

### MinIO (if using AWS S3 instead of local MinIO)

MinIO is S3-compatible. To use AWS S3 instead:

1. Create an S3 bucket in the AWS console
2. Create an IAM user with S3 access and get the access key and secret
3. Update the following in your `.env`:
   ```env
   MINIO_ENDPOINT=s3.amazonaws.com
   MINIO_PORT=443
   MINIO_USE_SSL=true
   MINIO_ACCESS_KEY=your-aws-access-key-id
   MINIO_SECRET_KEY=your-aws-secret-access-key
   MINIO_BUCKET=your-bucket-name
   ```

The MinIO client in `/backend/services/minioService.js` uses the standard S3-compatible API, so no code changes are needed.

---

## 5. Running the Code for Development and Testing

### Running All Services at Once (Easiest)

To run everything — backend, frontend, consumer, and all infrastructure — with a single command:

```bash
cd final_submission/demo
docker compose up --build
```

Remove `-d` so logs are visible in your terminal. Access the app at `http://localhost:3000`.

---

### Running Services Individually (Recommended for Active Development)

Run infrastructure via Docker, but run the service you are working on locally so you get fast reloads and direct log output.

#### Terminal 1 — Infrastructure

```bash
cd final_submission/demo
docker compose up -d mongodb rabbitmq minio
```

#### Terminal 2 — Backend API

```bash
cd final_submission/demo/backend
npm run dev
```

`npm run dev` uses `nodemon`, which automatically restarts the server whenever you save a file. The API will be available at `http://localhost:5000`.

#### Terminal 3 — Consumer Service

```bash
cd final_submission/demo/consumer
npm start
```

#### Terminal 4 — Frontend

```bash
cd final_submission/demo/frontend
npm start
```

The web app will open automatically at `http://localhost:3001`.

#### Terminal 5 — Mobile App (optional)

```bash
cd final_submission/demo/mobile
npx expo start
```

Scan the QR code with **Expo Go** on your phone. Your phone must be on the same Wi-Fi network as your development machine.

---

### Demo Accounts for Testing

| Role | Email | Password | What you can test |
|---|---|---|---|
| Patient | patient@demo.com | Demo@123 | Submit reports, view history, track symptoms |
| Doctor | doctor@demo.com | Demo@123 | Review reports, manage medications |

---

### Testing the API Directly

The backend exposes a REST API. You can test endpoints using Postman, Bruno, or curl.

**Base URL:** `http://localhost:5000/api` (when running manually) or `http://localhost:5001/api` (when running via Docker)

**Step 1 — Log in and get a token:**
```bash
curl -X POST http://localhost:5001/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email": "patient@demo.com", "password": "Demo@123"}'
```

The response will include a `token` field. Copy it.

**Step 2 — Use the token to call authenticated endpoints:**
```bash
curl http://localhost:5001/api/reports \
  -H "Authorization: Bearer <your-token-here>"
```

**Other useful endpoints to test:**

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signin` | Log in |
| POST | `/api/auth/signup` | Register a new user |
| GET | `/api/medications` | List all medications |
| GET | `/api/medications/search?q=ibuprofen` | Search medications |
| GET | `/api/reports` | List reports for current user |
| POST | `/api/reports` | Submit a new report |
| POST | `/api/reports/aisubmit` | Submit report via AI (requires Gemini key) |

---

### Checking Logs

**Backend logs** (when running with Docker):
```bash
docker compose logs -f backend
```

**Consumer logs:**
```bash
docker compose logs -f consumer
```

**All logs at once:**
```bash
docker compose logs -f
```

---

### Resetting the Database

To wipe all data and start fresh:

```bash
# If using Docker
docker compose down -v
docker compose up -d mongodb rabbitmq minio
# Wait ~30 seconds for health checks, then:
docker exec adr-backend node seed/seedDemoUsers.js
docker exec adr-backend node seed/seedMedications.js

# If running manually
# Connect to MongoDB and drop the database, then re-run seeds:
cd backend
node seed/seedDemoUsers.js
node seed/seedMedications.js
```

To reset only the medications:
```bash
# Docker
docker exec adr-backend node seed/seedMedications.js --force

# Manual
cd backend
node seed/seedMedications.js --force
```

---

## 6. Project Structure Reference

```
final_submission/demo/
│
├── .env.example                  ← Copy to .env and fill in your values
├── docker-compose.yml            ← Runs all services together
│
├── backend/
│   ├── app.js                    ← Express app entry point
│   ├── config/
│   │   ├── config.js             ← All env variables read here
│   │   └── database.js           ← MongoDB connection setup
│   ├── models/                   ← Mongoose schemas (database shape)
│   │   ├── User.js
│   │   ├── Medication.js
│   │   ├── ReportSideEffect.js
│   │   ├── SymptomProgression.js
│   │   └── Notification.js
│   ├── routes/                   ← API endpoint definitions
│   ├── controllers/              ← Business logic for each route
│   ├── services/                 ← Integrations (AI, search, queue, storage)
│   │   ├── aiService.js          ← Gemini AI integration
│   │   ├── fuzzySearchService.js ← Medicine name matching algorithms
│   │   ├── rabbitmqService.js    ← Message queue publisher
│   │   └── minioService.js       ← File storage
│   ├── middleware/               ← Auth, error handling, file upload
│   ├── seed/                     ← Database seed scripts
│   └── utils/                    ← Logging, response helpers, constants
│
├── frontend/
│   └── src/
│       ├── App.js                ← Root component and routing
│       ├── pages/                ← One folder per role (auth, patient, doctor)
│       ├── components/           ← Reusable UI components
│       ├── services/             ← Axios API calls
│       ├── store/containers/     ← Global state (auth, etc.)
│       └── config/routes.js      ← All route paths defined here
│
├── mobile/
│   └── src/
│       ├── screens/              ← One screen per feature
│       ├── navigation/           ← Stack and tab navigators
│       ├── services/             ← API calls mirroring the web frontend
│       ├── context/AuthContext.js← Auth state for the mobile app
│       └── config/constants.js   ← API URL and app-wide constants
│
└── consumer/
    └── src/
        └── index.js              ← Listens to RabbitMQ, calls Gemini, updates DB
```