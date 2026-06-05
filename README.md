# CARE EMR — Consolidated Repository & Architecture Guide

Welcome to the **CARE EMR (Electronic Medical Records)** unified repository. This repository hosts a suite of clinical systems, mobile applications, and network infrastructure designed to facilitate secure, consent-gated, inter-hospital data exchange and AI-powered clinical analysis.

---

## 📂 Repository Directory Layout

The workspace is organized into five main components:

1. **[CARE](./CARE)**: The core system coordination environment demonstrating secure inter-hospital data exchange via encrypted FHIR bundles, patient-controlled consent, and the **MedGemma** AI analysis plugin.
2. **[care_be](./care_be)**: The Django REST Framework (DRF) backend for CARE, utilizing PostgreSQL, Redis, MinIO, and Celery.
3. **[care_fe](./care_fe)**: The modern React + Vite frontend for CARE, styled with TailwindCSS 4 and Radix UI.
4. **[uhi-switch](./uhi-switch)**: The central consent broker server, built with FastAPI, executing zero-data-storage encrypted routing and break-glass emergency access protocols.
5. **[CareConnect](./CareConnect)**: A Flutter mobile application representing the patient-facing HealthWallet for consent management.

---

## 🏗️ System Architecture & Data Flow

The system is designed for multi-facility operations where hospitals are network-isolated and communicate securely via the central **UHI Switch**:

```
┌─── System 1 (Hospital A) ───┐     ┌──── INTERNET ────┐     ┌─── System 2 (Hospital B) ───┐
│ CityCare Hospital           │     │  UHI SWITCH      │     │ Metro Radiology             │
│ Local Network               │◄───►│  Consent Broker  │◄───►│ Local Network               │
│ CARE EMR + MedGemma         │     │  No Data Storage │     │ CARE EMR + MedGemma         │
│ :9001 / :4001               │     │  :8080 (Cloud)   │     │ :9002 / :4002               │
└─────────────────────────────┘     └──────────────────┘     └─────────────────────────────┘
                                             ▲
                                             │
                                   ┌──────────┴─────────┐
                                   │ Patient Mobile App │
                                   │ (Flutter)          │
                                   └────────────────────┘
```

### 🔐 Core Demo Flow
1. **Patient Data Initialization**: Hospital A stores patient records in `devaganesh-reports-hospital-1/` and Hospital B in `devaganesh-reports-hospital-2/`.
2. **Analysis Request**: A doctor requests analysis of patient reports (ABHA ID: `91-1234-5678-9012`).
3. **Patient Consent**: A consent request is sent to the patient's mobile HealthWallet (`CareConnect`). The patient reviews and approves access.
4. **Data Routing**: The UHI Switch validates the consent and routes the encryption keys. The required encrypted data is fetched directly from the source hospital.
5. **MedGemma AI Analysis**: Decrypted longitudinal reports are fed into the MedGemma AI engine within the CARE EMR platform to yield diagnostic insights.

---

## 📂 Component-Level Documentation

---

### 1. CARE Core & Plugins ([./CARE](./CARE))

Coordinates multi-system hackathon deployments and implements the **MedGemma** AI integration.

#### Directory Structure
*   `care_medgemma/`: Django plugin for MedGemma AI + FHIR export + Consent.
*   `hospital-a/` & `hospital-b/`: Docker Compose environments for Hospital A and B local node deployments.
*   `devaganesh-reports-hospital-1/`: Patient reports for Hospital A (Months 1-10 Progress, Months 1-2 Imaging).
*   `devaganesh-reports-hospital-2/`: Patient reports for Hospital B (Months 3-8 Imaging).
*   `uhi-switch/`: Local development copy of the central consent broker.
*   `CareConnect/`: Flutter mobile app workspace.
*   `DEPLOYMENT.md`: Detailed deployment guide for multi-system simulations.

#### 🚀 Quick Start — Deploying on Two Systems
*   **Step 1: UHI Switch**:
    *   Hosted Server: `https://uhi-switch-production.up.railway.app`
    *   API Docs: `https://uhi-switch-production.up.railway.app/docs`
*   **Step 2: Deploy Hospital A (System 1)**:
    ```bash
    cd CARE/hospital-a
    docker compose up -d
    # Frontend: http://localhost:4001 (Credentials: admin/admin or doctor_a/doctor_a)
    # Backend: http://localhost:9001
    ```
*   **Step 3: Deploy Hospital B (System 2)**:
    ```bash
    cd CARE/hospital-b
    docker compose up -d
    # Frontend: http://localhost:4002 (Credentials: admin/admin or doctor_b/doctor_b)
    # Backend: http://localhost:9002
    ```
