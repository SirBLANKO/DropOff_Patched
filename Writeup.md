# DropOff: Path traversal in file download and upload

**Location:** The `download()` and `upload()` functions in `app.py`.

**Problem:** The download route takes a filename from the URL (`name`) and joins it directly onto the uploads folder path. The upload route uses the filename sent by the browser as the path on disk. Neither route checks that the final path stays inside `data/uploads/`. The download route also does not require a login or check who owns the file.

**Impact:**
- A visitor who is not signed in can read any file the server can read, including:
  - the TA-only `data/private/grader.txt`, which contains the Lab 2 release code
  - the SQLite database with every username and password hash
  - the app's source code
- Anyone can download another student's submission by its filename.
- A signed-in student can overwrite files outside the drop folder or replace another student's submission.

**Live Demo:** ADD_YOUR_HOSTED_URL_HERE

## Steps to reproduce:

1. Run the original, unpatched application locally and open http://localhost:3000.
2. Do not sign in.
3. Visit `http://localhost:3000/download?name=lab1-maya.txt` and observe that Maya's lab file downloads even though no one is signed in.
4. Visit `http://localhost:3000/download?name=..%2Fprivate%2Fgrader.txt` and observe that the TA-only file downloads.
5. Visit `http://localhost:3000/download?name=..%2Fdropoff.db` and observe that the whole database downloads.

**Expected behavior:** The app only lets a signed-in student download files they uploaded, and nothing outside `data/uploads/` can ever be downloaded.

**Observed behavior before the patch:**

![Before patch screenshot 1](before-1.png)

![Before patch screenshot 2](before-2.png)

![Before patch screenshot 3](before-3.png)

Before the patch, all three download requests returned a file with `200 OK` and no login. The grader file contained the text "TA only. Makeup window for Lab 2 is Thursday 6pm. Release code DROP-5521." The downloaded `stolen.db` starts with `SQLite format 3`, which shows it is the real database. Signed in as Devon, uploading a file named `../private/grader.txt` replaced the TA file, and uploading `lab1-maya.txt` replaced Maya's submission. Both files now read "overwritten by devon".

**Cause:** User input becomes part of a file path before the path is checked. `../` moves up out of the uploads folder. If `name` is an absolute path, `os.path.join` ignores the uploads folder entirely. Since the route never looks at the `files` table, it also has no idea who owns a file.

## Code Examples

### Vulnerable Code (Before Patch)
```python
@app.post("/upload")
async def upload(request: Request, file: UploadFile = File(...)):
    user = current_user(request)
    if not user:
        return RedirectResponse("/login", status_code=303)
    original = file.filename or "upload.bin"
    stored = original                      # Unsafe: the browser picks the path on disk
    dest = UPLOADS / stored
    dest.parent.mkdir(parents=True, exist_ok=True)
    dest.write_bytes(await file.read())
    ...


@app.get("/download")
def download(name: str):                   # Unsafe: no login check, no owner check
    path = os.path.join(str(UPLOADS), name)  # Unsafe: name can contain ../ or be absolute
    if not os.path.isfile(path):
        return HTMLResponse("That file is not in the drop.", status_code=404)
    return FileResponse(path, filename=os.path.basename(name))
```

In this vulnerable version, the `name` query parameter goes straight into the path. An attacker can request `?name=../private/grader.txt`, and the path becomes:

```
data/uploads/../private/grader.txt  ->  data/private/grader.txt
```

The `../` climbs out of the uploads folder, so the server sends the TA-only file.

### Patched Code (After Fix)
```python
@app.post("/upload")
async def upload(request: Request, file: UploadFile = File(...)):
    user = current_user(request)
    if not user:
        return RedirectResponse("/login", status_code=303)
    # Keep only the last part of the name the browser sent (drops any "../" or folders).
    original = os.path.basename((file.filename or "").replace("\\", "/")) or "upload.bin"
    # Save under a random name the server picks, so the user never chooses the path on disk.
    stored = uuid.uuid4().hex
    dest = UPLOADS / stored
    dest.write_bytes(await file.read())
    ...


@app.get("/download/{file_id}")
def download(request: Request, file_id: int):
    user = current_user(request)
    if not user:
        return RedirectResponse("/login", status_code=303)
    # Look the file up by id AND owner, so you can only get your own files.
    with db() as conn:
        row = conn.execute(
            "SELECT * FROM files WHERE id = ? AND user_id = ?", (file_id, user["id"])
        ).fetchone()
    if not row:
        return HTMLResponse("That file is not in your drop.", status_code=404)
    # Double check the final path is still inside the uploads folder.
    path = (UPLOADS / row["stored_name"]).resolve()
    if path.parent != UPLOADS.resolve() or not path.is_file():
        return HTMLResponse("That file is not in your drop.", status_code=404)
    return FileResponse(path, filename=row["original_name"])
```

