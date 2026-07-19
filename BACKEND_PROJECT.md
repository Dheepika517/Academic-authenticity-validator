# Authenticity Validator for Academia - Backend API

## Project Overview

**Backend API for Authenticity Validator for Academia** - A comprehensive certificate verification system that combines traditional database verification with AI-powered document analysis (OCR, tamper detection, seal detection, signature verification) to validate academic certificates.

**Tech Stack:**
- **Runtime**: Node.js (Express 5.x)
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (jsonwebtoken) with bcrypt password hashing
- **File Upload**: Multer (multipart/form-data)
- **AI Integration**: Axios + FormData to external AI service (Tesseract.js, YOLO, CNN, SNN models)
- **Validation**: express-validator
- **Security**: Helmet, CORS, express-validator
- **Testing**: Jest + Supertest
- **Dev Tools**: Nodemon, dotenv

---

## Project Structure

```
backend/
├── config/
│   ├── db.js                 # MongoDB connection (simple)
│   └── mongoConnection.js    # MongoDB connection (advanced with pooling)
├── controllers/
│   ├── authController.js     # Auth: register, login, profile, logout
│   ├── certificateController.js  # Certificate CRUD, verification, AI analysis
│   ├── institutionController.js  # Institution CRUD, bulk/single record upload
│   └── adminController.js    # Admin dashboard, reports, audit logs, user management
├── middleware/
│   ├── authMiddleware.js     # JWT protect + role authorization
│   ├── uploadMiddleware.js   # Multer file upload (PDF, JPEG, PNG, 10MB limit)
│   ├── validationMiddleware.js  # express-validator rules
│   └── errorMiddleware.js    # Global error handler
├── models/
│   ├── User.js               # User schema (admin, institution, verifier roles)
│   ├── Certificate.js        # Certificate schema with AI metadata
│   ├── StudentRegistry.js    # Master registry of student records
│   ├── VerificationLog.js    # Audit log for all verification attempts
│   └── schemas.js            # Alternative schema definitions (CertificateTemplate)
├── routes/
│   ├── authRoutes.js         # /api/auth
│   ├── certificateRoutes.js  # /api/certificates
│   ├── institutionRoutes.js  # /api/institutions
│   ├── adminRoutes.js        # /api/admin
│   └── devRoutes.js          # /api/dev (dev only)
├── mocks/
│   ├── tamperedMocks.js      # Mock AI responses for tampered certificates
│   └── untamperedMocks.js    # Mock AI responses for authentic certificates
├── scripts/
│   ├── seedDB.js             # Comprehensive seed script with mock data
│   └── initDatabase.js       # Alternative DB init script
├── tests/
│   └── auth.test.js          # Jest tests for auth endpoints
├── uploads/                  # Uploaded files (served statically at /uploads)
├── .env.example              # Environment template
├── package.json
└── server.js                 # Entry point
```

---

## Environment Configuration (.env)

```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/authenticity-validator
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=30d
MAX_FILE_SIZE=10485760
UPLOAD_DIR=./uploads
AI_SERVICE_URL=http://localhost:5000  # External AI service endpoint
CORS_ORIGIN=http://localhost:5173,http://localhost:3000
```

---

## Database Models

### User (`models/User.js`)
- **Fields**: name, email (unique), password (hashed, select: false), role (admin|institution|verifier)
- **Institution Details**: organizationName, registrationNumber (only for role=institution)
- **Methods**: `matchPassword(enteredPassword)`
- **Indexes**: email (unique), role

### Certificate (`models/Certificate.js`)
- **Institution Reference**: institution (User ref, required)
- **Student Data**: studentName, rollNumber, registerNumber (unique), emisId, certificateSerialNo (unique)
- **Academic Info**: sessionAndYear, dateOfBirth, course, schoolName, graduationYear, totalMarks, tmrCode, certificateId (unique)
- **Biometric/Assets**: hasPhoto, hasCandidateSignature, hasSecretarySignature, studentPhotoUrl, candidateSignatureUrl, secretarySignatureUrl
- **File Metadata**: filePath, fileName, mimeType, fileSize
- **Status**: status (active|revoked), verificationStatus (pending|verified|suspicious|fraud)
- **Tamper Flags**: tamperFlags array (signature_mismatch, seal_forgery, text_alteration, duplicate_detected, date_inconsistency)
- **AI Metadata**: ocrData, aiConfidence
- **Blockchain**: ipfsHash, blockchainHash (for future integration)
- **Indexes**: certificateId, registerNumber, rollNumber+institution, emisId, createdAt, status, registerNumber+certificateSerialNo

