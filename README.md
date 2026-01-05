<img width="960" height="564" alt="image" src="https://github.com/user-attachments/assets/201e56fc-d53f-47a4-971a-7621642c4b8e" />

---

# 📘 Content Moderation – Sensitivity Analysis API

A FastAPI-based **content moderation service** that detects **PII, NSFW, and toxic content** using Presidio, SpaCy, and Transformers.

This README is written so that **anyone (including future-you)** can run the project **without trial and error**.

---

## 🧰 Tech Stack

* **Python:** 3.9.x (MANDATORY)
* **Framework:** FastAPI + Uvicorn
* **NLP:** Presidio Analyzer, SpaCy
* **ML:** Transformers, Torch
* **Database/Infra:** MySQL Connector, Vault (hvac)

---

## ⚠️ IMPORTANT (Read First)

> ❌ **Do NOT use Python 3.10+**
> ❌ **Do NOT upgrade dependencies casually**
>
> This project is **intentionally pinned** for Python **3.9** due to binary compatibility of SpaCy / Presidio on Windows.

---

## ✅ Prerequisites

### 1️⃣ Install Python 3.9

Download and install:
👉 [https://www.python.org/downloads/release/python-3918/](https://www.python.org/downloads/release/python-3918/)

During installation:

* ✔️ Add Python to PATH
* ✔️ Install for all users

Verify:

```bash
py -3.9 --version
```

---

## 🚀 Setup Instructions (Step-by-Step)

### 1️⃣ Clone the repository

```bash
git clone <repo-url>
cd ContentModeration-SensitivityAnalysis
```

---

### 2️⃣ Create virtual environment (Python 3.9 ONLY)

```bash
py -3.9 -m venv venv
```

Activate it:

**Windows (PowerShell)**

```powershell
venv\Scripts\activate
```

Verify:

```bash
python --version
```

Expected:

```
Python 3.9.x
```

---

### 3️⃣ Upgrade pip tooling (IMPORTANT)

```bash
python -m pip install --upgrade pip setuptools wheel
```

---

### 4️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

> ⚠️ Do NOT install packages individually
> Always use `requirements.txt`

---

### 5️⃣ Download SpaCy language model

```bash
python -m spacy download en_core_web_sm
```

---

## ▶️ Run the Application

```bash
uvicorn main:app --reload
```

If successful, you will see:

```
Application startup complete.
Uvicorn running on http://127.0.0.1:8000
```

---

## 🌐 API Verification

### 1️⃣ Swagger UI

Open in browser:

```
http://127.0.0.1:8000/docs
```

---

### 2️⃣ Health Check

```
GET /health
```

Expected response:

```json
{
  "status": "ok",
  "service": "content-moderation",
  "python_version": "3.9"
}
```

---

### 3️⃣ Sample Moderation Request

**Endpoint**

```
POST /moderation
```

**Payload**

```json
{
  "text": "My email is test@example.com and phone number is 9876543210"
}
```

Expected:

* PII entities detected
* No server error

---

## 🐳 (Optional) Run with Docker

### Build image

```bash
docker build -t content-moderation-api .
```

### Run container

```bash
docker run -p 8000:8000 content-moderation-api
```

Open:

```
http://localhost:8000/docs
```

---

## 🧪 Common Issues & Fixes

### ❌ `numpy.dtype size changed` error

✔️ You are not using pinned NumPy
➡️ Reinstall from scratch using `requirements.txt`

---

### ❌ `regex`, `srsly`, or `thinc` import errors

✔️ Environment contamination
➡️ Delete `venv` and redo setup steps

---

### ❌ App worked before, now broken

✔️ Dependencies upgraded accidentally
➡️ Recreate venv and reinstall

---

## 🧼 Clean Reset (Guaranteed Fix)

If anything breaks:

```powershell
deactivate
Remove-Item -Recurse -Force venv
py -3.9 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
uvicorn main:app --reload
```

---

## 📌 Notes for Future Maintenance

* Python version upgrades **require dependency review**
* Presidio + SpaCy are **binary-sensitive on Windows**
* Keep `requirements.txt` pinned
* Avoid `pip install --upgrade` blindly

---

## 🏁 Status

✅ Production-ready
✅ Python 3.9 compatible
✅ Stable on Windows
✅ TL-approved dependency alignment

---

Perfect 👍
I’ll **add a clear project architecture diagram** that you can keep in the README and also **explain it in simple words** so even future-you can understand it instantly.

---

## 🏗️ Project Architecture – Content Moderation API

![Image](https://miro.medium.com/0%2AlpV2iH97tJZO5jId)

![Image](https://miro.medium.com/1%2AQTPWZbwCfscGxKxETZmP2w.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2ALnbEczzesB9niRHZcu20kQ.png)

![Image](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2022/04/19/l300_contentmod_fig10.png)

---

## 🔹 High-Level Architecture (Conceptual)

```
Client (Browser / Postman / App)
            |
            v
      FastAPI (main.py)
            |
            v
   Moderation Router
 (routers/moderation.py)
            |
            v
  Orchestrator Pipeline
   (orchestrator.py)
            |
            v
+--------------------------------+
|   Content Moderation Modules   |
|--------------------------------|
| 1. PII Detection (Presidio)    |
|    - SpaCy NLP Engine          |
|    - Regex / Pattern Rules     |
|                                |
| 2. NSFW Detection (Transformers|
|    / Image/Text Models)        |
|                                |
| 3. Toxicity Detection          |
|    (Transformers-based models) |
+--------------------------------+
            |
            v
     Aggregation & Scoring
            |
            v
        API Response
```

---

## 🔹 Component-by-Component Explanation

### 1️⃣ Client Layer

Examples:

* Swagger UI (`/docs`)
* Postman
* Frontend application
* Another backend service

👉 Sends **text (or image references)** to the API.

---

### 2️⃣ FastAPI Entry Point (`main.py`)

Responsibilities:

* Creates FastAPI app
* Registers routers
* Exposes `/health` endpoint
* Starts the server via Uvicorn

```text
main.py
 ├── FastAPI()
 ├── include_router(moderation_router)
 └── /health
```

---

### 3️⃣ Router Layer (`routers/moderation.py`)

Responsibilities:

* Defines API endpoints (e.g. `/moderation`)
* Validates request schema
* Calls the orchestration logic

This keeps:

* API logic ❌
* Business logic ❌

Clean separation ✔️

---

### 4️⃣ Orchestrator (`orchestrator.py`)

**This is the brain of the system.**

Responsibilities:

* Controls execution order
* Batches records
* Calls all detection modules
* Aggregates results
* Produces final response

Example flow:

```
input text
 → run_pii()
 → run_toxicity()
 → run_nsfw()
 → merge results
```

---

### 5️⃣ Detection Modules (`modules/`)

Each module is **independent and replaceable**.

#### 🔐 PII Detection

* Uses **Presidio Analyzer**
* Backed by **SpaCy NLP**
* Regex + ML based entity detection
* Examples: phone, email, PAN, Aadhaar

#### 🚨 Toxicity Detection

* Transformers-based text classification
* Detects abusive or harmful language

#### 🔞 NSFW Detection

* Transformers / image-text models
* Flags unsafe content

---

### 6️⃣ NLP & ML Stack

```
Presidio
 └── SpaCy
      ├── Thinc
      ├── NumPy (pinned)
      └── srsly / ujson
```

This is why:

* Python 3.9 is required
* Versions are pinned

---

### 7️⃣ Response Layer

* Results are merged into a single JSON
* Includes:

  * Detected entities
  * Severity / confidence
  * Counts / flags

Returned to:

* Client
* Frontend
* Another microservice

---

## 🧠 One-Line Explanation

> “The system follows a modular FastAPI → Orchestrator → NLP/ML pipeline architecture, where each moderation capability is isolated and independently scalable.”

