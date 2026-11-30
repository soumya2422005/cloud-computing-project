# PixelForge — Cloud-Based Image Processing & Studio Platform

> **PixelForge** is a full-stack, cloud-native image processing and optimization web application built with **Node.js, Express, MongoDB (Mongoose), Sharp, AWS S3, and React**.

---

## 1. High-Level Design (HLD) System Architecture

PixelForge follows an enterprise **3-Tier Cloud Architecture** separating presentation, business compute logic, and persistence layers..

```mermaid
flowchart TD
    subgraph Tier1["Tier 1 — Presentation Layer"]
        Client["React SPA (Vite + Tailwind)"]
    end

    subgraph Tier2["Tier 2 — Application & Processing Layer"]
        API["Express.js REST API & Auth Gateway"]
        Sharp["Sharp 0.33 Image Engine (libvips)"]
        API <-->|In-Memory Buffer| Sharp
    end

    subgraph Tier3["Tier 3 — Cloud Storage & Persistence Layer"]
        S3[("Amazon S3 Bucket (Private Object Store)")]
        Mongo[("MongoDB Cloud Atlas (NoSQL Store)")]
    end

    Client -->|1. Request Presigned Upload| API
    API -->|2. Issue Signed v4 URL| Client
    Client -->|3. Direct Binary Upload| S3
    Client -->|4. Trigger Transformation| API
    API <-->|5. Fetch Original & Put Variant| S3
    API <-->|6. Sync User & Image Metadata| Mongo
    Client -->|7. Direct Presigned Download| S3
```

### Core Architecture Pipelines
1. **Direct Cloud Upload**: Browser uploads heavy image binaries directly to S3 via temporary presigned URLs, avoiding API server bottlenecks.
2. **In-Memory Image Processing**: Backend streams image buffers directly into Sharp (libvips C++ pipeline) for resize, WebP/JPEG quantization in RAM, and writes optimized variants back to S3.
3. **NoSQL Metadata Persistence**: MongoDB stores authenticated user sessions, image dimensions, formats, and compression metrics.

---

## 2. Technology Stack

| Domain | Technology | Description |
|---|---|---|
| **Frontend** | React 18 + Vite | Single Page Application with ES6+ JavaScript |
| **Styling** | Tailwind CSS | Editorial photography darkroom aesthetic (`#F7F6F2`, `#20211F`, `#FF6B35`) |
| **Icons & UI** | Lucide React | Consistent, lightweight iconography |
| **Backend** | Node.js (v22) + Express.js | High-throughput REST API with ES Modules |
| **Image Engine** | Sharp 0.33 | Libvips bindings for fast in-memory resize, WebP/JPEG compression |
| **Database** | MongoDB + Mongoose 8 | NoSQL document database indexing users, originals, and processed metadata |
| **Cloud Storage** | Amazon Web Services (AWS S3) | Private object storage with v4 presigned upload and download URLs |
| **Authentication**| JWT + bcryptjs | Secure HTTP-only cookies and Authorization headers |

---

## 3. Project Structure

```
CloudComputing-Project7/
├── .env                     # Server & AWS environment configuration
├── .env.example             # Configuration template
├── package.json             # Root monorepo orchestrator
├── README.md                # Project documentation
├── server/
│   ├── package.json
│   ├── src/
│   │   ├── server.js        # Express application entry point
│   │   ├── config/
│   │   │   ├── db.js        # MongoDB connection management
│   │   │   └── s3.js        # AWS SDK v3 client initialization
│   │   ├── models/
│   │   │   ├── User.js      # Mongoose User schema & password hashing
│   │   │   ├── Image.js     # Original image metadata schema
│   │   │   └── ProcessedImage.js # Optimized image variant schema
│   │   ├── middleware/
│   │   │   ├── auth.js      # JWT verification middleware
│   │   │   ├── errorHandler.js # Centralized API error handler
│   │   │   └── validate.js  # File & transform parameter validation
│   │   ├── services/
│   │   │   ├── s3Service.js # AWS S3 presigning, buffer upload/download
│   │   │   └── imageProcessingService.js # Sharp resize, convert, compress
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   └── imageController.js
│   │   └── routes/
│   │       ├── authRoutes.js
│   │       └── imageRoutes.js
│   └── tests/
│       ├── api.test.js      # Unit & Sharp engine tests
│       └── e2e.test.js      # Full E2E integration test suite
└── client/
    ├── package.json
    ├── vite.config.js       # Vite bundler with `/api` proxy
    ├── tailwind.config.js   # Editorial color system
    └── src/
        ├── App.jsx          # Routes & layout shell
        ├── main.jsx
        ├── components/
        │   ├── BeforeAfterSlider.jsx # Interactive before/after split viewer
        │   ├── EmptyState.jsx
        │   ├── Navbar.jsx
        │   ├── Sidebar.jsx
        │   └── StatBadge.jsx
        ├── context/
        │   └── AuthContext.jsx
        ├── layouts/
        │   └── AppLayout.jsx
        ├── pages/
        │   ├── Dashboard.jsx
        │   ├── ImageHistory.jsx
        │   ├── LandingPage.jsx
        │   ├── Login.jsx
        │   ├── ProcessingStudio.jsx # Signature editing studio
        │   ├── Register.jsx
        │   └── Settings.jsx
        ├── services/
        │   ├── api.js
        │   └── imageService.js
        └── utils/
            └── formatters.js
```

