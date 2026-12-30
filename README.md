# Notely

A responsive full-stack notes application for creating, organizing, searching, and managing personal notes.

**Built with:** React, Vite, Node.js, Express, MongoDB, Mongoose, JWT authentication

## Why I built it

I built Notely to practice the complete flow of a user-focused web application: registration, authentication, protected data, CRUD operations, search, categories, responsive UI, and deployment.

## Main features

- User registration and login
- Authenticated note creation, editing, deletion, and retrieval
- Search and category-based organization
- Responsive React interface
- MongoDB persistence with notes associated with the signed-in user
- Import of existing browser-stored notes when an account has no database notes
- Separate frontend and API deployment configuration
- Health-check endpoint for the backend

## Architecture

```text
frontend/  React and Vite user interface
notesapp/  Express API, authentication, and Mongoose models
MongoDB    Users and notes
```

The frontend communicates with the Express API through the configured API base URL. The backend uses JWT authentication and stores each user’s notes in MongoDB.

## Repository structure

```text
frontend/                React frontend and Vite configuration
notesapp/                Express API, models, auth, and server configuration
render.yaml              Backend deployment blueprint
netlify.toml             Frontend deployment configuration
```

## Run locally

### Requirements

- Node.js 20.19 or newer
- MongoDB Atlas or a local MongoDB instance
- npm

### Start the backend

```powershell
cd notesapp
npm install
```

Create `notesapp/.env`:

```text
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
```

Start the API:

```powershell
npm run server
```

The backend normally runs on `http://localhost:8080`.

### Start the frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the Vite URL shown in the terminal. Configure the frontend API base URL according to the Vite configuration before using a separately deployed backend.

## Deployment

The repository contains Render and Netlify configuration. The backend requires a private MongoDB connection string and JWT secret. The frontend requires a public API base URL pointing to the deployed backend.

The free Render plan may sleep after inactivity, so the first request after a pause can take longer.

## Security notes

- Never commit `.env` files or database credentials.
- Use a long random JWT secret in every deployed environment.
- Use a separate database for development and production.
- Do not use real private notes or personal data in a public demo.
- Review CORS settings before deployment.

## Future improvements

- Add automated authentication and API tests.
- Add note sharing with explicit permissions.
- Add pagination for large note collections.
- Add export formats beyond JSON.
- Add a public demo with isolated sample data.

## Links

- Repository: https://github.com/karan17788/NotesWebspp
- Profile: https://github.com/karan17788