### StudentRegistry (`models/StudentRegistry.js`)
- **Master Registry**: Institution-uploaded ground truth records
- **Fields**: institution, registerNumber (unique), emisId, certificateSerialNo (unique), studentName, dateOfBirth, schoolName, sessionAndYear, totalMarks, tmrCode
- **Biometric Master Copies**: studentPhotoUrl, candidateSignatureUrl, secretarySignatureUrl
- **Audit**: isVerified, uploadedBy (User ref)
- **Indexes**: registerNumber, emisId, institution+registerNumber, createdAt, emisId+certificateSerialNo

### VerificationLog (`models/VerificationLog.js`)
- **Audit Trail**: Every verification attempt logged
- **Query**: queryValue (searched value), queryType (certificateId|rollNumber|user_action|upload)
- **Result**: found|not_found|suspicious|fraud|uploaded|verified|revoked|deleted|updated
- **Actor**: verifiedBy (User ref), ipAddress, verifierOrganisation
- **AI Snapshot**: aiExtractions (OCR data), visualVerification (photo/signature/seal matches), confidence, riskScore, tamperFlags
- **Indexes**: queryValue, createdAt, verifiedBy, result+createdAt, certificate

---

## API Routes Summary

| Route | Method | Access | Description |
|-------|--------|--------|-------------|
| `/api/auth/register` | POST | Public | Register new user |
| `/api/auth/login` | POST | Public | Login, returns JWT |
| `/api/auth/logout` | POST | Private | Logout (clears client token) |
| `/api/auth/profile` | GET | Private | Get current user profile |
| `/api/institutions` | POST | Admin | Create institution |
| `/api/institutions/:id/certificates` | GET | Institution/Admin | List institution certificates |
| `/api/institutions/upload-single` | POST | Institution | Upload single student record + assets |
| `/api/institutions/upload-records` | POST | Institution | Bulk upload via ZIP (CSV + images) |
| `/api/certificates/verify` | POST | Public | **Core: Verify certificate via AI** |
| `/api/certificates/upload` | POST | Institution/Admin | Upload certificate with biometrics |
| `/api/certificates/extract` | POST | Private | OCR extraction only |
| `/api/certificates/analyze` | POST | Private | Full AI analysis (CNN+YOLO+SNN+OCR) |
| `/api/certificates/:id` | GET | Private | Get certificate by ID |
| `/api/certificates/:id/result` | GET | Private | Get verification history |
| `/api/certificates/search` | GET | Private | Search certificates |
| `/api/certificates/institution/:institutionId` | GET | Institution/Admin | List institution certificates |
| `/api/certificates/:id/revoke` | PUT | Institution/Admin | Revoke certificate |
| `/api/certificates/stats/overview` | GET | Admin | Verification statistics |
| `/api/certificates/mocks/list` | GET | Dev | List untampered mocks |
| `/api/admin/dashboard` | GET | Admin | System dashboard stats |
| `/api/admin/activities` | GET | Admin | Verification activity logs |
| `/api/admin/reports` | GET | Admin | Aggregated reports |
| `/api/admin/audit-logs` | GET | Admin | Full audit trail |
| `/api/admin/users` | GET/POST | Admin | List/Create users |
| `/api/admin/users/:id` | PUT/DELETE | Admin | Update/Delete user |
| `/api/dev/db-view` | GET | Dev | Visual DB explorer (dev only) |

---

## Core Features

### 1. Multi-Role Authentication (JWT)
- **Roles**: `admin`, `institution`, `verifier`
- **Registration**: Role-based fields (institution requires organizationName, registrationNumber)
- **Token**: 30-day expiry, Bearer token in Authorization header
- **Authorization Middleware**: `protect` (auth) + `authorize(...roles)` (role check)

### 2. Certificate Verification Pipeline (Core Feature)
**Endpoint**: `POST /api/certificates/verify` (Public)

