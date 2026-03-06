# 🔦 LumiRoute

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

An **AI-assisted navigation system** that augments traditional routing with contextual geospatial risk modeling. LumiRoute goes beyond time and traffic — it scores every candidate route against historical crime density and ranks results using a multi-objective optimization formula that balances travel efficiency against real-world safety exposure.

> 🌐 **Live:** [lumiroute.vercel.app](https://lumiroute.vercel.app) · **API:** [lumiroute.onrender.com](https://lumiroute.onrender.com)

---

## 🎯 The Problem

Standard navigation systems have a single optimization objective: **minimize travel time**. They do not account for the safety profile of a route. LumiRoute introduces a second objective:

```
Final Score = α · Travel Time + β · Contextual Safety Risk
```

Where `α` and `β` are tunable weighting parameters. This transforms route selection from a one-dimensional problem into a **multi-objective decision system** that can balance speed and safety dynamically.

---

## ✨ Features

### 🧭 Intelligent Route Scoring
- Fetches multiple candidate routes from the Google Maps API
- Computes a **safety score** per route using a segment-level risk model
- Ranks routes from fastest to safest
- Applies **mode-aware weighting** — walking, transit, and driving each carry different risk profiles

### 🗺️ Crime Density Visualization
- Spatial heat overlay of historical crime events
- Interactive map exploration powered by Google Maps JavaScript API
- Data sourced from the **City of Chicago — Crimes 2001 to Present** dataset

### 🚶 Live Walk Mode
- Real-time GPS position tracking (2-second polling)
- Risk-aware status monitoring along the selected route
- Shareable tracking link — send your live location to a contact
- Status escalation detection for off-route or overdue check-ins

### 🏗️ Production-Ready Architecture
- Frontend deployed on **Vercel**, backend on **Render**
- Environment-based configuration
- Efficient spatial filtering to keep scoring sub-second
- Scalable toward PostGIS and spatial indexing

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js, TypeScript, Tailwind CSS |
| **Backend** | Python, FastAPI |
| **ML / Spatial** | Scikit-learn, inverse-distance weighting |
| **Mapping** | Google Maps JavaScript API |
| **Dataset** | City of Chicago — Crimes 2001 to Present |
| **Deployment** | Vercel (frontend), Render (backend) |

---

## 🧠 How the Risk Model Works

### 1. Dataset
Crime events are loaded from the [City of Chicago Public Safety dataset](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2/about_data) — one of the largest public crime records in the US, covering 2001 to present with geolocation, crime type, and timestamp per event.

Each crime type carries a **severity weight**:

| Crime Type | Weight |
|---|---|
| Homicide | 1.0 |
| Robbery | 0.8 |
| Assault | 0.7 |
| Theft | 0.4 |
| Other | 0.2 |

### 2. Bounding Box Filtering
Rather than scanning the entire dataset per request, only crimes within the route's geographic bounding box are evaluated. This reduces complexity from `O(N_crimes × N_segments)` to `O(N_filtered × N_segments)` — enabling sub-second scoring.

```
Filtered Crimes = { c ∈ Dataset | c ∈ BoundingBox(route) }
```

### 3. Segment-Level Risk Scoring
Each route is discretized into coordinate segments. For every segment `sᵢ`, risk is accumulated from nearby crime events using an **inverse-distance decay function**:

```
Risk(sᵢ) = Σ [ wⱼ · f(dᵢⱼ) ]

where:
  dᵢⱼ = distance between segment sᵢ and crime event j
  f(d) = inverse-distance decay
  wⱼ  = severity weight of crime type j

Total Route Risk = Σ Risk(sᵢ)
```

### 4. Mode-Specific Weighting

| Mode | Risk Logic |
|---|---|
| **Walking** | Uniform segment weighting |
| **Transit** | Increased weighting near stop clusters (higher observed crime density) |
| **Driving** | Reduced pedestrian exposure weighting |

### 5. Multi-Objective Ranking
Routes are scored and sorted ascending by:

```
Final Score = α · Travel Time + β · Adjusted Risk
```

The result: the user sees both the **fastest** and the **safest** options ranked clearly.

---

## 🏛️ System Architecture

```
┌─────────────────────────┐
│       User Client       │
│  (Browser / Mobile Web) │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│        Frontend         │
│  Next.js + TypeScript   │
│  Google Maps API        │
│  Tailwind CSS           │
└────────────┬────────────┘
             │  REST
             ▼
┌─────────────────────────┐
│      Backend API        │
│       FastAPI           │
│  RouteSafetyAgent       │
│  Scikit-learn utilities │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│   Risk Scoring Engine   │
│  Bounding Box Filter    │
│  Segment Risk Model     │
│  Mode Weighting         │
│  Multi-objective Rank   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│     Crime Dataset       │
│  Chicago Crimes CSV     │
│  (2001 – Present)       │
└─────────────────────────┘
```

---

## 🔌 API Reference

**Base URL:** `https://lumiroute.onrender.com`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health check → `{ "status": "ok" }` |
| `POST` | `/score` | Score and rank candidate routes |
| `POST` | `/walk/start` | Start a live walk session → returns `token` |
| `POST` | `/walk/update/{token}` | Push current GPS position |
| `GET` | `/walk/{token}` | Get live session state |

**Score routes — request:**
```json
{
  "routes": [
    {
      "duration_seconds": 720,
      "mode": "walking",
      "coordinates": [{ "lat": 41.8781, "lng": -87.6298 }]
    }
  ]
}
```

**Score routes — response:**
```json
{
  "ranked_routes": [
    {
      "duration_seconds": 720,
      "mode": "walking",
      "safety_score": 0.82,
      "normalized_risk": 0.18
    }
  ]
}
```

**Live walk session schema:**
```json
{
  "token": "abc123xyz",
  "user_label": "Gabrielle",
  "live_active": true,
  "escalated": false,
  "off_route": false,
  "seconds_left": 42,
  "last_checkin_iso": "2026-03-01T08:45:12Z",
  "lat": 41.8781,
  "lng": -87.6298
}
```

---

## 📂 Project Structure

```
lumiroute/
├── frontend/                        # Next.js + TypeScript
│   ├── app/
│   │   ├── page.tsx                 # Main map + routing UI
│   │   └── walk/[token]/page.tsx    # Live walk tracking view
│   ├── components/
│   │   ├── RoutePanel.tsx           # Route results + ranking display
│   │   ├── MapView.tsx              # Google Maps integration
│   │   └── LiveWalkStatus.tsx       # Real-time walk monitor
│   └── tailwind.config.ts
│
├── backend/                         # FastAPI + Python
│   ├── main.py                      # API routes
│   ├── agent.py                     # RouteSafetyAgent — core scoring logic
│   ├── risk_model.py                # Bounding box filter, segment scoring
│   ├── mode_weights.py              # Walking / transit / driving logic
│   ├── walk_sessions.py             # Live walk session state management
│   └── data/
│       └── crimes.csv               # Chicago crime dataset
│
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js 18+
- Python 3.10+
- Google Maps API key (Maps JavaScript API + Directions API enabled)

### Frontend

```bash
cd frontend
npm install
```

Create `.env.local`:
```env
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
NEXT_PUBLIC_API_URL=http://localhost:8000
```

```bash
npm run dev
# → http://localhost:3000
```

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
# → http://localhost:8000
```

Place your `crimes.csv` (from the [Chicago Data Portal](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2/about_data)) inside `backend/data/`.

---

## 🌱 Future Roadmap

- [ ] PostGIS spatial indexing for production-scale crime queries
- [ ] Temporal crime modeling — weight events by time of day and day of week
- [ ] Predictive risk forecasting using historical patterns
- [ ] WebSocket real-time streaming for live walk (replace polling)
- [ ] Reinforcement learning for personalized route preferences
- [ ] Municipal safety API integration for live incident data

---

## 👩‍💻 About Me

Built by **Carlota Arzúa** — a full-stack developer and ML enthusiast who builds systems that combine spatial data, machine learning, and real-world impact.

- 💼 [LinkedIn](https://www.linkedin.com/in/carlota-a-53a75b206/)
- 🌐 [Portfolio]()
- 📧 carlotaarzua@gmail.com

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
