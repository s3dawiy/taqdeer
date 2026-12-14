# Taqdeer | تقدير — Geospatial Real Estate Valuation & Property Tax Platform *(Architecture Showcase)*

![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ML](https://img.shields.io/badge/Explainable_ML-R²_0.98_%7C_SHAP-E6B85C?style=for-the-badge)
![React](https://img.shields.io/badge/React_19-TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=0B0E14)
![Source](https://img.shields.io/badge/Source_Code-Private_IP-334155?style=for-the-badge)

> *Note: Full production codebase is maintained in a private repository (`taqdeer-source`). This showcase documents the complete system architecture, ML valuation pipeline, Egyptian Built Property Tax Law No. 196/2008 rules, and sovereign security design.*

## System Architecture

```mermaid
flowchart LR
  subgraph Portals["Dual Isolated Frontends (React 19 + TypeScript)"]
    C["Citizen Valuation Portal<br/>Thermal Ankh Heatmap · Deed Upload · Signed PDF Certs"]
    A["Sovereign Admin Portal<br/>TOTP 2FA Gate · What-If Tax Simulator · Audit Chain"]
  end

  subgraph Backend["FastAPI Sovereign Backend (29 Endpoints)"]
    SEC["OWASP Headers · Rate Limiter (429) · HS256 JWT + jti Revocation · RBAC"]
    ML["TaqdeerGBDT Engine (R²=0.98, MAPE=4.73%)<br/>Additive SHAP Waterfall · Market/Rental/Auction Values"]
    TAX["Law No. 196/2008 Tax Engine + DB-Wide What-If Simulator<br/>6 Asset Classes (Residential/Commercial/Admin/Industrial/Hotel/Land)"]
    GEO["SciPy kmeans2 Homogeneous Zones + Haversine Anomaly Detection"]
    DOC["PyMuPDF/DOCX Deed Extractor + ReportLab RTL Arabic PDF/QR (HMAC-SHA256)"]
    AUD["Append-Only SHA-256 Hash-Chained Audit Ledger"]
  end

  DB[("SQLAlchemy / SQLite (10 Normalized Tables)")]

  C & A --> SEC
  SEC --> ML & TAX & GEO & DOC & AUD
  ML & TAX & GEO & DOC & AUD --> DB
```

## Verified Technical Metrics
- **Valuation Model:** Trained vectorized `TaqdeerGBDT` predicting `log(price/m²)` with `R² = 0.98`, `MAPE = 4.73%`, and exact additive SHAP Waterfall explanations across 6 real estate asset classes.
- **Tax Compliance:** Exact Law No. 196/2008 computation (`30%` residential maintenance + `24K` exemption; `32%` non-residential + `1.2K` exemption; `0%` land) with real-time What-If fiscal simulation.
- **Sovereign Security & Verification:** `bcrypt` PIN hashing, RFC-6238 `pyotp` TOTP 2FA, `HMAC-SHA256` signed Arabic RTL PDF certificates with logo-centered QR codes, tamper-evident SHA-256 hash-chained audit ledger, and `7/7` passing `pytest` integration tests.

---
**Author:** [Ziad Sadawy](https://s3dawy.vercel.app) · [LinkedIn](https://linkedin.com/in/s3dawy)
