# IT ManagerOps — Multi-Cloud Infrastructure Orchestration Platform

> A local-first operations cockpit that unifies how infrastructure teams **plan, configure, deliver and govern** multi-site rollouts — cloud, network, security and virtualization in one workspace.

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![Postgraduate Project](https://img.shields.io/badge/Postgraduate-Project-0A66C2)

---

## Overview

IT ManagerOps (internally **NetOps Platform**) is a full-stack infrastructure orchestration suite built as a postgraduate project. Instead of a generic project tracker, it connects the whole lifecycle of an enterprise rollout:

| Area | What the platform covers |
|---|---|
| **Architecture & design** | 26-stage reasoning pipeline (network, cloud, virtualization, security, storage, DevOps architects…) that turns a topology blueprint into HLD/LLD documentation |
| **Agile delivery** | Epics → Stories → Kanban board with drag-and-drop and CAB approval before *Done* |
| **Live inventory** | Sites, ISP contracts, servers, network devices and cloud accounts |
| **Multi-cloud portal** | Unified views for AWS, Azure, Google Cloud and Huawei Cloud (inventory, network, security, cost, compliance) |
| **Operational domains** | VPN, SD-WAN, wireless, VoIP, CCTV, backup, print server, licenses, vendors |
| **DCIM** | Data-center digital twin (3D racks, cabling, power, thermal views) |
| **DevOps integration** | GitHub config push/pull and bidirectional Jira task sync |
| **Governance** | Full audit trail, evidence attachments and executive reporting |

## Architecture

```mermaid
flowchart TB
    subgraph Client["Client tier"]
        UI["React 19 + Vite SPA<br/>33 page modules"]
    end
    subgraph Server["Application tier"]
        API["FastAPI REST API<br/>72 routes · JWT auth"]
        INT["Integration engine<br/>GitHub · Jira · folder sync"]
        ORM["SQLAlchemy 2.0 ORM"]
    end
    subgraph Data["Data tier"]
        DB[("SQLite")]
        FS["workspaces/ (configs, docs, evidence)"]
    end
    UI -->|HTTP / JSON| API
    API --> INT
    API --> ORM --> DB
    API --> FS
    INT -->|Contents API| GH["GitHub"]
    INT -->|REST v2/v3| JR["Jira"]
```

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router, Recharts, Three.js (React Three Fiber), dnd-kit |
| Backend | FastAPI, Uvicorn, Pydantic, SQLAlchemy 2.0 |
| Security | JWT (PyJWT), bcrypt password hashing, Fernet-encrypted integration secrets, CORS allow-list |
| Data | SQLite + filesystem workspaces (local-first) |
| Integrations | GitHub Contents API, Jira REST API |
| Deployment | Docker Compose (backend + frontend), Windows one-click launcher |

## Network lab included

`network-configs/` contains a Cisco Packet Tracer lab used as the platform's sample estate: **2 sites × 3-tier campus design (core, distribution, access) — 12 switches**, each exported with running/startup configs and verification output (`show vlan`, `show ip ospf neighbor`, `show etherchannel summary`, `show spanning-tree summary`).

`workspaces/` contains a sample project with generated **HLD, LLD, Security Design and Technical Handover** documents.

## Getting started

**Option 1 — Docker Compose**
```bash
cp .env.example .env          # set NETOPS_JWT_SECRET to a long random string
docker compose up --build
```

**Option 2 — Local**
```bash
# Backend
cd saas/backend
pip install -r requirements.txt
python -m uvicorn main:app --host localhost --port 8000 --reload

# Frontend (new terminal)
cd saas/frontend
npm install
npm run dev
```

| URL | Purpose |
|---|---|
| http://localhost:5173 | Web application |
| http://localhost:8000/docs | Swagger API explorer |

On Windows you can also run `RunPlatform.bat`. A demo admin account is created on first start — **change the default password before any real use.**

## Repository structure

```
├── saas/
│   ├── backend/        FastAPI app, models, auth, GitHub/Jira integrations
│   ├── frontend/       React SPA (pages, API client, 3D DCIM scene)
│   ├── data/           Kanban seed & export files
│   └── logos/          Vendor logo assets
├── network-configs/    Packet Tracer lab exports (2 sites, 12 switches)
├── workspaces/         Sample project: configs, HLD/LLD, epics
├── documentation/      Architecture, product docs, executive brief (PDF)
├── docker-compose.yml
└── start.py            Startup helper
```

## Documentation

- [Architecture & technology stack](documentation/ARCHITECTURE.md)
- [Product documentation (every module & API)](documentation/PRODUCT_DOCUMENTATION.md)
- [Executive brief (PDF)](documentation/NetOps_Platform_Executive_Brief_v2.1.pdf)

## Author

**Abdelrahman Waleed Alm-Eldeen** — Cloud Engineer · AWS Certified Solutions Architect – Associate
[LinkedIn](https://www.linkedin.com/in/abdo-waleed-a00178289) · [Portfolio](https://aws-study-book.vercel.app/author)
