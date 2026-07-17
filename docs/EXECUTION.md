# Abnormal File Vault – Execution Guide

> Step-by-step implementation guide. Complete each step, verify, and commit before proceeding.

---

## Phase 1: Extend File Model

### Step 1.1: Add Deduplication Fields to File Model
**Goal:** Add `content_hash` and `is_duplicate` fields to existing File model.

**Tasks:**
1. Open `backend/files/models.py`
2. Add to File model:
   ```python
   content_hash = models.CharField(max_length=64, db_index=True, blank=True, default='')
   is_duplicate = models.BooleanField(default=False)
   ```
3. Add indexes in Meta class:
   ```python
   indexes = [
       models.Index(fields=['original_filename']),
       models.Index(fields=['file_type']),
       models.Index(fields=['size']),
       models.Index(fields=['uploaded_at']),
       models.Index(fields=['content_hash']),
   ]
   ```

**Verify:**
```bash
python manage.py makemigrations
python manage.py migrate
python manage.py shell -c "from files.models import File; print(File._meta.get_fields())"
```

---

### Step 1.2: Create Hash Utility Function
**Goal:** Add helper to compute SHA-256 hash of uploaded files.

**Tasks:**
1. Create `backend/files/utils.py`:
   ```python
   import hashlib

   def compute_file_hash(file_obj, chunk_size=8192):
       sha256_hash = hashlib.sha256()
       file_obj.seek(0)
       for chunk in iter(lambda: file_obj.read(chunk_size), b''):
           sha256_hash.update(chunk)
       file_obj.seek(0)
       return sha256_hash.hexdigest()
   ```

**Verify:**
```bash
python manage.py shell -c "
from io import BytesIO
from files.utils import compute_file_hash
print(compute_file_hash(BytesIO(b'test')))
"
```

---

## Phase 2: Implement Deduplication

### Step 2.1: Update Upload Endpoint
**Goal:** Detect duplicates on upload and share file storage.

**Tasks:**
1. Open `backend/files/views.py`
2. Update `FileViewSet.create()`:
   - Compute hash of uploaded file
   - Check if file with same hash exists
   - If duplicate: reuse existing file path, set `is_duplicate=True`
   - If new: save file normally, set `is_duplicate=False`

**Verify:**
```bash
# Upload file A
curl -X POST -F "file=@testfile.txt" http://localhost:8000/api/files/

# Upload same file again - should return is_duplicate: true
curl -X POST -F "file=@testfile.txt" http://localhost:8000/api/files/

# Check only one physical file exists
ls -la backend/media/uploads/
```

---

### Step 2.2: Update Delete Endpoint
**Goal:** Delete physical file only when last reference is removed.

**Tasks:**
1. In `FileViewSet`, override `destroy()`:
   ```python
   def destroy(self, request, *args, **kwargs):
       instance = self.get_object()
       # Step 1: Capture file_path and content_hash BEFORE deletion
       file_path = instance.file.name
       content_hash = instance.content_hash
       
       # Step 2: Delete the File row from database
       instance.delete()
       
       # Step 3: Check for remaining files with same hash
       remaining = File.objects.filter(content_hash=content_hash).exists()
       
       # Step 4: Delete physical file only if no remaining references
       if not remaining and file_path:
           from django.core.files.storage import default_storage
           if default_storage.exists(file_path):
               default_storage.delete(file_path)
       
       return Response(status=status.HTTP_204_NO_CONTENT)
   ```

> [!NOTE]
> The file path must be captured before deleting the database row. Physical deletion depends only on the absence of remaining rows with the same content_hash.

**Verify:**
```bash
# Upload same file twice, note both IDs
# Delete first file - physical file should remain
# Delete second file - physical file should be deleted
```

---

### Step 2.3: Update Serializer
**Goal:** Include `is_duplicate` in API responses.

**Tasks:**
1. Open `backend/files/serializers.py`
2. Add `is_duplicate` to fields list

**Verify:**
```bash
curl http://localhost:8000/api/files/
# Response should include "is_duplicate" field
```

---

## Phase 3: Storage Statistics