---

## 4. Setup & Running Instructions

### Prerequisites
- **Node.js**: v18+ (tested on v22)
- **MongoDB**: Running locally on `mongodb://localhost:27017` or a MongoDB Atlas URI
- **AWS S3 Bucket**: With an IAM user having `PutObject`, `GetObject`, and `DeleteObject` permissions.

### 1. Configure Environment (`.env`)
Create or edit `.env` in the root project directory:
```env
# Server
PORT = 5000
NODE_ENV = development
CLIENT_URL = http://localhost:5173

# Database
MONGODB_URI = mongodb://localhost:27017/pixelforge

# Authentication
JWT_SECRET = pixelforge_super_secret_jwt_key_2026

# AWS S3 Storage
AWS_ACCESS_KEY_ID = your_access_key
AWS_SECRET_ACCESS_KEY = your_secret_key
AWS_REGION = ap-south-1
AWS_S3_BUCKET_NAME = project-o7
```

Optionally, configure `client/.env` for custom frontend backend endpoints:
```env
VITE_BACKEND_URL=http://localhost:5000
VITE_API_URL=http://localhost:5000/api
```

### 2. Install Dependencies
```bash
# In server directory
cd server
npm install

# In client directory
cd ../client
npm install
```

### 3. Run Backend Tests
Run the automated test suite covering authentication, Sharp image transformation, and E2E APIs:
```bash
cd server
npm test
```

### 4. Start the Application

#### Option A: Run with Docker Compose (Recommended)
Launch the application containers (Backend API and Nginx-backed Frontend) connected to your MongoDB Cloud instance:

```bash
docker compose up --build
```

- **Frontend Client**: `http://localhost:5173` or `http://localhost:3000`
- **Backend API**: `http://localhost:5000`
- **Database**: Connected to MongoDB Cloud (Atlas) via `MONGODB_URI`

To shut down:
```bash
docker compose down
```

#### Option B: Run Locally with Node.js
Run both backend and frontend concurrently from the root directory:
```bash
# From repository root
npm run dev
```
Or start individually:
```bash
# Terminal 1: Backend API (port 5000)
cd server
npm run dev

# Terminal 2: Frontend App (port 5173)
cd client
npm run dev
```

Open your browser at **`http://localhost:5173`**.

---

## 5. AWS S3 IAM & CORS Configuration

### Required IAM Policy
Attach the following inline or managed policy to the IAM user (e.g., `rupam-08`):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PixelForgeS3Access",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::project-o7/*"
    }
  ]
}
```

### S3 Bucket CORS Configuration
In the AWS S3 Console -> Permissions -> Cross-origin resource sharing (CORS):
```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "PUT", "POST", "DELETE", "HEAD"],
    "AllowedOrigins": ["http://localhost:5173", "http://localhost:5000", "*"],
    "ExposeHeaders": ["ETag"]
  }
]
```

---

## 6. REST API Reference

### Health
- `GET /api/health`: System status, MongoDB state, and AWS S3 configuration.

### Authentication
- `POST /api/auth/register`: Create user (`name`, `email`, `password`).
- `POST /api/auth/login`: Authenticate and set HTTP-only cookie.
- `POST /api/auth/logout`: Clear authentication cookie.
- `GET /api/auth/me`: Current user profile and live storage quota statistics.

### Images & Storage
- `POST /api/images/presign`: Generate signed upload URL for key `users/{userId}/originals/{imageId}/{filename}`.
- `POST /api/images/confirm-upload`: Extract dimensions via Sharp and finalize MongoDB status to `uploaded`.
- `GET /api/images`: List images with search and format filtering.
- `GET /api/images/:id`: Retrieve image details and associated processed variants.
- `DELETE /api/images/:id`: Delete image and all processed variants from S3 and MongoDB.
- `POST /api/images/:id/process`: Execute Sharp transformation (resize, format convert, compress).
- `GET /api/images/:id/download`: Secure signed download URL for original file.
- `GET /api/images/processed/:processedId/download`: Secure signed download URL for processed variant.

---

## 7. License & Credits
Built for the Cloud Computing Image Processing & Cloud Storage Architecture curriculum.
Licensed under ISC.

