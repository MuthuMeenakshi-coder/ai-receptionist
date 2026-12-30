# AI Receptionist with Face Recognition and Visitor Management

An integrated, consent-based AI hospital receptionist system designed to
simplify visitor registration, appointment verification, visitor pass
generation, check-in, check-out and reception management.

## Core Features

- Visitor registration
- Optional face-based visitor identification
- Liveness detection and manual verification fallback
- Appointment verification
- Digital visitor pass generation using QR codes
- Visitor check-in and check-out
- AI conversational assistant using LLM and RAG
- Receptionist and administrator dashboard
- Email notifications
- Recognition evaluation under different camera and lighting conditions

## Technology Stack

### Frontend
- React
- Tailwind CSS

### Backend
- Python
- FastAPI

### Face Recognition
- OpenCV
- RetinaFace
- InsightFace / ArcFace
- Face anti-spoofing

### Conversational AI
- Large Language Model
- Retrieval-Augmented Generation
- FAISS

### Database and Infrastructure
- PostgreSQL
- JWT authentication
- SMTP
- QR Code
- Docker
- Git and GitHub

## Project Structure

- frontend/: React application
- backend/: FastAPI application and API tests
- ai_services/: Face recognition, liveness and conversational AI
- database/: Database migrations and database-related files
- deployment/: Deployment configuration
- docs/: Architecture, API and project documentation
- scripts/: Development and maintenance scripts

## Privacy and Security

- Face registration requires explicit visitor consent.
- Manual check-in is available as an alternative.
- The conversational assistant must not provide medical advice.
- Backend actions must enforce role-based permissions.
- Sensitive visitor information and facial embeddings must be protected.

## Development

Development setup and execution instructions will be maintained here
as the project implementation progresses.