**Flow**:
1. **Input**: Optional certificateId/rollNumber/studentName + optional uploaded certificate image
2. **Mock Detection**: Checks filename/registerNumber for `11xxxx` marker → returns pre-defined mock AI response
3. **AI Service Call**: Uploads image to external AI service (`AI_SERVICE_URL/validate`)
4. **AI Pipeline Response**:
   - **OCR**: Extracts register_number, student_name, emis_id, total_marks, date_of_birth, school_name, certificate_serial_no
   - **Seal Detection**: has_photo, has_candidate_signature, has_secretary_signature
   - **Tamper Detection**: is_tampered, details
   - **Signature Verification** (SNN): match, similarity
   - **Confidence Score**: 0-1
4. **Ground Truth Lookup**: Matches AI-extracted `register_number` against `StudentRegistry`
5. **Data Matching**: Compares AI OCR fields vs registry (studentName, registerNumber, emisId, totalMarks, dateOfBirth, schoolName)
6. **Visual Verification**: Checks seal detection flags against registry biometric assets
7. **Final Decision**: `valid` (all match + not tampered) | `suspicious` (mismatch) | `tampered`
8. **Logging**: Creates `VerificationLog` with full AI snapshot

**Mock System**: 
- **Tampered Mocks** (`tamperedMocks.js`): Keys `1100001`, `1100002` - simulate tampered certificates
- **Untampered Mocks** (`untamperedMocks.js`): Valid certificates for testing

### 3. Certificate Upload (Institution)
**Endpoint**: `POST /api/certificates/upload` (Institution/Admin)
- **Files**: certificate (required), studentPhoto, studentSignature, secretarySignature (optional)
- **Body**: studentName, rollNumber, institutionId + all academic fields
- **Validation**: express-validator rules
- **Creates**: Certificate record with file references and AI metadata flags

### 4. Student Registry Management (Institution)
- **Single Upload**: `POST /api/institutions/upload-single` - One student + optional photo/signature assets
- **Bulk Upload**: `POST /api/institutions/upload-records` - ZIP file containing:
  - `registry.csv` with columns: registerNumber, studentName, rollNumber, emisId, certificateSerialNo, sessionAndYear, dateOfBirth, schoolName, totalMarks, tmrCode
  - Image files named: `{registerNumber}_photo.jpg`, `{registerNumber}_sig.jpg`
- **Processing**: Extracts ZIP, parses CSV, maps images by registerNumber, bulk inserts to StudentRegistry

### 5. AI Analysis Endpoints
- **Extract**: `POST /api/certificates/extract` - OCR only, returns extracted fields
- **Analyze**: `POST /api/certificates/analyze` - Full pipeline (CNN tamper, YOLO seal, SNN signature, OCR)
  - Returns structured results per model + final decision

### 6. Admin Dashboard & Reporting
- **Dashboard**: Counts (users, institutions, certificates, verifications), success rate, recent logs
- **Activities**: Paginated verification logs with populated refs
- **Reports**: Aggregated stats (valid/suspicious/revoked/fraud), by institution, 30-day trend
- **Audit Logs**: Full verification log history
- **User Management**: CRUD for all users with audit logging

### 7. Certificate Lifecycle
- **Status**: `active` | `revoked`
- **Revocation**: `PUT /api/certificates/:id/revoke` (Institution owner or Admin)
- **Verification Status**: `pending` | `verified` | `suspicious` | `fraud`

---

## File Upload Configuration

**Middleware**: `middleware/uploadMiddleware.js`
- **Storage**: Disk storage in `./uploads/` with unique filenames (`timestamp-random.ext`)
- **Allowed Types**: `application/pdf`, `image/jpeg`, `image/png`, `image/jpg`
- **Size Limit**: 10MB
- **Routes**:
  - Single: `uploadFile.single('fieldName')`
  - Multiple: `uploadFile.fields([{name: 'certificate', maxCount: 1}, ...])`
- **Static Serving**: `/uploads` → `./uploads` (via `express.static`)

---

## Validation Middleware (`middleware/validationMiddleware.js`)

| Validator | Fields |
|-----------|--------|
| `validateCertificateUpload` | studentName, rollNumber, institutionId, course, graduationYear, grade |
| `validateCertificateVerification` | certificateId, rollNumber, studentName, institutionId, verifierOrganisation |
| `validateUserRegistration` | name, email, password (8+ chars, upper, lower, number), role, institutionDetails |
| `validateUserLogin` | email, password |
| `validateCertificateRevocation` | id (param), reason (body) |
| `validateSearch` | query, type |
| `sanitizeCertificateData` | Strips `<>"'` from studentName, rollNumber, course |

