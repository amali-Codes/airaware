# AirAware 🌿

**An AI-powered urban air-quality assistant that turns real-time AQI data into personalized health and wellness recommendations.**

AirAware helps people understand the air quality in their city and make more informed daily decisions based on their lifestyle, household needs, and sensitivity to air pollution.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Running Tests](#running-tests)
- [Deployment](#deployment)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [License](#license)

---

## Overview

Air pollution affects everyday activities, outdoor exercise, and personal well-being. However, air-quality information is more useful when people can understand what it means for their individual circumstances.

AirAware addresses this by combining:

- Air-quality information retrieved from the Open-Meteo API.
- AI-generated recommendations using Google Gemini.
- A rule-based fallback recommendation mechanism when the Gemini client is unavailable.
- A personalized user profile that helps tailor recommendations.

The application consists of a React frontend and a FastAPI backend.

## Features

- **City-based air-quality lookup:** Retrieve current air-quality information for a selected city.
- **Personalized recommendations:** Generate recommendations using lifestyle and household profile information.
- **AI integration:** Use Google Gemini for AI-powered recommendations when configured and available.
- **Fallback recommendations:** Provide rule-based recommendations when the Gemini client cannot be initialized.
- **User profiles:** Account for household members, sensitivities, exercise habits, air purifiers, and outdoor mask usage.
- **REST API:** Expose backend functionality through FastAPI endpoints.
- **Health checks:** Provide endpoints to check backend service status.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Data validation | Pydantic |
| AI integration | Google Gemini (`google-genai`) |
| Air-quality data | Open-Meteo API |
| HTTP requests | HTTPX |
| Testing | Pytest |

## Architecture

```mermaid
flowchart TD
    User[User] --> Frontend[React Frontend]
    Frontend --> API[FastAPI Backend]

    API --> AQ[Air Quality Service]
    AQ --> OpenMeteo[Open-Meteo API]

    API --> RS[Recommendation Service]
    RS --> Gemini[Google Gemini]
    RS --> Fallback[Rule-Based Fallback]

    OpenMeteo --> AQ
    Gemini --> RS
    Fallback --> RS
    RS --> API
    API --> Frontend
    Frontend --> User
```

## Project Structure

```text
airaware/
├── backend/
│   ├── main.py
│   ├── learning_location.py
│   ├── schemas/
│   │   ├── air_quality.py
│   │   ├── recommendations.py
│   │   └── user_profile.py
│   ├── services/
│   │   ├── open_meteo.py
│   │   ├── recommendation_service.py
│   │   └── gemini_recommendations.py
│   ├── tests/
│   │   ├── test_open_meteo.py
│   │   ├── test_recommendations.py
│   │   └── test_user_profile.py
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.tsx
│   ├── package.json
│   ├── vite.config.ts
│   └── .env.example
│
├── requirements.txt
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11
- Node.js and npm
- Git
- A Google Gemini API key (optional; the backend has a fallback recommendation mechanism)

### 1. Clone the repository

```powershell
git clone https://github.com/amali-Codes/airaware.git
cd airaware
```

### 2. Set up the Python environment

Create the virtual environment in the project root:

```powershell
python -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install backend dependencies:

```powershell
pip install -r requirements.txt
```

### 3. Configure the backend

Create your local backend environment file from the example:

```powershell
Copy-Item backend\.env.example backend\.env
```

Configure the environment variables in your local environment or deployment platform. For example, in PowerShell:

```powershell
$env:GEMINI_API_KEY="your_gemini_api_key"
```

The Gemini API key is optional. Leave it unset if you want to use the fallback recommendation mechanism.

### 4. Start the backend

From the project root:

```powershell
uvicorn backend.main:app --reload --port 8000
```

Backend API:

`http://localhost:8000`

Interactive API documentation:

`http://localhost:8000/docs`

### 5. Set up the frontend

Open a second terminal and navigate to the frontend:

```powershell
cd frontend
npm install
```

Create the frontend environment file:

```powershell
Copy-Item .env.example .env
```

Start the development server:

```powershell
npm run dev
```

The Vite development server will display the local frontend URL in the terminal.

## Environment Variables

### Backend

File: `backend/.env.example`

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Optional Google Gemini API key. |
| `FRONTEND_ORIGINS` | Comma-separated list of frontend origins allowed by the backend CORS configuration. |

Example:

```env
FRONTEND_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
GEMINI_API_KEY=
```

### Frontend

File: `frontend/.env.example`

| Variable | Description |
|---|---|
| `VITE_API_URL` | Base URL of the FastAPI backend. |

Example:

```env
VITE_API_URL=http://localhost:8000
```

**Security note:** Never commit actual API keys or secret environment files to GitHub.

## API Reference

The backend exposes the following endpoints.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Returns the backend welcome message and running status. |
| GET | `/health` | Basic health check. |
| GET | `/api/health` | API health check. |
| GET | `/api/air-quality?city={city}` | Retrieves air-quality information for a city. |
| GET | `/api/recommendations` | Generates recommendations using query parameters and profile information. |
| POST | `/api/recommendations` | Generates recommendations using a JSON request body. |

### GET `/api/recommendations`

Required query parameter:

- `city`

Optional query parameters:

- `lifestyle`
- `exercise_habits`
- `sensitivity`
- `has_air_purifier`
- `uses_mask_outdoors`

### POST `/api/recommendations`

Accepts a JSON request containing a city and an optional user profile.

Example request:

```json
{
  "city": "Bengaluru",
  "profile": {
    "lifestyle": "working professional",
    "exercise_habits": "outdoor",
    "has_air_purifier": false,
    "uses_mask_outdoors": false
  }
}
```

See the FastAPI interactive documentation at `/docs` for the complete request and response schemas.

## Running Tests

The backend test suite contains three test modules covering:

- Open-Meteo service functionality.
- Recommendation generation.
- User profile validation.

Install pytest separately if it is not already available:

```powershell
pip install pytest
```

Run the tests from the project root:

```powershell
python -m pytest backend/tests
```

## Deployment

### Backend — Render

AirAware's FastAPI backend can be deployed on [Render](https://render.com/).

Use the following configuration:

| Setting | Value |
|---|---|
| Runtime | Python 3 |
| Branch | `main` |
| Root Directory | Leave blank |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn backend.main:app --host 0.0.0.0 --port $PORT` |

Configure the backend environment variables in Render:

- `GEMINI_API_KEY`
- `FRONTEND_ORIGINS`

Once the frontend is deployed, update `FRONTEND_ORIGINS` with its actual deployment origin.

### Frontend

The React frontend can be deployed separately on a static frontend hosting platform. Configure `VITE_API_URL` with the deployed backend URL before building the frontend.

## Limitations and Future Improvements

Potential areas for further development include:

- Adding air-quality forecasts and historical trend analysis.
- Introducing caching to reduce repeated external API requests.
- Expanding personalization options and recommendation capabilities.
- Supporting additional air-quality standards.
- Improving automated testing and deployment workflows.
- Adding more location-aware and context-sensitive insights.

## License

This project is licensed under the MIT License.
See [LICENSE](LICENSE) for details.
---

**AirAware — Breathe smarter. Live better.**