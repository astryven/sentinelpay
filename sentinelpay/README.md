# SentinelPay (demo)

AI-assisted fraud monitoring for ONE bank. Internal tool for bank employees; a Bank Simulator stands in for the core banking system.

## Run
Double-click `index.html` (internet needed once for the Inter font and Lucide icons CDN).
Or serve it: `python -m http.server 8000` then open http://localhost:8000

## Demo accounts
- Administrator: admin@bank.dz / Admin#2026
- Fraud Analyst: analyst@bank.dz / Analyst#2026
- Security Officer: security@bank.dz / Secure#2026

## What is real vs simulated
Real (runs in the browser): SHA-256 model integrity check, HMAC-SHA256 audit chain with tamper detection, role checks in page logic, case workflow, CSV export.
Simulated: bank API endpoint, database (in-memory, resets on reload), the model (hand-set logistic regression in JS, not scikit-learn), security events marked "Simulated".

## Next step toward production
React+Vite+TS frontend, FastAPI backend (Pydantic, SQLAlchemy, PostgreSQL), Argon2, JWT/session auth, server-side RBAC, HMAC-signed bank API with replay protection, scikit-learn model trained on real data, audit HMAC key stored outside the DB.