*   **Step 4: Mobile App**: Run the Flutter app under `CareConnect/` on an emulator. It links to the UHI Switch to authorize data release.

---

#### 🔌 MedGemma Django Plugin (`care_medgemma`)
An installable Django app integrating AI clinical analysis, FHIR R5 data generation, and cryptographically chained audit logging.

##### Features
*   **FHIR R5 Bundle Export**: Transforms EMR clinical entries into structured FHIR bundles.
*   **Consent Management**: DEPA-compliant consent grant, revoke, and check utilities.
*   **MedGemma Analysis**: AI-powered report analysis. Supports mock execution or local Ollama private inference (no cloud egress).
*   **Cryptographically Chained Audit Logging**: Tamper-evident hash-chained system activity log.
*   **Emergency Access**: "Break-Glass" protocol generating temporary (4-hour) emergency access tokens.

##### Plugin Installation
Register the plugin inside `plug_config.py` in the backend:
```python
# plug_config.py
from plugs.plug import Plug

plugs = [
    Plug(
        name="care_medgemma",
        package_name="./care_medgemma",
        version="",
        configs={"MEDGEMMA_MOCK_MODE": True},
    ),
]
```

##### API Endpoints (Prefix: `/api/care_medgemma/`)
| Endpoint | Method | Description |
|---|---|---|
| `health` | GET | Check health status of the plugin |
| `fhir/<abha_id>/bundle/` | GET | Generate and fetch FHIR R5 patient bundle |
| `consent/` | GET/POST | Create or retrieve patient consent records |
| `consent/<id>/revoke/` | POST | Revoke a consent grant |
| `medgemma/` | POST | Submit clinical data/files for MedGemma analysis |
| `medgemma/<id>/` | GET | Retrieve a specific analysis record |
| `audit/` | GET | View the cryptographic audit trail |
| `emergency-access/` | POST | Execute "Break-Glass" emergency override |

---

### 2. CARE Backend ([./care_be](./care_be))

Production-ready Django backend handling core EMR, users, billing, scheduling, and infrastructure queues.

#### 🚀 Quick Start
##### Prerequisites
*   Docker 24+ & Docker Compose v2+
*   Node.js 22+ & npm 10+
*   Git 2.x+

##### Option A: Full Setup (Postgres + Redis + MinIO + Celery + Django)
```bash
cd care_be
make build
make up
make load-fixtures          # Seeds base roles, admin accounts (admin/admin), and questionnaires
make load-care-fixtures     # Loads patient Devaganesh + Dr. Shivani + reports to MinIO
```
*   **Backend API**: `http://localhost:9000`
*   **MinIO Console**: `http://localhost:9001` (user: `minioadmin` / pass: `minioadmin`)

##### Option B: Dev-Lite Setup (No Redis, No Celery)
Reduces memory footprint by ~400MB by routing caching to in-memory storage and executing Celery tasks synchronously inline.
```bash
cd care_be
make up-lite
make load-fixtures
make load-care-fixtures
```

##### Default Login Credentials
*   **Superuser**: `admin` / `admin`
*   **Doctor**: `dr-shivani` / `Coronasafe@123`
*   **District Admin**: `devdistrictadmin` / `Coronasafe@123`
*   **Test Patient**: Devaganesh S (ABHA: `91-1234-5678-9012`, DOB: `1998-03-15`, Blood: `O+`, contains 28 files in MinIO)

---

#### 🏛️ Architecture & Technologies
*   **Framework**: Django 5.x & Django REST Framework (DRF)
*   **Database**: PostgreSQL 16
*   **Caching/Broker**: Redis 8
*   **Storage**: MinIO (S3-compatible bucket-based file systems)
*   **Task Queue**: Celery 5.x
*   **Auth**: JWT (SimpleJWT) & OIDC (JWKS)
*   **API Docs**: OpenAPI 3.0 via `drf-spectacular`
*   **Password Hashing**: Argon2id
*   **Runtime**: Python 3.13

#### 📂 Django Applications
*   `care.emr`: Clinical EMR engine (Patients, Encounters, Observations, Medications, Schedules, Dynamic Questionnaires, Bills).
*   `care.users`: User accounts, facility assignments, TOTP 2FA, patient OTP log-ins.
*   `care.facility`: Healthcare facilities, wards, beds, rooms, organizations.
*   `care.security`: Permission configurations and custom access checking policies.
*   `care.audit_log`: Mutable data change tracking for system compliance.