---

## Mock Data System (`mocks/`)

### Tampered Mocks (`tamperedMocks.js`)
```javascript
'1100001': {
  steps: {
    ocr: { extracted_fields: { register_number, student_name, total_marks, school_name, date_of_birth, emis_id, certificate_serial_no } },
    tamper_detection: { is_tampered: true, details: 'EMIS tampered' },
    seal_detection: { has_photo: true, has_candidate_signature: true, has_secretary_signature: true }
  },
  confidence: 0.75,
  institution: { name, id }
}
```

### Untampered Mocks (`untamperedMocks.js`)
Similar structure with `is_tampered: false`, valid data matching registry records.

**Detection**: Filename or registerNumber starting with `11` triggers mock response.

---

## Database Seeding (`scripts/seedDB.js`)

**Usage**:
```bash
npm run seed          # Seed database
npm run seed:clear    # Clear all collections
```

**Seeds**:
- 4 Users: 1 Admin, 2 Institutions (TN Board, Kerala Board), 1 Verifier
- 3 Certificates with full academic data
- 40 Verification Logs (valid, suspicious, fraud, not_found, revoked) over 30 days
- Mock tampered/untampered certificates with verification logs
- **Test Credentials**:
  - Admin: `admin@verichain.io` / `Admin@1234`
  - TN Board: `admin@tnboard.edu.in` / `Board@1234`
  - Kerala Board: `admin@keralaboard.edu.in` / `Board@5678`
  - Verifier: `priya@hrfirm.com` / `Verify@1234`

---

## Running the Project

```bash
# Install dependencies
cd backend
npm install

# Development
npm run dev         # Nodemon on port 5000

# Production
npm start           # Node server.js

# Database
npm run seed        # Seed with sample data
npm run seed:clear  # Wipe database

# Testing
npm test            # Jest tests
```

---

## AI Service Integration

**Expected External AI Service Endpoint**: `POST ${AI_SERVICE_URL}/validate`

**Request**: `multipart/form-data` with `file` field (certificate image/PDF)

**Expected Response**:
```json
{
  "steps": {
    "ocr": { "status": "success", "extracted_fields": { ... } },
    "tamper_detection": { "is_tampered": false, "details": "" },
    "seal_detection": { "has_photo": true, "has_candidate_signature": true, "has_secretary_signature": true },
    "signature_verification": { "match": true, "similarity": 0.95 }
  },
  "confidence": 0.92,
  "final_decision": "VALID",
  "institution": { "name": "...", "id": "..." }
}
```

**Dependencies**: `tesseract.js` (OCR), CNN (tamper), YOLO (seal), SNN (signature) - expected to run as separate microservice.

---

## Security Features

- **Helmet**: Security headers
- **CORS**: Configurable origins
- **JWT**: HttpOnly-ready, 30d expiry
- **Bcrypt**: Salt rounds 10
- **express-validator**: Input sanitization & validation
- **File Upload**: Type + size validation
- **Role-Based Access**: `protect` + `authorize('role1', 'role2')`
- **Error Handling**: No stack traces in production

---

## Development Tools

- **DB Explorer**: `GET /db-explorer` (serves `db-explorer.html`) + `GET /api/dev/db-view` (JSON)
- **Dev Routes**: Only active when `NODE_ENV=development`

---

## Key Design Patterns

1. **Two-Tier Verification**: 
   - `Certificate` = Institution-issued certificate records
   - `StudentRegistry` = Ground truth master registry (uploaded by institutions)
   - Verification matches AI extraction against Registry

2. **Mock-First Development**: Filename-based mock detection enables frontend development without AI service

3. **Comprehensive Audit Trail**: Every verification creates a `VerificationLog` with full AI snapshot

4. **Institution Data Isolation**: Institutions only access their own certificates/registry via middleware authorization

5. **Extensible AI Pipeline**: Modular AI response structure supports adding new models (CNN, YOLO, SNN, OCR)

---

## Future Extensibility Points

- **Blockchain/IPFS**: `ipfsHash`, `blockchainHash` fields ready in Certificate model
- **CertificateTemplate**: Schema defined for template management
- **Notifications**: Email config in .env (SMTP)
- **Rate Limiting**: Config in .env (not yet implemented in middleware)
- **Backup**: Config flags in .env
- **Webhooks**: Could be added for verification callbacks