The patched download route no longer accepts a path at all. It takes a numeric file id, requires a signed-in user, and only finds the row if it belongs to that user. The path comes from the database, not the URL, and is checked to make sure it is still inside `data/uploads/`. Even if an attacker requests `?name=../private/grader.txt`, that route no longer exists, and `/download/{id}` only accepts a number.

The patched upload route saves every file under a random name chosen by the server (`uuid4`). The student's original filename is still saved in the database and used as the download name, so students keep their filename, but it can never pick where the file goes on disk.

**Fix:**
- **`download()`:** replaced the `name` path parameter with a file id. Added a login check, an owner check against the `files` table, and a check that the resolved path is inside the uploads folder.
- **`upload()`:** replaced the browser-supplied filename on disk with a random server-generated name.
- **`templates/home.html`:** the download link changed from `/download?name={{ f.stored_name }}` to `/download/{{ f.id }}`.

**Observed behavior after the patch:**

![After patch screenshot 1](after-1.png)

![After patch screenshot 2](after-2.png)

![After patch screenshot 3](after-3.png)

![After patch screenshot 4](after-4.png)

After the patch, the traversal requests return 404 Not Found in both the browser and curl. Downloading a file without signing in redirects to the sign-in page, and Devon gets "That file is not in your drop." when he asks for Maya's file. Devon's malicious uploads are saved as his own files, while `grader.txt` and Maya's `lab1-maya.txt` keep their original contents. Maya can still upload a file and see it in her list under its original name. The download links now use the file id (`/download/4`).

## Exact test requests

The following test requests are documented for reproducibility. Upload tests use `curl` because browsers strip folder names from uploaded files.

**Sign in as Devon (saves a session cookie for the curl tests):**
```
curl -c cookies.txt -d "username=devon&password=campus123" http://localhost:3000/login
```

**Download another student's file while not signed in (expected after patch: 404):**
```
http://localhost:3000/download?name=lab1-maya.txt
```

**Download the TA file with traversal (expected after patch: 404):**
```
http://localhost:3000/download?name=..%2Fprivate%2Fgrader.txt
```

**Download the database with traversal (expected after patch: 404):**
```
http://localhost:3000/download?name=..%2Fdropoff.db
```

**Download Maya's file by id as Devon (expected after patch: "That file is not in your drop."):**
```
curl -b cookies.txt http://localhost:3000/download/1
```

**Upload traversal to overwrite the TA file (expected after patch: grader.txt unchanged):**
```
curl -b cookies.txt -F "file=@junk.txt;filename=../private/grader.txt" http://localhost:3000/upload
```

**Upload with the same name as Maya's file (expected after patch: Maya's file unchanged):**
```
curl -b cookies.txt -F "file=@junk.txt;filename=lab1-maya.txt" http://localhost:3000/upload
```

## Hosted testing

ADD_NOTES_FROM_TESTING_THE_HOSTED_SITE_HERE

## Normal functionality checks:

| Test | Actual result |
|---|---|
| Not signed in, download Maya's file by name | 404 Not Found. |
| Not signed in, traversal to `grader.txt` | 404 Not Found. |
| Not signed in, traversal to `dropoff.db` | 404 Not Found. |
| Not signed in, `/download/1` | Redirected to the sign-in page. |
| Devon downloads Maya's file by id | "That file is not in your drop." |
| Devon uploads `../private/grader.txt` | Saved to Devon's drop as `grader.txt`; the TA file is unchanged. |
| Devon uploads `lab1-maya.txt` | Saved as a separate file in Devon's drop; Maya's file is unchanged. |
| Maya downloads the sample `lab1-maya.txt` | Downloaded with the correct name and contents. |
| Maya uploads and downloads `Lab 2 & notes #1.pdf` | Listed and downloaded with the original name and contents. |
| Devon's file list | Shows only Devon's uploads. |
| Sign in with a wrong password | Rejected with an error message. |
| `/health` | Returned `{"ok": true}`. |

## Summary

The path traversal vulnerability in DropOff's file download and upload has been patched. The fix stops treating user input as a file path: downloads are looked up by id and owner in the database, and uploads are saved under random server-chosen names.

**Key improvements:**
- The download route no longer builds a path from the URL
- Downloads require a signed-in user and only return that user's own files
- The resolved path is checked to make sure it stays inside `data/uploads/`
- Uploaded files get a random name on disk, so a filename can't overwrite other files
- Students still see and download files under their original names

**Other issues noticed (not patched):**
- The session secret falls back to a hard-coded value (`dropoff-dev-secret`) that is in the repo. It should be set with the `SECRET_KEY` environment variable when deployed.
- Passwords are hashed with plain SHA-256 and no salt.
- There is no limit on upload size.

**Verification status:**

The unpatched and patched versions were each run in Docker (`docker build` / `docker run`, ports 3000 and 3001) and tested with the requests above. All twelve checks performed on the patched local application matched their expected results. The attack requests that worked before the patch now fail, and the normal upload, download, and sign-in checks continue to pass, confirming that the patch doesn't break existing functionality.