#### 🔄 Middleware Stack
1. `SecurityMiddleware`
2. `CorsMiddleware`
3. `WhiteNoiseMiddleware`
4. `SessionMiddleware`
5. `LocaleMiddleware`
6. `CommonMiddleware`
7. `CsrfViewMiddleware`
8. `AuthenticationMiddleware`
9. `MessageMiddleware`
10. `BrokenLinkEmailsMiddleware`
11. `XFrameOptionsMiddleware`
12. `MaintenanceModeMiddleware`
13. `AuditLogMiddleware`

---

#### ⚙️ MedGemma AI Configuration (Backend)
Configure parameters inside Django settings:
*   `MEDGEMMA_MOCK_MODE` (Default: `True`): Toggles between mock data responses and real local LLM inference.
*   `MEDGEMMA_OLLAMA_HOST` (Default: `http://172.19.127.189:11434/api/chat`): Ollama inference URL.
*   `MEDGEMMA_OLLAMA_MODEL` (Default: `CareAnalyzer`): Model name.
*   `MEDGEMMA_REQUEST_TIMEOUT` (Default: `120`): Timeout limit in seconds.

---

#### 🛠️ Makefile Reference
| Command | Description |
|---|---|
| `make build` | Build Docker images |
| `make up` | Start full Docker stack (including Redis, Celery, MinIO) |
| `make up-lite` | Start stack in Dev-Lite mode (Postgres, MinIO, Backend only) |
| `make down` / `make down-lite` | Stop running containers |
| `make load-fixtures` | Load database schema seed fixtures |
| `make load-care-fixtures` | Seed the EMR with mock patients, doctors, and reports |
| `make list` | Show active container states |
| `make logs` | Tail logs of active containers |
| `make teardown` | Tear down containers and delete all persisted volumes |

---

### 3. CARE Frontend ([./care_fe](./care_fe))

A modern, fast dashboard built with React 19 and Vite 6.

#### 🚀 Getting Started
```bash
cd care_fe
npm install
npm run dev
# App opens at http://localhost:4000
```

#### ⚙️ Configuration & `.env.local`
To bind the frontend to your local backend, specify:
```env
REACT_CARE_API_URL=http://127.0.0.1:9000
```

##### Default Credentials Table (Local backend)
| Role | Username | Password |
|---|---|---|
| Volunteer | `volunteer_2_0` | `Coronasafe@123` |
| Doctor | `doctor_2_0` | `Coronasafe@123` |
| Staff | `staff_2_0` | `Coronasafe@123` |
| Nurse | `nurse_2_0` | `Coronasafe@123` |
| Administrator | `administrator_2_0` | `Coronasafe@123` |
| Facility Admin | `facility_admin_2_0` | `Coronasafe@123` |

##### Staging Patient Login
To log in as a patient on staging environments, use the hardcoded bypass OTP: **`45612`**.

---

#### 🌐 Multitenancy Setup via Nginx
Map frontend domains to separate backend APIs using environment configurations:
```env
REACT_CARE_URL_MAP='{"http://localhost:4000": "https://careapi.ohc.network", "http://dev.localhost": "http://localhost:9000"}'
REACT_CARE_API_URL=https://careapi.ohc.network
```

Nginx configuration block (`care.localhost`, `dev.localhost`):
```nginx
server {
  listen 80;
  server_name care.localhost develop.localhost dev.localhost plugs.localhost;

  location / {
    proxy_pass http://localhost:4000/;
    proxy_set_header Host $host;
  }
}
```
*   **macOS**: Save configurations under `/opt/homebrew/etc/nginx/servers/care` and run `brew services restart nginx`.
*   **Ubuntu**: Save under `/etc/nginx/sites-enabled/care` and run `sudo service nginx restart`.

---

#### 📡 Data Fetching Utilities (`care_fe/src/Utils/request/README.md`)
CARE uses **TanStack Query** (React Query) wrapper utilities to fetch and mutate server data:

##### 1. Fetching Queries (`query`)
A customized fetch handler parsing responses, structuring errors, managing authorization, and syncing alerts.
```tsx
import { useQuery } from "@tanstack/react-query";
import query from "@/Utils/request/query";

// Standard request
const { data } = useQuery({
  queryKey: ["patients"],
  queryFn: query(patientApi.list)
});

// Request with parameters
const { data: patient } = useQuery({
  queryKey: ["patient", id],
  queryFn: query(patientApi.get, {
    pathParams: { id },
    queryParams: { include: "encounters" },
    silent: true // Suppresses global UI error alerts
  })
});
```

