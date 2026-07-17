# Abnormal File Vault – System Design Document

**Version:** 1.0
**Date:** 2026-02-02
**Status:** Implemented

---

## 1. System Overview

The **Abnormal File Vault** is a high-efficiency file hosting system designed to minimize storage costs through intelligent content-addressable deduplication. It provides a secure, responsive REST API for file management and a modern React-based frontend.

### 1.1 High-Level Architecture

```mermaid
graph LR
    User[User (Browser)] <-->|HTTP/JSON| Frontend[React Single Page App]
    Frontend <-->|REST API| Backend[Django REST Framework]
    Backend <-->|SQL| DB[(SQLite Database)]
    Backend <-->|I/O| Storage[Disk /media/uploads]
```

---

## 2. Core Deduplication Logic

The system's distinguishing feature is its ability to detect identical files and store them only once, regardless of filename or user.

### 2.1 The Process
1.  **Ingestion:** When a file is uploaded, the server calculates its **SHA-256 hash**.
2.  **Detection:** The database is queried for an existing record with this `content_hash`.
3.  **Action:**
    *   **New Content:** The file is saved to disk at `media/uploads/{uuid}.{ext}`.
    *   **Duplicate:** The file is **NOT** saved. The new database record points to the *existing* file path. `is_duplicate` is set to `True`.

### 2.2 Deletion Strategy (Reference Counting)
Since multiple database records may point to one physical file, we cannot simply delete the file when a user clicks delete.
1.  User deletes a file record.
2.  System checks: "Are there any *other* records with this `content_hash`?"
    *   **Yes:** Only the database row is deleted. Physical file remains.
    *   **No:** The database row AND the physical file are deleted.

---

## 3. Data Model

We utilize a **Single Model** architecture to keep queries efficient and simple.

### 3.1 File Entity (`files_file` table)

| Field | Type | Indexed | Description |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK | Unique identifier for the record |
| `original_filename` | Varchar | **Yes** | The name provided by the user (searchable) |
| `file` | Varchar | No | Path to the physical blob on disk |
| `content_hash` | Char(64) | **Yes** | SHA-256 fingerprint for deduplication |
| `size` | BigInt | **Yes** | Size in bytes |
| `file_type` | Varchar | **Yes** | MIME type (e.g., `application/pdf`) |
| `is_duplicate` | Boolean | No | Helper flag for UI display |
| `uploaded_at` | DateTime | **Yes** | Timestamp for sorting |

---

## 4. API Design

### 4.1 Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/files/` | List files with pagination, search, and filtering. |
| **POST** | `/api/files/` | Upload a file. Returns 201 Created. |
| **DELETE** | `/api/files/{id}/` | Delete a file reference. |
| **GET** | `/api/files/storage-stats/` | Returns global deduplication efficiency metrics. |

### 4.2 Query Optimization
*   **Search:** Uses database indexes for `icontains` queries on filenames.
*   **Pagination:** Implements Limit/Offset pagination (Page Size: 20) to ensure constant response times ($O(1)$) regardless of total dataset size.
*   **Stats:** Uses optimized SQL `COUNT` and aggregation queries rather than scanning rows in Python.

---

## 5. Security & Storage

### 5.1 Storage Layout
Files are stored physically in:
`/app/media/uploads/<uuid>.<ext>`

*   **Obscurity:** Files are renamed to random UUIDs preventing filename collisions and simple directory scanning.
*   **Isolation:** The storage directory is mounted as a Docker volume, persisting across container restarts.

### 5.2 Security Trade-offs
*   **Current State:** Files are stored as raw bytes. An attacker with physical disk access can read them.
*   **Mitigation Strategy (Future):** Implement AES-256 encryption at rest, encrypting the file stream before writing to disk and decrypting on read.

---

## 6. Scalability

The system is designed to scale to **100,000+ files**.

1.  **Memory:** File hashing is chunked (8KB), allowing uploads of managed files (e.g., 5GB+) without RAM spikes.
2.  **Database:** SQLite handles millions of rows efficiently with the applied B-Tree indexes.
3.  **Network:** Pagination sends minimal data to the client, ensuring the UI remains snappy.
