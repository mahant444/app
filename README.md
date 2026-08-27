# 🛡️ DeepFake Detective – Autonomous Media Verification Platform
**Version:** 1.0 (Production-Ready)  
**Target Deployment:** Railway.app (Dockerized FastAPI + Next.js 14 + PostgreSQL)

---

## 🎯 Core Mission & Non-Negotiable Safeguards

1. **Privacy by Design**:
   - Media processed entirely in-memory or wiped automatically within **24 hours**.
   - Only AES-256 encrypted verification hashes and structured findings are stored.
   - GDPR/CCPA compliant 1-click permanent data erasure (`DELETE /api/delete/{id}`).
2. **Probabilistic Trust Scoring**:
   - Never outputs binary "100% Real" or "100% Fake" claims.
   - Outputs a **Trust Score (0–100)** with confidence intervals (e.g. $88 \pm 4.2\%$) and mandatory legal disclaimers.
3. **Human-in-the-Loop Oversight**:
   - Verifications scoring between **40% and 60%** are automatically flagged and routed to the **Reviewer Dashboard** (`/review-queue`) for analytical oversight.
4. **WCAG 2.1 AA Accessibility**:
   - High-contrast visual tokens, dark/light theme, keyboard navigable landmarks, and screen-reader announcements.
5. **Cost Control & Rate Limits**:
   - **Quick Check (Free)**: 5 verifications / hour per client IP hash.
   - **Deep Scan (Premium)**: 50 verifications / hour with pixel-level deconvolution.
   - Automatic CAPTCHA challenge triggered after 3 failed upload attempts.

---

## 🏗️ Multi-Agent Architecture

```mermaid
graph TD
    User([User / Browser]) <-->|HTTPS / WSS| FE[Next.js 14 Frontend\nTailwind + Radix + i18n]
    FE <-->|REST + WebSocket| BE[FastAPI Backend + AsyncIO]
    BE --> RL[Token Bucket Rate Limiter\n5 Free/hr, 50 Premium/hr]
    BE --> SEC[AES-256-GCM Encryption\n& Privacy Lifecycle Manager]
    BE --> DB[(PostgreSQL / SQLite\nVerifications, Audit, Reviews)]
    BE --> ORCH[LangGraph Agent Orchestrator]
    
    subgraph "Multi-Agent Forensics Pipeline"
        ORCH -->|Step 1| AA[Agent A: Metadata Forensics\nEXIF, IPTC, Edit History]
        ORCH -->|Step 2| AB[Agent B: Visual Forensics\nELA, FFT, Noise, Face Distortion]
        ORCH -->|Step 3| AC[Agent C: Source Provenance\npHash, Reverse Search, First-Seen]
        ORCH -->|Step 4| AD[Agent D: Context Verifier\nDeepfake DB & Generative Signatures]
    end
    
    AA & AB & AC & AD --> TS[Trust Score Engine\n25% A + 35% B + 25% C + 15% D]
    TS --> HIL{Score 40-60%?}
    HIL -->|Yes| MQ[Human Review Queue]
    HIL -->|No| RES[Structured Verification Result]
    MQ --> RD[Reviewer Dashboard]
```

---

## 🔬 Autonomous Forensic Agents Breakdown

| Agent | Forensic Domain | Methods & Signals Analyzed | Weight |
|---|---|---|---|
| **Agent A** | **Metadata Forensics** | EXIF, IPTC, XMP parser, camera hardware sensor signatures (Canon, Nikon, Apple, Sony), AI generation software headers (Midjourney, Stable Diffusion, ComfyUI, DALL-E). | **25%** |
| **Agent B** | **Visual Forensics** | Error Level Analysis (ELA) compression boundary variance, 2D Fast Fourier Transform (FFT) harmonic grid peak ratios, high-pass Laplacian noise smoothing. | **35%** |
| **Agent C** | **Source Provenance** | Perceptual hashing (pHash, dHash, aHash), Hamming distance matching against authoritative news archives and viral synthetic media hoaxes. | **25%** |
| **Agent D** | **Context & Model DB** | Watermark detection (SynthID, C2PA), AI generation resolution presets (1024x1024, 512x512), generative filename heuristics. | **15%** |

### Mathematical Trust Score Formula

$$\text{Trust Score} = \text{round}\left(\text{clamp}\left(0.25 \cdot S_A + 0.35 \cdot (100 - P_{B\_\text{GAN}}) + 0.25 \cdot S_C + 0.15 \cdot S_D, 0, 100\right)\right)$$

- **$S_A$**: Metadata integrity score ($0 \dots 100$, where $100 =$ verified camera hardware).
- **$P_{B\_\text{GAN}}$**: Visual synthetic probability ($0 \dots 100$, where $0 =$ organic sensor noise).
- **$S_C$**: Source provenance credibility ($0 \dots 100$, where $100 =$ indexed in authoritative archive).
- **$S_D$**: Context & Deepfake DB clean score ($0 \dots 100$, where $100 =$ clean of synthetic watermarks).

---

## 🚀 Quickstart & Local Setup

### 1. Backend Setup
```bash
cd backend
py -m pip install -r requirements.txt
python run_server.py
```
*Backend runs on `http://127.0.0.1:8000` (API documentation at `/docs`).*

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
*Frontend runs on `http://localhost:3000`.*

### 3. Running Test Suite & 60-Sample Benchmark
```bash
py -m pytest backend/tests -v
```
Evaluates:
- Unit tests for Agents A, B, C, D
- Scoring engine bounds & confidence intervals
- API endpoints & WebSocket progress
- **Self-Testing Benchmark Suite**: 25 Authentic, 25 Synthetic/Fake, 10 Edge Cases ($\ge 85\%$ Accuracy).

---

## 🚢 Deployment to Railway.app

1. **Create New Project on Railway**: Connect GitHub repository.
2. **Add PostgreSQL Database**: Provision a Railway PostgreSQL instance.
3. **Set Environment Variables**:
   ```env
   DATABASE_URL=${{Postgres.DATABASE_URL}}
   SECRET_KEY=generate_a_secure_32_byte_string
   ENVIRONMENT=production
   PORT=8000
   ```
4. **Deploy**: Railway will automatically build using the multi-stage `Dockerfile` and verify health on `/api/health`.

---

## ⚖️ Legal & Privacy Compliance

- **GDPR & CCPA**: Explicit user consent for provenance lookups; right to immediate erasure; 24-hour auto-purge daemon.
- **Probabilistic Disclaimer**: Prominently displayed on all web interfaces and downloadable PDF certificates.
- **Anti-Abuse Safeguards**: Token-bucket sliding window rate limiting (5 free / hr) and CAPTCHA challenge triggers.
