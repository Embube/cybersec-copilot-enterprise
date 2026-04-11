# CyberSec Copilot Enterprise
## Live Demo (Local)

Run locally and access:

Frontend: http://localhost:5173  
API Docs: http://127.0.0.1:8000/docs

An AI-powered Security Operations Center (SOC) platform designed to simulate real-world cybersecurity workflows including incident detection, analysis, and automated triage.

---

## Overview

CyberSec Copilot Enterprise is a full-stack cybersecurity application that allows analysts to:

- Monitor security incidents
- Perform AI-driven threat analysis
- Manage and investigate alerts
- Simulate real SOC operations

This project demonstrates practical skills in:
- Cybersecurity operations (SOC)
- API development
- Authentication and security
- AI integration
- Full-stack application design

---

## Key Features

### Authentication and Security
- JWT-based authentication
- Secure login system
- Role-based access (admin)

### Dashboard
- SOC-style analytics view
- Incident statistics
- Monitoring simulation

### Incident Management
- Create and manage security incidents
- Track severity levels (Low, Medium, High, Critical)
- Store raw event logs
- Add analyst notes

### AI-Powered Triage
- Automated incident analysis
- Risk classification
- Actionable recommendations

### Detailed Investigation
- Full incident breakdown
- Source tracking
- Threat classification
- Analyst insights

---

## Architecture

Frontend (React + Vite)  
↓  
Backend API (FastAPI)  
↓  
Database (SQLite)  
↓  
AI Integration

---

## Tech Stack

### Backend
- FastAPI
- SQLAlchemy
- Pydantic
- JWT Authentication
- Python 3.12

### Frontend
- React
- Vite
- JavaScript

### AI Integration
- OpenAI-ready service

### Tools
- Git and GitHub
- Visual Studio Code
- PowerShell

---

## Screenshots

### Login Page
![Login](docs/screenshots/login.png)

### Dashboard
![Dashboard](docs/screenshots/dashboard.png)

### Incidents
![Incidents](docs/screenshots/incidents.png)

### AI Triage
![Triage](docs/screenshots/triage.png)

### Incident Detail
![Incident Detail](docs/screenshots/incident-detail.png)

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/Embube/cybersec-copilot-enterprise.git
cd cybersec-copilot-enterprise
