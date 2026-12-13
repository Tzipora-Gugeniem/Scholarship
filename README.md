# Scholarship Application System

A full-stack web application for managing scholarship requests.

- **Applicants** register, fill out a multi-step request form (personal, family, studies, and bank details), upload supporting documents, save drafts and come back later, submit, and track their request status.
- **Administrators** browse submitted requests, filter them on the server, view full details and documents, and approve, reject, or delete requests one at a time or in bulk.

## Tech Stack

| Layer    | Technologies |
|----------|--------------|
| Backend  | Node.js (ES modules), Express 5, MongoDB with Mongoose 9, JSON Web Tokens (`jsonwebtoken`), bcrypt, Joi, Multer, Axios, cookie-parser, CORS, dotenv |
| Frontend | React 19 (Create React App), Redux Toolkit, React Router 7, Axios, MUI 7, Bootstrap 5, SweetAlert |

## Project Structure

```
NodeJs/                     Express REST API
  app.js                    Server entry point (port 3001)
  api/
    routes/                 Route definitions: user, request, admin
    controller/             Request handlers
    models/                 Mongoose schemas: user, request
    validation/             Joi schemas + Israeli ID check-digit validator
    middlewares.js          validate, auth, isAdmin, file upload, form-data parsing
react/                      React client (port 3000)
  public/                   Static assets
  src/Project/
    api/                    Axios API clients (shared instance with credentials)
    comp/                   Pages and components (form steps under comp/Form/)
    redux/                  Redux Toolkit store and slices (user, request)
    context/FileContext.js  Holds selected File objects (not serializable for Redux)
    hooks/                  useLoadRequest, useFilePreview
    Route/                  Routing and navigation bar
```

## Key Features

### Authentication
- Passwords are hashed with **bcrypt** before they are saved.
- On register and login, the server issues a **JWT** that expires after 24 hours. It is stored in an `httpOnly`, `sameSite: 'strict'` cookie, and the cookie is marked `secure` when `NODE_ENV=production`.
- The client sends the cookie automatically (`withCredentials: true`). `GET /user/me` restores the session after a page refresh.
- Users have a `role` of `student` (the default) or `admin`. Admin pages in the React app are wrapped in an `AdminRoute` guard.

### Validation (Joi)
- A generic `validate(schema)` middleware returns **all** validation errors at once (`abortEarly: false`).
- **Israeli ID numbers** are verified with the check-digit algorithm, on both registration and request submission.
- Request rules include a minimum age of 16, Israeli phone format (`0XXXXXXXXX`), adults ≤ total children (cross-field `Joi.ref`), and a minimum bank-account length.
- **Saving a draft skips validation**, so a partially completed form can be saved. **Final submission is fully validated.**

### File Uploads (Multer)
- Three documents per request: ID card (`idCardFile`), bank authorization (`authFile`), and study permit (`studyPermitFile`).
- Only **PDF, PNG, and JPEG** are accepted, with a **5 MB** limit per file.
- Files are stored on disk under `NodeJs/uploads/` with unique generated names. The folder is created automatically on startup.
- When a document is replaced, the old file is deleted from disk. When a request is deleted, singly or in bulk, its files are deleted too.
- Uploaded files are served statically at `/uploads/<filename>`.

### Drafts and Submission
- Each user has a single request document. It is created or updated atomically with `findOneAndUpdate` + `upsert`.
- Request status lifecycle: `draft` → `waiting` (submitted) → `allowed` / `rejected`.
- Once a request has been submitted, the user sees only its status and last-saved date.

### Admin Filtering
`GET /admin/getfiltered` builds a MongoDB query from optional query parameters:

| Parameter                   | Filters by |
|-----------------------------|------------|
| `status`                    | Request status (drafts are excluded when omitted) |
| `startDate`, `endDate`      | Last-saved date range |
| `idUser`                    | Applicant's ID number |
| `minTuition`, `maxTuition`  | Tuition range |
| `minUnder18`, `maxUnder18`  | Number of siblings under 18 (computed in the query with `$expr`) |

