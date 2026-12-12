# DropOff: Path Traversal in File Download and Upload

**Location:** `download()` and `upload()` in `app.py`

## Problem

The download route built a file path by joining the `name` query parameter directly to the uploads directory. The upload route used the browser-provided filename as the destination on disk. Neither route verified that the final path stayed inside `data/uploads/`.

Download also did not require authentication or verify which user owned a file.

## Impact

- Anyone could read server files, including the TA-only `data/private/grader.txt`, the SQLite database, and application source code.
- Signed-out visitors could download another student's submission.
- A signed-in student could overwrite files outside the uploads folder or replace another student's submission.

**Live demo:** https://dropoff-patched-v9bh.onrender.com

## Reproduction

The original application was run locally at `http://localhost:3000` while signed out:

1. `/download?name=lab1-maya.txt` downloaded Maya's lab file.
2. `/download?name=..%2Fprivate%2Fgrader.txt` downloaded the TA-only grader file.
3. `/download?name=..%2Fdropoff.db` downloaded the database.

The grader file contained: `TA only. Makeup window for Lab 2 is Thursday 6pm. Release code DROP-5521.` The database began with `SQLite format 3`, confirming that it was a real database copy.

A signed-in student named Devon also uploaded files named `../private/grader.txt` and `lab1-maya.txt`. Both uploads replaced existing files, and those files were left containing `overwritten by devon`.

## Before the Patch

The download route trusted the URL for the full path:

```python
@app.get("/download")
def download(name: str):
    path = os.path.join(str(UPLOADS), name)
    if not os.path.isfile(path):
        return HTMLResponse("That file is not in the drop.", status_code=404)
    return FileResponse(path, filename=os.path.basename(name))
```

For example, `/download?name=../private/grader.txt` produced:

```text
data/uploads/../private/grader.txt -> data/private/grader.txt
```

The upload route also trusted the browser:

```python
@app.post("/upload")
async def upload(request: Request, file: UploadFile = File(...)):
    user = current_user(request)
    if not user:
        return RedirectResponse("/login", status_code=303)
    original = file.filename or "upload.bin"
    stored = original
    dest = UPLOADS / stored
    dest.parent.mkdir(parents=True, exist_ok=True)
    dest.write_bytes(await file.read())
```

Here, `../` or an absolute filename could move a write outside the uploads folder.

## Fix

Downloads now use a numeric file ID. The route requires authentication, checks the `files` table for a matching owner, and confirms that the resolved path is inside `data/uploads/`:

```python
@app.get("/download/{file_id}")
def download(request: Request, file_id: int):
    user = current_user(request)
    if not user:
        return RedirectResponse("/login", status_code=303)

    with db() as conn:
        row = conn.execute(
            "SELECT * FROM files WHERE id = ? AND user_id = ?",
            (file_id, user["id"]),
        ).fetchone()

    if not row:
        return HTMLResponse("That file is not in your drop.", status_code=404)

    path = (UPLOADS / row["stored_name"]).resolve()
    if path.parent != UPLOADS.resolve() or not path.is_file():
        return HTMLResponse("That file is not in your drop.", status_code=404)

    return FileResponse(path, filename=row["original_name"])
```

Uploads now discard the browser-controlled path and save with a random server-generated name:

```python
@app.post("/upload")
async def upload(request: Request, file: UploadFile = File(...)):
    user = current_user(request)
    if not user:
        return RedirectResponse("/login", status_code=303)

    original = os.path.basename((file.filename or "").replace("\\", "/")) or "upload.bin"
    stored = uuid.uuid4().hex
    dest = UPLOADS / stored
    dest.write_bytes(await file.read())
```

The original filename is kept in the database, where it is used only as the download name.

`templates/home.html` also changed from `/download?name={{ f.stored_name }}` to `/download/{{ f.id }}`.

## Test Requests

Use cookies with the download and upload requests:

```bash
# Sign in as Devon
curl -c cookies.txt -d "username=devon&password=campus123" http://localhost:3000/login

# These traversal requests should return 404
curl http://localhost:3000/download?name=lab1-maya.txt
curl http://localhost:3000/download?name=..%2Fprivate%2Fgrader.txt
curl http://localhost:3000/download?name=..%2Fdropoff.db

# Devon should not be able to download Maya's file
curl -b cookies.txt http://localhost:3000/download/1

# Upload names containing paths should not overwrite other files
curl -b cookies.txt -F "file=@junk.txt;filename=../private/grader.txt" http://localhost:3000/upload
curl -b cookies.txt -F "file=@junk.txt;filename=lab1-maya.txt" http://localhost:3000/upload
```

## Verification

Both versions were run in Docker and tested locally and on the hosted demo.

After the patch:

- Traversal requests to the grader file and database returned 404.
- Requests for Maya's file while signed out returned 404.
- Signed-out `/download/{id}` requests redirected to the login page.
- Devon could not download Maya's file by ID.
- Devon's traversal upload stayed in his own drop, and the TA file remained unchanged.
- Devon's upload named `lab1-maya.txt` did not replace Maya's submission.
- Maya could still upload, list, and download files under their original names.
- Wrong passwords were rejected and `/health` returned `{"ok": true}`.

All twelve patched tests passed. The vulnerability is fixed, and normal file uploads and downloads continue to work.
