# Scholarship Project

This repository contains a full-stack scholarship application that supports:
- applicant registration and login
- scholarship request submission with multi-step forms and file uploads
- request tracking and status views for users
- admin review, approval, and request management

The app is implemented as:
- `NodeJs/` — Express backend API
- `react/` — React frontend application

## Project Structure

- `NodeJs/`
  - `app.js` — Express server entry point
  - `api/` — route controllers, middleware, validation, and models
  - `uploads/` — static folder for uploaded files
- `react/`
  - `src/` — React source code
  - `public/` — static public files
  - `build/` — production build output

## Prerequisites

- Node.js (recommended latest LTS)
- npm
- MongoDB instance or MongoDB Atlas URI

## Backend Setup (`NodeJs/`)

1. Open a terminal and navigate to `NodeJs/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in `NodeJs/` with your MongoDB connection string:
   ```env
   MONGO_URI=your_mongodb_connection_string
   ```
4. Start the server:
   ```bash
   npm start
   ```

The backend server runs on:

- `http://localhost:3001`

## Frontend Setup (`react/`)

1. Open a terminal and navigate to `react/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the React app:
   ```bash
   npm start
   ```

The React development server runs on:

- `http://localhost:3000`

## Notes

- The backend uses CORS to allow requests from `http://localhost:3000`
- API routes are mounted under:
  - `/request`
  - `/user`
  - `/admin`
- Uploaded files are served from `/uploads`

## Recommended Workflow

Run both backend and frontend together in separate terminal windows:

- Backend: `cd NodeJs && npm start`
- Frontend: `cd react && npm start`

## License

This project is provided as-is.
