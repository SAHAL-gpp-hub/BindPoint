# BindPoint

Campus print-job management workflow with FastAPI PDF geometry checks, backend-only pricing, and manual 12-digit UTR verification.

**Status:** `LIVE DEMO` ([bind-point.vercel.app](https://bind-point.vercel.app)) · **Licence:** All rights reserved

## Overview
BindPoint coordinates print requests between students and print-desk administrators. Uploaded PDFs are inspected by PyMuPDF for A4 geometry and page counts before FastAPI computes pricing exclusively on the backend. Manual UPI payments use standard `upi://` deep links verified through unique 12-digit UTR checks before ReportLab generates printable receipts.

## Key Capabilities
- **PDF geometry check:** [`backend/app/core/pdf.py`](https://github.com/SAHAL-gpp-hub/BindPoint/blob/fba97a9/backend/app/core/pdf.py) inspects page count, A4 dimensions, and duplex settings.
- **Backend-only pricing:** [`backend/app/core/pricing.py`](https://github.com/SAHAL-gpp-hub/BindPoint/blob/fba97a9/backend/app/core/pricing.py) computes totals on the server so client submissions cannot alter rates.
- **Manual UPI & 12-digit UTR gate:** [`payments.py`](https://github.com/SAHAL-gpp-hub/BindPoint/blob/fba97a9/backend/app/api/v1/payments.py) + [`Step5Payment.tsx`](https://github.com/SAHAL-gpp-hub/BindPoint/blob/fba97a9/frontend/src/components/student/Step5Payment.tsx) validate unique 12-digit UTRs without bank webhooks.
- **PDF receipts:** [`receipt.py`](https://github.com/SAHAL-gpp-hub/BindPoint/blob/fba97a9/backend/app/core/receipt.py) generates printable ReportLab PDF receipts.

## Architecture
```mermaid
flowchart LR
  U["PDF Upload"] --> P["PyMuPDF (pdf.py)"]
  P --> PR["Server Pricing (pricing.py)"]
  PR --> PAY["upi:// + 12-digit UTR (payments.py)"]
  PAY --> R["ReportLab Receipt (receipt.py)"]
```

## Stack
- **Backend:** FastAPI, Python, PyMuPDF, ReportLab, SQLite/PostgreSQL
- **Frontend:** React, TypeScript
- **Tests:** `26` static pytest functions (`20` backend + `6` E2E; `0` test CI)

## Visuals & Demo
- **Live Frontend:** [bind-point.vercel.app](https://bind-point.vercel.app) (`200`, `260 ms` warm).
- **Backend Health:** Render API responds `401` unauthenticated on `/api/v1/admin/auth/me` (`311 ms` warm; free tier sleeps idle).

## Run It
Configure all runtime secrets strictly via environment variables:

| Variable | Value |
|---|---|
| `SECRET_KEY` | `<set-in-environment>` |
| `DATABASE_URL` | `<set-in-environment>` |
| `ADMIN_EMAIL` | `<set-in-environment>` |
| `ADMIN_PASSWORD` | `<set-in-environment>` |
| `UPI_ID` | `<set-in-environment>` |
| `PAYEE_NAME` | `<set-in-environment>` |

- **Backend:** `cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload`
- **Frontend:** `cd frontend && npm ci && npm run dev`
- **Tests:** `pytest` (`26` static test functions).

## Project Structure
- `backend/` — FastAPI application, `pdf.py`, `pricing.py`, `payments.py`, `receipt.py`
- `frontend/` — React + TypeScript student & admin UI
- `scripts/backup_db.sh` — 14-day backup pruning and 90-day retention helper

## Status and Known Limitations
- Manual 12-digit UTR verification only (no automated bank callbacks, packing slips, or manifests).
- Free-tier Render backend sleeps after idle periods (`> 15 min` spin-down behavior unverified).

## Licence
All rights reserved.

Last verified: 2026-12-11