Sorting (by date, tuition, or siblings) is done on the client.

### Bank List from Government Open Data
`GET /request/banks` fetches the bank-branch dataset from **data.gov.il** and returns a dictionary of `"<code> - <bank name>"` → sorted list of branches. The bank-details form uses this list.

## API Reference

The base URL is `http://localhost:3001`. Middleware is listed in the order it runs.

### `/user`
| Method | Path        | Middleware | Description |
|--------|-------------|------------|-------------|
| GET    | `/user`          | —          | List all users |
| POST   | `/user/register` | `validate` | Register (body: `id_user`, `selfName`, `familyName`, `password`) and log in |
| POST   | `/user/login`    | —          | Log in (body: `id_user`, `password`) and set the auth cookie |
| POST   | `/user/logout`   | —          | Clear the auth cookie |
| GET    | `/user/me`       | (reads cookie) | Current logged-in user |

### `/request`
| Method | Path             | Middleware | Description |
|--------|------------------|------------|-------------|
| GET    | `/request/myReq` | `auth` | The current user's request (full data if draft, status only if submitted) |
| POST   | `/request/draft` | `auth`, upload, parse | Save as draft (no validation) |
| POST   | `/request/save`  | `auth`, upload, parse, `validate` | Submit (status becomes `waiting`) |
| GET    | `/request/banks` | — | Bank and branch list from data.gov.il |

`/request/draft` and `/request/save` expect `multipart/form-data`: the fields `self`, `family`, `skill`, and `bank` as JSON strings, plus the optional files `idCardFile`, `authFile`, `studyPermitFile`.

### `/admin`
| Method | Path                           | Middleware | Description |
|--------|--------------------------------|------------|-------------|
| GET    | `/admin/getfiltered`           | `auth`, `isAdmin` | Filtered list of requests (see the table above) |
| GET    | `/admin/getDetails/:id`        | `auth`, `isAdmin` | Full details of one request |
| PUT    | `/admin/updateStatus/:id/status` | `auth`, `isAdmin` | Body `{ status: "allowed" \| "rejected" }` |
| PUT    | `/admin/bulk-status`           | `auth`, `isAdmin` | Body `{ ids: [...], status }` |
| DELETE | `/admin/delete/:id`            | `auth`, `isAdmin` | Delete a request and its files |
| DELETE | `/admin/deleteAll`             | `auth`, `isAdmin` | Body `{ ids: [...] }`: bulk delete requests and their files |

## Getting Started

### Prerequisites
- Node.js (current LTS recommended) and npm
- A MongoDB instance (local or MongoDB Atlas)

### Backend (`NodeJs/`)
```bash
cd NodeJs
npm install
```
Create `NodeJs/.env`:
```env
MONGO_URI=your_mongodb_connection_string
SECRET=a_long_random_string_for_signing_jwts
# Optional: set to "production" to mark the auth cookie as secure (HTTPS only)
NODE_ENV=development
```
Start the server (runs with `nodemon`, which restarts automatically when files change):
```bash
npm start
```
The API runs at `http://localhost:3001`.

### Frontend (`react/`)
```bash
cd react
npm install
npm start
```
The app runs at `http://localhost:3000`.

Run the backend and the frontend in two separate terminals.

### Creating an Admin User
Every new user is registered as `student`. To make a user an administrator, update their role directly in MongoDB:
```js
db.users.updateOne({ id_user: "<ID number>" }, { $set: { role: "admin" } })
```
The user then needs to log out and log in again.

## Configuration Notes
- The ports are fixed in code: the backend uses `3001` (`NodeJs/app.js`), and the frontend uses the Create React App default `3000`.
- The CORS origin (`http://localhost:3000`) and the client's API base URL (`http://localhost:3001`, in `react/src/Project/api/api.js`) are also fixed in code. Change them there when deploying.

## Testing
There are no automated tests yet.

## License
This project is provided as-is.
