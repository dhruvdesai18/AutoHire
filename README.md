
<div align="center">

# AutoHire

**AI-Powered Recruitment & Automated Candidate Assessment**

An end-to-end recruitment platform that automates hiring through intelligent resume screening, multi-agent workforce planning and AI-driven candidate evaluation.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-886FBF?style=flat-square&logo=googlegemini&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Firestore](https://img.shields.io/badge/Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[Live Application](https://autohire-568278938456.us-central1.run.app) · [RecruitManage](https://github.com/dhruvdesai18/RecruitManage)

</div>

---

## Overview

AutoHire simplifies recruitment by automating the entire candidate journey, from job publication to final assessment, while providing recruiters with a centralised decision-making dashboard.

Candidates apply using only their resume. The system handles screening, shortlisting, communication and personalised assessments automatically.

## Key Features

| Feature | Description |
| :--- | :--- |
| AI Workforce Planning | Generate team structures and job descriptions from project requirements |
| Resume Intelligence | Extract candidate information, score resumes and identify skill gaps |
| Automated Shortlisting | Threshold-based screening and personalised email communication |
| Candidate Assessment | Timed, browser-based audio assessments with tailored questions |
| AI Evaluation | Question-level scoring and automated candidate progression |
| Recruiter Dashboard | Manage roles, candidates, scores and decision history |
| Secure Workspaces | Google authentication and isolated recruiter data |

## Recruitment Pipeline

```mermaid
flowchart TD
    A[Project Requirements] --> B[AI Team Planning]
    B --> C[Job Publication]
    C --> D[Candidate Application]
    D --> E[Resume Parsing]
    E --> F[AI Screening]
    F --> G{Screening Passed?}
    G -->|Yes| H[Personalised Shortlist Email]
    G -->|No| I[Rejected]
    H --> J[Recorded Assessment]
    J --> K[AI Evaluation]
    K --> L{Assessment Passed?}
    L -->|Yes| M[Advanced]
    L -->|No| I
    M --> N[Recruiter Dashboard]
    I --> N
```

## Application Preview

### Recruiter Dashboard

Manage job postings, candidate profiles, assessment scores and recruitment decisions from a single workspace.

<div align="center">
<img src="docs/screenshots/dashboard.png" width="100%" alt="Recruiter Dashboard">
</div>

### AI Workforce Planning

Describe a project and let the multi-agent system determine the required roles, generate job descriptions and explain its recommendations.

<div align="center">
<img src="docs/screenshots/team-plan.png" width="49%" alt="AI Team Planning">
<img src="docs/screenshots/team-plan-explanation.png" width="49%" alt="Role Explanation">
</div>

### Candidate Experience

Resume-only applications and personalised, timed audio assessments without requiring candidate accounts.

<div align="center">
<img src="docs/screenshots/apply.png" width="45%" alt="Candidate Application">
<img src="docs/screenshots/interview.png" width="45%" alt="Candidate Assessment">
</div>

<details>
<summary><b>Google Authentication</b></summary>

<br>

<div align="center">
<img src="docs/screenshots/login.png" width="60%" alt="Google Authentication">
</div>

</details>

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Backend | Python, Flask, Gunicorn |
| Frontend | HTML, CSS, JavaScript |
| AI & LLMs | Gemini, Vertex AI, Multi-Agent Systems |
| Document Processing | Google Document AI |
| Database & Storage | Firestore, Google Cloud Storage |
| Authentication | Google Identity Services |
| Communication | Gmail API |
| Infrastructure | Google Cloud Run, Docker, Secret Manager |
| Testing | Pytest |

## Getting Started

<details>
<summary><b>Installation & Configuration</b></summary>

<br>

### Prerequisites

- Python
- Google Cloud project with billing enabled
- Google Cloud CLI
- Gmail OAuth credentials

Enable the following Google Cloud APIs:

- Vertex AI
- Document AI
- Cloud Storage
- Firestore
- Gmail API
- Secret Manager

Create a Cloud Storage bucket, a Firestore database and a Document AI OCR processor.

### Installation

```bash
git clone https://github.com/dhruvdesai18/AutoHire.git
cd AutoHire

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

### Configuration

```bash
gcloud auth application-default login
cp .env.example .env
```

Configure the environment variables using `.env.example`.

Create a Gmail Desktop OAuth client and save its credentials as `client_secret.json`. Configure a separate Web OAuth client for recruiter authentication.

### Run Locally

```bash
python -m app.main
```

Open `http://127.0.0.1:5000`.

</details>

<details>
<summary><b>Project Structure</b></summary>

<br>

```text
AutoHire/
├── app/
│   ├── main.py
│   ├── clients.py
│   ├── config.py
│   ├── document_ai.py
│   ├── gemini.py
│   ├── role_planner.py
│   ├── gmail.py
│   ├── templates/
│   └── static/
├── docs/
│   └── screenshots/
├── tests/
├── Dockerfile
├── requirements.txt
└── .env.example
```

</details>

<details>
<summary><b>Cloud Deployment</b></summary>

<br>

The application is deployed on Google Cloud Run using Docker and Gunicorn.

```bash
gcloud run deploy autohire \
  --source . \
  --region us-central1 \
  --set-env-vars GCP_PROJECT_ID=...,GCS_BUCKET_NAME=...,SECRET_KEY=...,GOOGLE_OAUTH_CLIENT_ID=...,BASE_URL=... \
  --set-secrets=/secrets/token.json=gmail-token:latest
```

Gmail OAuth credentials are managed through Google Secret Manager.

</details>

<details>
<summary><b>Security & Assessment Configuration</b></summary>

<br>

- Server-side Google identity verification.
- Recruiter-level data isolation and ownership validation.
- Secure session management.
- Environment-based configuration and secret management.
- Candidate-facing application and assessment pages without account creation.
- Configurable assessment availability window.
- 30-minute assessment duration.
- Two recording attempts per question, up to 90 seconds each.
- Automatic submission of recorded answers when time expires.

</details>

<details>
<summary><b>Known Limitations</b></summary>

<br>

Gmail OAuth refresh tokens expire every seven days while the OAuth application remains in Google's Testing mode.

Failed shortlist emails can be resent directly from the recruiter dashboard without interrupting candidate applications.

AI-generated scores and recommendations should be reviewed by recruiters before final hiring decisions.

</details>

## Related Project

[**RecruitManage**](https://github.com/dhruvdesai18/RecruitManage)

The original LangGraph-based multi-agent workforce planning and job description generation system, subsequently integrated into AutoHire.

---

<div align="center">

Developed by **[Dhruv Atul Desai](https://github.com/dhruvdesai18)**

[Portfolio](https://dhruvdesai18.github.io/myportfolio/) · [LinkedIn](https://www.linkedin.com/in/dhruvatuldesai18/) · [GitHub](https://github.com/dhruvdesai18)

</div>