### Step 3.1: Create Stats Endpoint
**Goal:** Add `/api/storage-stats/` endpoint.

**Tasks:**
1. In `views.py`, add a new view or action:
   ```python
   @api_view(['GET'])
   def storage_stats(request):
       from django.db.models import Count, Sum
       total_files = File.objects.count()
       unique_files = File.objects.values('content_hash').distinct().count()
       # ... calculate savings
   ```
2. Register URL in `urls.py`

**Verify:**
```bash
curl http://localhost:8000/api/storage-stats/
```

---

## Phase 4: Search & Filtering

### Step 4.1: Add Search Parameter
**Goal:** Enable filename search via `?search=` query parameter.

**Tasks:**
1. In `FileViewSet.get_queryset()` or `list()`:
   ```python
   search = self.request.query_params.get('search')
   if search:
       queryset = queryset.filter(original_filename__icontains=search)
   ```

**Verify:**
```bash
curl "http://localhost:8000/api/files/?search=test"
```

---

### Step 4.2: Add Filter Parameters
**Goal:** Enable filtering by file_type, size, and date.

**Tasks:**
1. Add filtering logic for:
   - `file_type`: prefix match using `startswith`
   - `min_size`, `max_size`: range query on `size`
   - `uploaded_after`, `uploaded_before`: range query on `uploaded_at`

**Verify:**
```bash
curl "http://localhost:8000/api/files/?file_type=image"
curl "http://localhost:8000/api/files/?min_size=1000&max_size=50000"
curl "http://localhost:8000/api/files/?uploaded_after=2024-01-01"
```

---

## Phase 5: Frontend Updates

### Step 5.1: Update TypeScript Types
**Goal:** Add new fields to File interface.

**Tasks:**
1. Open `frontend/src/types/file.ts`
2. Add `is_duplicate: boolean` to interface
3. Add storage stats types

---

### Step 5.2: Add Search Component
**Goal:** Add search input to file list.

**Tasks:**
1. Create search input component
2. Update API call to include search parameter
3. Debounce input to avoid excessive requests

---

### Step 5.3: Add Filter Controls
**Goal:** Add filter UI for file type, size, and date.

**Tasks:**
1. Add dropdown for file type filter
2. Add number inputs for size range
3. Add date pickers for date range
4. Wire filters to API query parameters

---

### Step 5.4: Add Storage Stats Display
**Goal:** Show storage savings in UI.

**Tasks:**
1. Fetch `/api/storage-stats/`
2. Display total files, duplicates, and savings

---

## Phase 6: Docker Verification

### Step 6.1: Full Docker Test
**Goal:** Verify complete workflow in Docker.

**Tasks:**
```bash
docker-compose up --build
```

**Verify:**
1. Upload file → success
2. Upload duplicate → `is_duplicate: true`
3. Search files → correct results
4. Filter files → correct results
5. Delete file → proper cleanup
6. Storage stats → accurate numbers

---

## Manual Verification Checklist

- [ ] Upload new file → saved to disk
- [ ] Upload duplicate → shares storage, `is_duplicate=true`
- [ ] Search by filename → correct results
- [ ] Filter by file type → correct results
- [ ] Filter by size range → correct results
- [ ] Filter by date range → correct results
- [ ] Combined filters → AND behavior
- [ ] Delete non-last duplicate → file remains
- [ ] Delete last reference → file deleted
- [ ] Storage stats → accurate calculation
- [ ] Docker build → all features work

---

## Phase 7: Optimization & Scaling

### Step 7.1: Enable Pagination
**Goal:** Optimize large datasets fetch.

**Tasks:**
1. Update `backend/core/settings.py` to enable `PageNumberPagination`.
2. Update `frontend/src/services/fileService.ts` to handle paginated response.
3. Update `frontend/src/components/FileList.tsx` to handle `page` state and display controls.

**Verify:**
1. Upload > 20 files.
2. Check `GET /api/files/` returns `count`, `next`, `results` structure.
3. Verify Next/Prev buttons in UI.

### Step 7.2: Verify Indexes
**Goal:** Ensure database indexes exist for performance.

**Tasks:**
1. Verify `backend/files/models.py` Meta indexes.
