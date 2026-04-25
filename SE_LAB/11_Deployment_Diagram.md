# Program 11 — Deployment Diagram
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is a Deployment Diagram?
- A **Deployment Diagram** shows the **physical architecture** of the system.
- It shows how software components are deployed onto **hardware nodes** (servers, devices, cloud services).
- It answers: **"Which machine/server runs which software? How are they connected?"**

### Key Symbols
| Symbol | Meaning |
|--------|---------|
| 3D Box | Node (physical machine, server, device, or cloud) |
| Rectangle inside box | Component/artifact deployed on that node |
| Solid arrow | Communication path |
| `<<device>>` | Physical hardware device |
| `<<execution environment>>` | Software environment (like JVM, Node.js runtime) |
| `<<artifact>>` | A deployable software file (JAR, JS bundle, etc.) |

---

## System Deployment Overview

The Attendance & Salary Management System is deployed across:
1. **User's Device** — Browser or Android phone
2. **Vercel** — Cloud hosting for the React frontend
3. **Render.com** — Cloud hosting for the Node.js backend
4. **MongoDB Atlas** — Cloud database (NoSQL)
5. **Firebase** — Google's real-time database for live features

---

## Deployment Diagram

```plantuml
@startuml
title Deployment Diagram: Attendance & Salary Management System

' ========================= USER DEVICES =========================
node "User's Web Browser\n<<device>>" as Browser {
  artifact "React Web App\n(dist/index.html + JS bundle)" as ReactApp
}

node "Android Phone\n<<device>>" as Android {
  artifact "Android APK\n(built via CapacitorJS)" as APK
  note right of APK
    Built using:
    npm run build →
    npx cap sync android →
    GitHub Actions build-apk.yml
  end note
}

' ========================= VERCEL (FRONTEND HOSTING) =========================
node "Vercel\n<<cloud hosting>>\nhttps://your-app.vercel.app" as Vercel {
  node "Vercel Edge Network\n<<execution environment>>" as VercelEnv {
    artifact "React App Bundle\n(Vite build output)\n- index.html\n- assets/*.js\n- assets/*.css" as ReactBundle

    artifact "vercel.json\n(routing config)" as VercelConfig
  }
}

' ========================= RENDER.COM (BACKEND HOSTING) =========================
node "Render.com\n<<cloud hosting>>\nhttps://your-backend.onrender.com" as Render {
  node "Node.js v16+ Runtime\n<<execution environment>>" as NodeEnv {
    artifact "Express.js App\n(index.js)" as ExpressApp
    artifact "REST API Routes\n(/api/auth\n/api/employees\n/api/attendance\n/api/salary\n/api/advances\n/api/messages)" as Routes
    artifact "Mongoose ORM\n(Model definitions)" as Mongoose
    artifact "PDFKit\n(PDF generator)" as PDFKit
    artifact "json2csv\n(CSV generator)" as Json2CSV
    artifact "bcryptjs\n(password hashing)" as Bcrypt
    artifact "jsonwebtoken\n(JWT auth)" as JWT
    artifact "Firebase Admin SDK\n(server-side realtime)" as FirebaseAdmin
  }
}

' ========================= MONGODB ATLAS =========================
node "MongoDB Atlas\n<<cloud database>>\nmongodb.net cluster" as MongoAtlas {
  node "MongoDB Cluster\n<<execution environment>>" as MongoCluster {
    database "employees\ncollection" as EmpDB
    database "attendances\ncollection" as AttDB
    database "advances\ncollection" as AdvDB
    database "admins\ncollection" as AdminDB
    database "messages\ncollection" as MsgDB
    database "leaves\ncollection" as LeaveDB
    database "tasks\ncollection" as TaskDB
    database "announcements\ncollection" as AnnDB
  }
}

' ========================= FIREBASE =========================
node "Firebase\n(Google Cloud)\n<<real-time service>>" as Firebase {
  node "Firebase Realtime Database\n<<execution environment>>" as FirebaseDB {
    artifact "Live Attendance Board\n/attendance/{orgId}/{date}" as LiveAtt
    artifact "Live Messages\n/messages/{orgId}" as LiveMsg
  }
}

' ========================= GITHUB ACTIONS (CI/CD) =========================
node "GitHub Actions\n<<CI/CD pipeline>>" as GHActions {
  artifact "build-apk.yml\n(Android build workflow)" as BuildAPK
  artifact "deploy.yml\n(auto-deploy on push)" as DeployYML
}

' ========================= CONNECTIONS =========================

' Browser connects to Vercel (HTTPS)
Browser --> Vercel : HTTPS (port 443)\nLoads React App

' Android APK also connects to Vercel (HTTPS)
Android --> Vercel : HTTPS (port 443)\nLoads React App via WebView

' Frontend (in browser/android) connects to Backend API
Browser --> Render : REST API calls\nHTTPS (port 443)\nAuthorization: Bearer JWT

' Backend connects to MongoDB
Render --> MongoAtlas : Mongoose connection\nmongodb+srv:// URI\n(port 27017 / TLS)

' Backend connects to Firebase (write)
Render --> Firebase : Firebase Admin SDK\nHTTPS / WebSocket

' Frontend connects to Firebase (read — live data)
Browser --> Firebase : Firebase Client SDK\nWebSocket (real-time)
Android --> Firebase : Firebase Client SDK\nWebSocket (real-time)

' GitHub Actions builds the APK
GHActions --> Android : Delivers compiled APK\nvia GitHub Releases

@enduml
```