##### 2. Debouncing Queries (`query.debounced`)
Delays API dispatches during fast user typing inputs (e.g. search bars).
```tsx
const { data } = useQuery({
  queryKey: ["search", term],
  queryFn: query.debounced(routes.search, {
    queryParams: { q: term },
    debounceInterval: 500
  }),
  enabled: term.length > 0
});
```

##### 3. Data Mutations (`mutate`)
Integrates mutations cleanly with `useMutation`.
```tsx
import { useMutation } from "@tanstack/react-query";
import mutate from "@/Utils/request/mutate";

const { mutate: addPrescription } = useMutation({
  mutationFn: mutate(MedicineRoutes.createPrescription, {
    pathParams: { consultationId }
  })
});
```

---

#### 🎭 Frontend Testing Utilities (`care_fe/tests/README.md`)
E2E testing is conducted using **Playwright**.

##### Execution Commands
```bash
npm run playwright:install        # Install browsers
npm run playwright:test           # Run headless tests
npm run playwright:test:ui        # Open interactive test builder/viewer
npm run playwright:test:headed    # View the tests executing inside a visible browser window
npm run playwright:show-report    # Open HTML execution summary
```

##### Test File Layout
```
tests/
├── auth.setup.ts           # Configures authentication caching
├── login.spec.ts          # Authentication assertions
├── homepage.spec.ts       # Layout validation
├── authenticated.spec.ts  # Logged-in page assertions
└── .auth/                 # Token cache (ignored from version control)
```

---

### 4. UHI Consent Switch ([./uhi-switch](./uhi-switch))

FastAPI microservice acting as a zero-data-storage consent router and FHIR key exchange gateway.

#### 🔒 Core Architectural Principles
1.  **ZERO DATA STORAGE**: The switch acts solely as a broker; patient clinical records are never saved.
2.  **CONSENT-GATED**: API access is restricted until signed consent certificates are validated.
3.  **ENCRYPTED ROUTING**: Transfers encrypted FHIR bundles. Keys are shared only when consent is active.
4.  **IMMUTABLE AUDITING**: Cryptographic hash chains ensure tamper-proof auditing.

#### 📡 API Contract Reference

##### 🏥 Hospital Network Registry
*   `POST /hospital/register`: Register a new hospital node.
*   `GET /hospital/list`: Retrieve all active registered hospital instances.

##### 🔐 Patient Consent Management
*   `POST /consent/grant`: Issue a new patient consent certificate.
*   `POST /consent/revoke`: Revoke an existing consent certificate.
*   `GET /consent/verify`: Verify validity and expiry status of a consent token.
*   `GET /consent/list`: List all active consent records logged under a patient's ABHA ID.

##### 📦 FHIR Bundle Routing
*   `POST /bundle/notify`: Source hospital notifies the Switch that a patient's encrypted FHIR bundle is ready. The Switch logs the download endpoint and decryption keys (no clinical data).
*   `POST /bundle/request`: Requesting hospital requests the decryption keys. Switch validates consent and releases the keys.

##### 🚨 "Break-Glass" Emergency Access
*   `POST /emergency-access`: Instantly bypasses standard consent to generate a temporary 4-hour full-access clinical override. Automatically flags systems and sends emergency contact notifications (SMS, email, push).

##### 🔎 Audit Chaining
*   `GET /audit/log`: Paginate through system audit trails.
*   `GET /audit/verify`: Performs SHA-256 chain recalculations to verify the integrity of the audit logs.

##### 📦 S3 Mock Storage (Presigned Gateway)
*   `POST /storage/upload`: Simulates file uploads returning presigned download links.
*   `GET /storage/download`: Stream files using tokens (increments access counts).
*   `DELETE /storage/{bucket_id}`: Wipes object payloads.
*   `POST /storage/cleanup-expired`: Clears stale data buckets.

##### 📱 Mobile Integration (HealthWallet APIs)
*   `GET /app/patient/{abha_id}/bundles`: Lists patient files across the hospital network.

---

### 5. Patient mobile HealthWallet ([./CareConnect](./CareConnect))

A Flutter mobile app representation allowing patients to review data sharing requests, configure permissions, and check historical records linked to their ABHA ID.

---

## 🏗️ Production Packaging
To build static production-ready assets for the frontend:
```bash
cd care_fe
npm run build
# Preview build output locally
npm run preview
```
For the backend, compile dependencies and run in production Docker modes as outlined in [care_be/README.md](./care_be/README.md).
