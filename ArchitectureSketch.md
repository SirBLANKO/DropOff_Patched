```mermaid
flowchart TD
    Browser["Student's Browser"]
    Server["FastAPI Server<br/>Routes and Sessions"]
    DB[("SQLite Database<br/>data/dropoff.db")]
    Disk[("Upload Folder<br/>data/uploads/")]
    Views["Jinja Templates"]

    Browser -->|"HTTP Request"| Server
    Server <-->|"Users and File Rows"| DB
    Server <-->|"Save / Read Files"| Disk
    Server -->|"Page Data"| Views
    Views -->|"HTML Response"| Browser
```

- **Uploading a file:** The browser submits a form to POST /upload. The route checks that a user is signed in, saves the file to `data/uploads/` and inserts a row in the `files` table with the user's id, the stored name and the original name. After the patch, the stored name is a random id picked by the server, so the uploaded filename can't choose the path on disk.

- **Downloading a file:** Before the patch, GET /download?name= joined the `name` value onto the uploads folder and returned whatever file that pointed to. After the patch, GET /download/{id} looks up the row by id and the signed-in user's id, builds the path from the stored name and checks that it is still inside `data/uploads/` before sending it under its original name.

- **Authentication and ownership:** Signing in stores the user's id in a signed session cookie. The home page lists only the rows in `files` that belong to the signed-in user. Other students' uploads, `data/private/grader.txt` and `data/dropoff.db` are also on disk but are never listed, and after the patch they can't be downloaded.

- **What is in `data/` after the first request:** On startup the app creates `dropoff.db` with the two demo users (maya and devon) and one file row, `uploads/lab1-maya.txt` (Maya's sample lab file) and `private/grader.txt` (the TA-only note).

- **Page rendering:** Routes pass database results to Jinja templates, which produce HTML for the browser.