---

## Node Descriptions

### 1. User's Web Browser
- **Device**: Any computer with Chrome, Firefox, or Edge
- **What runs on it**: The React web app bundle (downloaded from Vercel)
- **Communication**: 
  - Talks to Vercel to load the app
  - Talks to Render.com backend via REST API (HTTPS)
  - Talks to Firebase directly via WebSocket for live updates

### 2. Android Phone
- **Device**: Android 8.0+ smartphone
- **What runs on it**: The APK (Android application package)
- **How APK is built**: React build → CapacitorJS wraps it → GitHub Actions compiles the APK
- **Communication**: Same as browser (talks to Vercel, Render.com, Firebase via HTTPS)

### 3. Vercel (Frontend Hosting)
- **Type**: Cloud hosting (serverless edge network)
- **What runs on it**: The built React app (static HTML + JavaScript + CSS files)
- **URL**: `https://your-app.vercel.app`
- **Key config**: `vercel.json` handles URL routing for the Single Page App
- **Auto-deploys**: Every time code is pushed to `main` branch

### 4. Render.com (Backend Hosting)
- **Type**: Cloud hosting with Node.js runtime
- **What runs on it**: The entire Express.js backend
- **URL**: `https://your-backend.onrender.com`
- **Port**: The app runs on the PORT environment variable
- **Deployed packages**: Express, Mongoose, PDFKit, json2csv, bcryptjs, jsonwebtoken, Firebase Admin SDK
- **Environment Variables stored on Render**:
  - `PORT`
  - `MONGODB_URI`
  - `JWT_SECRET`
  - Firebase service account credentials

### 5. MongoDB Atlas
- **Type**: Cloud NoSQL database (managed by MongoDB Inc.)
- **Cluster**: Free or paid tier on AWS/GCP
- **Collections**: employees, attendances, advances, admins, messages, leaves, tasks, announcements
- **Connection**: Backend connects via `mongodb+srv://` URI with TLS encryption
- **Features used**: Auto-backup, compound indexes (e.g., unique attendance per employee+date)

### 6. Firebase (Google Cloud)
- **Type**: Google's real-time database and cloud service
- **Used for**: Live attendance board updates, real-time messaging
- **Write**: Backend uses Firebase Admin SDK to write data
- **Read**: Frontend uses Firebase Client SDK (WebSocket) to listen for changes
- **Paths**:
  - `/attendance/{orgId}/{date}/{employeeId}` — live attendance status
  - `/messages/{orgId}` — live messages

### 7. GitHub Actions (CI/CD)
- **Type**: Cloud automation (CI/CD pipeline)
- **Used for**: Automatically building the Android APK when a new release/tag is pushed
- **Workflow file**: `.github/workflows/build-apk.yml`
- **Output**: APK file uploaded to GitHub Releases

---

## Communication Protocols

| From | To | Protocol | Port | Purpose |
|------|----|----------|------|---------|
| Browser | Vercel | HTTPS | 443 | Load React app |
| Android APK | Vercel | HTTPS | 443 | Load React app via WebView |
| Browser/Android | Render.com | HTTPS + REST | 443 | API calls (auth, attendance, salary) |
| Render.com | MongoDB Atlas | MongoDB Wire Protocol (TLS) | 27017 | Database read/write |
| Render.com | Firebase | HTTPS / WebSocket | 443 | Write real-time data |
| Browser/Android | Firebase | WebSocket | 443 | Read real-time data (live) |

---

## Security at Each Level

| Layer | Security Measure |
|-------|----------------|
| **User → Vercel** | HTTPS (TLS certificate auto-managed by Vercel) |
| **User → Render** | HTTPS + JWT token in Authorization header |
| **Render → MongoDB** | TLS-encrypted connection, password auth |
| **Render → Firebase** | Service Account credentials (never exposed to frontend) |
| **Passwords** | bcryptjs hashed (never stored in plain text) |
| **JWT Tokens** | Signed with secret, have expiry time |
| **MongoDB** | IP whitelist on Atlas, username/password auth |

---

## Deployment Flow (How Updates Are Released)

```
Step 1: Developer pushes code to GitHub (main branch)
              ↓
Step 2: Vercel auto-detects push → builds React app → deploys to CDN
              ↓
Step 3: Render.com auto-detects push → builds Node.js app → restarts server
              ↓
Step 4: MongoDB Atlas is always running (no deployment needed — it's a managed service)
              ↓
Step 5: Firebase is always running (no deployment needed — managed by Google)
              ↓
Step 6 (for Android): Developer creates a GitHub Release tag → 
        GitHub Actions runs build-apk.yml → 
        Compiles APK → Uploads to GitHub Releases
```
