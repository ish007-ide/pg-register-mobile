<div align="center">

# 📱 PG Register Mobile

**The official mobile version of [PG-REGISTER](https://github.com/ish007-ide/PG-REGISTER)**

*A lightweight mobile entry/exit register for PGs and hostels, with an optional door-camera face recognition service.*

[![Live PWA](https://img.shields.io/badge/Live%20App-Try%20on%20Phone-10B981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ish007-ide.github.io/pg-register-mobile/)
[![Main Repo](https://img.shields.io/badge/Desktop%20%2F%20Core-PG--REGISTER-2563EB?style=for-the-badge&logo=github)](https://github.com/ish007-ide/PG-REGISTER)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-Android-119EFF?logo=capacitor&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express)
![Python](https://img.shields.io/badge/Python-InsightFace-3776AB?logo=python&logoColor=white)

</div>

---

> [!NOTE]
> This is the **mobile version of [PG-REGISTER](https://github.com/ish007-ide/PG-REGISTER)**, built for fast on-the-go PG and hostel management as an installable PWA (and Android app via Capacitor).

## 📸 Screenshots

<table>
  <tr>
    <td align="center">
      <img src="docs/screenshots/home.png" width="190" alt="Home screen"><br>
      <b>Home</b><br>
      <sub>Live overview & status</sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/guests.png" width="190" alt="Guests screen"><br>
      <b>Guests</b><br>
      <sub>Directory & history</sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/add-guest.png" width="190" alt="Add guest screen"><br>
      <b>Add Guest</b><br>
      <sub>Photos & consent</sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/manual-log.png" width="190" alt="Manual log screen"><br>
      <b>Manual Log</b><br>
      <sub>Quick in/out fallback</sub>
    </td>
  </tr>
</table>

<p align="center"><i>*Screenshots show demo data only.</i></p>

---

## 📲 Install on Your Phone

1. Open **[ish007-ide.github.io/pg-register-mobile](https://ish007-ide.github.io/pg-register-mobile/)** in Chrome.
2. Tap the **⋮** menu and choose **Add to Home screen**.

---

## ✨ Features

- **Guest Directory & History** — View resident profiles and full in/out movement logs.
- **Consent-First Enrolment** — Add guests with photos and a required consent checkbox.
- **Manual In/Out Logging** — Log entries and exits manually whenever the camera is offline.
- **Door Camera & Unknown Faces** — Live door view and a review page for unrecognised faces.
- **PWA + Android Ready** — Install straight from the browser or package natively with Capacitor.
- **Optional Face Recognition** — Python service with motion gating, face tracking, and in/out direction detection.

---

## 🔄 How It Works

### Daily Usage Flow

```mermaid
flowchart LR
    A[📱 Open App] --> B{Action}
    B -->|New Resident| C[📸 Enrol Guest + Consent]
    B -->|Check-in / Out| D[✍️ Manual In/Out Log]
    B -->|Check Records| E[📋 View Guest History]
    C & D & E --> F[(💾 Device Storage)]
```

### System Architecture

```mermaid
flowchart LR
    subgraph App ["📱 Mobile App (Current: Local Mode)"]
        UI[React + Vite PWA] --> Local[(Device Storage<br/>Capacitor Preferences)]
    end

    subgraph Optional ["📷 Optional Door Camera Stack"]
        Cam[Door Camera / RTSP] --> Rec[Python + InsightFace<br/>Tracking & Direction]
        Rec -->|HTTP| API[Express API<br/>:4000]
        API --> Data[(JSON Files<br/>data/)]
    end

    UI -.->|Planned Sync| API
```

> [!TIP]
> **Current Status (Local Mode):** `useLocalStorage` is set to `true` in `frontend/src/api.js`, so guests and logs are saved locally on the device via Capacitor Preferences. The mobile UI does not yet read from the Express backend or recognition service.

### Project Structure

| Folder | What's Inside |
| :--- | :--- |
| `frontend/` | React, Vite, Tailwind CSS, Capacitor |
| `backend/` | Node.js & Express API |
| `recognition/` | Python, OpenCV, InsightFace, ONNX Runtime |
| `data/` | Local runtime data |

---

## 🚀 Getting Started

### 1. Run the App & API

```bash
git clone [https://github.com/ish007-ide/pg-register-mobile.git](https://github.com/ish007-ide/pg-register-mobile.git)
cd pg-register-mobile
bash setup.sh          # copies .env files and installs dependencies
npm run seed           # loads demo data for the backend
npm run dev:api        # terminal 1 (port 4000)
npm run dev:ui         # terminal 2 (port 5174)
```

Open `http://localhost:5174/pg-register-mobile/` and make sure `CORS_ORIGIN=http://localhost:5174` is set in `backend/.env`.

### 2. Run the Recognition Service *(Optional)*

```bash
cd recognition
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python3 service.py
```

*Note: The first enrolment downloads a ~300 MB recognition model.*

---

## ⚙️ Configuration & API Reference

<details>
<summary><b>Environment Settings</b> (click to expand)</summary>

<br>

Use the same `SERVICE_TOKEN` in `backend/.env` and `recognition/.env`, and set it as `VITE_SERVICE_TOKEN` in `frontend/.env`.

| Setting | File | Purpose |
| :--- | :--- | :--- |
| `DAY_RESET_HOUR` | `backend` | Hour when everyone resets to "in" (default `4`) |
| `CAMERA_SOURCE` | `recognition` | USB camera index or RTSP URL |
| `MATCH_THRESHOLD` | `recognition` | Face match strictness (default `0.42`) |
| `APPROACH_MEANS` | `recognition` | Which direction counts as entering |
| `LIVENESS_ENABLED` | `recognition` | Basic flat/glare image rejection (off by default) |

</details>

<details>
<summary><b>API Endpoints</b> (click to expand)</summary>

<br>

Write requests require the `X-Service-Token` header.

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/health`, `/api/summary` | Status and counts |
| `GET` | `/api/guests`, `/api/guests/:id` | Guest records |
| `GET`, `POST` | `/api/logs` | Movement history & manual entry |
| `GET`, `POST` | `/api/preview`, `/api/preview/state` | Live door view |
| `POST` | `/api/enroll` | Start an enrolment |
| `GET` | `/api/enroll/:jobId` | Enrolment progress |
| `GET`, `POST` | `/api/unknown` | Unrecognised faces |

</details>

---

## 📦 Build & Deploy

- **GitHub Pages:** Pushing to `main` automatically runs `.github/workflows/deploy.yml` to build and publish `frontend/`.
- **Android (Capacitor):**
  ```bash
  cd frontend
  npm run build
  npx cap add android    # first time only
  npx cap sync android
  npx cap open android
  ```

---

> [!IMPORTANT]
> **Privacy:** Face data is biometric data. Enrol residents only with informed consent, keep `data/` out of version control, and delete records when a guest leaves. The service token protects a local network only and is not user authentication.
