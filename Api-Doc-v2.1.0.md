# Demacia BOM App API Documentation (v2.1.0)

Welcome to the **Demacia BOM App API v2.1.0 Specification**. This API exposes endpoints for synchronizing Onshape CAD assembly data, managing MongoDB inventory parts and work orders, performing cloud file operations via Google Drive, and exporting CAD formats (STL, Parasolid, SolidWorks).

---

## 📌 Base Configuration

- **Base URL:** `/api`
- **Content-Type:** `application/json` (unless uploading raw file streams)
- **Authentication:** Server-to-Server via Onshape Glassworks API Keys (`ONSHAPE_ACCESS_KEY`/`ONSHAPE_SECRET_KEY`) and Google Drive OAuth2 Refresh Tokens.

---

## 📑 Table of Contents
- [1. Health & Session Check](#1-health--session-check)
- [2. Part Management API (`/api/db/part`)](#2-part-management-api-apidbpart)
- [3. Assembly & BOM API (`/api/db/bom`)](#3-assembly--bom-api-apidbbom)
- [4. Work Order & Production API (`/api/db/workOrder`)](#4-work-order--production-api-apidbworkorder)
- [5. Onshape CAD Proxy API (`/api/onshape`)](#5-onshape-cad-proxy-api-apionshape)
- [6. Google Drive Storage API (`/api/drive`)](#6-google-drive-storage-api-apidrive)
- [7. Enums & Lookups API (`/api/enum`)](#7-enums--lookups-api-apienum)
- [8. Error Response Formats](#8-error-response-formats)

---

## 1. Health & Session Check

### `GET /api`
Verifies backend status, Onshape API session validity, and Google Drive connectivity.

* **Response:** `200 OK`
```json
{
  "status": "online",
  "onshapeAuth": true,
  "driveAuth": true,
  "version": "2.1.0"
}