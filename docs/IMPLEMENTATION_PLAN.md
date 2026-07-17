# Abnormal File Vault – Implementation Plan

> Implementation plan for file deduplication and search/filtering features.

---

> [!IMPORTANT]
> **Design Constraint**: Use ONLY the existing `File` model. Do NOT introduce additional models (like ContentBlob) or foreign key relationships.

---

## 1. System Overview

The Abnormal File Vault extends the starter project with two features:

1. **File Deduplication**: Detects duplicate uploads via SHA-256 hash. Duplicate files share the same physical storage path on disk.

2. **Search & Filtering**: Search by filename, filter by file type, size range, and upload date. Multiple filters combine with AND logic.

---

## 2. High-Level Architecture

| Component | Responsibility |
|-----------|----------------|
| **Django Backend** | REST API, deduplication logic, search/filtering, storage stats |
| **React Frontend** | File upload, file list with search/filter, storage savings display |
| **SQLite Database** | File metadata with indexes for search performance |
| **File Storage** | Physical files in `media/uploads/` directory |

---

## 3. Data Model Design

### File Model (Extended)

**Existing fields (unchanged):**
| Field | Type |
|-------|------|
| id | UUID (primary key) |
| file | FileField |
| original_filename | CharField(255) |
| file_type | CharField(100) |
| size | BigIntegerField |
| uploaded_at | DateTimeField |

**New fields:**
| Field | Type | Purpose |
|-------|------|---------|
| content_hash | CharField(64), indexed | SHA-256 hash for deduplication |
| is_duplicate | BooleanField, default=False | True if file shares storage with another |

**Indexes:**
- `content_hash` – deduplication lookups
- `original_filename` – search
- `file_type`, `size`, `uploaded_at` – filtering

---

## 4. Deduplication Strategy

### Upload Flow
1. Compute SHA-256 hash of uploaded file (chunked for memory efficiency)
2. Query: `File.objects.filter(content_hash=hash).first()`
3. **If match found**: Create new File record using existing file's path, set `is_duplicate=True`
4. **If no match**: Save file to disk, create File record with `is_duplicate=False`

### Delete Flow
1. **Before deletion**: Read and store `file_path` and `content_hash` from the File record
2. Delete the File row from the database
3. Query for remaining File rows with the same `content_hash`
4. **If no rows exist**: Delete the physical file from disk

> [!NOTE]
> The file path must be captured before deleting the database row. Physical deletion depends only on the absence of remaining rows with the same content_hash. Upload order does not affect correctness.

### Storage Savings Calculation
```
Total logical size = SUM(File.size)
Actual storage used = SUM(size) counted once per DISTINCT content_hash
Storage saved = Total logical size - Actual storage used
Savings percentage = (Storage saved / Total logical size) × 100
```

---

## 5. Search & Filtering Strategy

| Parameter | Behavior |
|-----------|----------|
| `search` | Case-insensitive substring match on `original_filename` |
| `file_type` | Prefix match (e.g., "image/" matches "image/png") |
| `min_size` / `max_size` | Range filter on `size` |
| `uploaded_after` / `uploaded_before` | Range filter on `uploaded_at` |

All filters are optional and combine with AND logic.

---

## 6. API Design

### GET /api/files/
List files with optional search and filters.

**Query Parameters:** `search`, `file_type`, `min_size`, `max_size`, `uploaded_after`, `uploaded_before`

**Response:** Array of file objects with `is_duplicate` field included.

### POST /api/files/
Upload file with automatic deduplication.

**Request:** multipart/form-data with `file` field

**Response:** File object including `is_duplicate: true/false`

### DELETE /api/files/{id}/
Delete file record. Physical file deleted only if no other records share the hash.

### GET /api/storage-stats/
**Response:**
```json
{
  "total_files": 150,
  "unique_files": 100,
  "duplicate_files": 50,
  "total_logical_size": 500000000,
  "actual_storage_used": 350000000,
  "storage_saved": 150000000,
  "savings_percentage": 30.0
}
```

---

## 7. Assumptions

1. Global deduplication (no per-user isolation)
2. No authentication required
3. No file size/type restrictions
4. Content-based deduplication (by hash, not filename)
5. SQLite with indexes is sufficient for performance
