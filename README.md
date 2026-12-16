# Academic Authenticity Validator

An AI-powered certificate verification system designed to identify forged, tampered, and duplicate academic certificates.

## Project Overview

Academic Authenticity Validator is a web-based application developed as an academic group project. It helps verify the authenticity of academic certificates by extracting certificate information and analysing documents using OCR, image processing, and machine learning techniques.

The system provides verification results to help identify potentially suspicious or invalid certificates.

## Key Features

- **Certificate Upload:** Upload academic certificates for verification.
- **OCR Extraction:** Extract certificate information using Tesseract OCR.
- **Document Verification:** Analyse certificates for possible tampering and inconsistencies.
- **Duplicate Detection:** Identify potentially duplicate certificates using image hashing techniques.
- **AI-Based Analysis:** Use machine learning and image-processing models for certificate analysis.
- **Signature Verification:** Analyse signature similarities.
- **Verification Results:** Classify results as VALID, SUSPICIOUS, or INVALID.
- **Verification History:** Maintain records of previous verification activities.
- **Bulk Processing:** Support CSV-based student record handling.

## Technologies Used

**Frontend**
- Web-based user interface

**Backend**
- Node.js
- Express.js
- Python
- Flask

**Database**
- MongoDB

**AI and Image Processing**
- Python
- OpenCV
- Tesseract OCR
- EfficientNetB0
- YOLOv8n
- Siamese Neural Network
- Perceptual Hashing (pHash, aHash, dHash)
- Sentence-BERT (SBERT)

**Other Tools**
- Docker
- Docker Compose
- JWT Authentication

## Project Structure

```text
Academic-authenticity-validator/
│
├── ai_services/       # AI and certificate analysis services
├── backend/           # Backend APIs and application logic
├── frontend/          # Frontend application
├── public/            # Public assets
│
├── .env.example       # Example environment configuration
├── .gitignore
├── BACKEND_PROJECT.md
├── Dockerfile
├── docker-compose.yml
├── package.json
└── README.md
```

## Working Flow

1. Upload an academic certificate.
2. Extract certificate information using OCR.
3. Analyse the document using image-processing and AI techniques.
4. Compare extracted information with available student records.
5. Generate a verification result.
6. Store verification details for future reference.

## My Contribution

- Designed and prepared sample academic certificates, including original, duplicate, and manipulated versions for project demonstration and testing.
- Contributed to preparing test documents used to evaluate the certificate verification workflow.

## Project Objective

To develop an intelligent certificate verification system that assists in identifying document forgery, tampering, and duplicate academic certificates through automated analysis.

---

