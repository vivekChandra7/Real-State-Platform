# Real Estate Platform

A full-stack web application for browsing, listing, and managing real estate properties, featuring real-time messaging, inquiry management, and role-based access control for buyers, sellers, and administrators.

Built with React, Vite, Express, Node.js, MongoDB, and Socket.io.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Roles and Capabilities](#roles-and-capabilities)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Security](#security)
- [Available Scripts](#available-scripts)

---

## Overview

The Real Estate Platform connects property buyers, sellers, and administrators through a single modern interface. Buyers can discover verified listings and communicate with sellers in real time, sellers can manage their property portfolio and incoming inquiries, and administrators oversee platform health, user management, and seller approvals.

---

## Features

- **Property Search and Filtering** — Browse listings with filters and real-time status updates (Available / Sold).
- **Real-Time Messaging** — Direct live chat between buyers and sellers powered by Socket.io.
- **Role-Based Authentication** — Dedicated flows and permissions for Buyers, Sellers, and Admins.
- **Property Management** — Sellers can create, edit, delete, and update the status of their listings.
- **Wishlist and Inquiries** — Buyers can save favourite properties and submit inquiries to property owners.
- **Media Uploads** — Image hosting and delivery through Cloudinary.
- **Admin Dashboard** — Platform monitoring, seller approvals, user management, and contact submissions.

---

## Technology Stack

### Frontend (`/frontend`)

| Area | Technology |
|---|---|
| Framework | React 19 + Vite 8 |
| Routing | React Router DOM 7 |
| Styling | TailwindCSS 4 + Vanilla CSS |
| Icons | React Icons |
| State & Auth | React Context + localStorage / sessionStorage |
| HTTP Client | Axios |
| Dev Server | http://localhost:5173 |

### Backend (`/backend`)

| Area | Technology |
|---|---|
| Runtime & Server | Node.js (ES Modules) + Express 5 |
| Database & ODM | MongoDB + Mongoose 9 |
| Real-Time | Socket.io 4 |
| Uploads & Media | Multer + Cloudinary |
| Auth & Security | JWT (jsonwebtoken), bcryptjs, CORS |
| Dev Tooling | Nodemon |
| Dev Server | http://localhost:5000 |

---

## Roles and Capabilities

- **Buyer** — Browse available properties, save items to a wishlist, send property inquiries, and chat live with sellers.
- **Seller** — Create, edit, and delete listings, update listing status (Available / Sold), view incoming inquiries, and manage their profile and dashboard.
- **Admin** — Monitor system health, review and approve seller registrations, manage platform users, inspect listings, and view contact submissions.

---

## Project Structure

```text
Real-Estate-Platoform/
├── README.md                   # Project documentation
├── AGENTS.md                   # Workspace context and contributor/agent instructions
│
├── backend/                    # Express backend service
│   ├── config/
│   │   ├── db.js               # MongoDB connection
│   │   └── cloudinary.js       # Cloudinary configuration
│   ├── controllers/            # Request handlers
│   │   ├── auth.controller.js
│   │   ├── user.controller.js
│   │   ├── property.controller.js
│   │   ├── inquiry.controller.js
│   │   ├── wishlist.controller.js
│   │   ├── contact.controller.js
│   │   └── admin.controller.js
│   ├── middlewares/
│   │   ├── auth.middleware.js   # Authentication & role checks
│   │   └── upload.middleware.js # Multer upload handling
│   ├── models/                 # Mongoose schemas
│   │   ├── user.model.js
│   │   ├── property.model.js
│   │   ├── inquiry.model.js
│   │   ├── chat.model.js
│   │   ├── wishlist.model.js
│   │   └── contact.model.js
│   ├── routes/                 # Express routers
│   │   ├── auth.routes.js
│   │   ├── user.routes.js
│   │   ├── property.routes.js
│   │   ├── inquiry.routes.js
│   │   ├── wishlist.routes.js
│   │   ├── contact.routes.js
│   │   ├── chat.routes.js
│   │   └── admin.routes.js
│   ├── utils/
│   │   ├── sendEmail.js
│   │   └── uploadToCloudinary.js
│   ├── server.js               # Entry point, Socket.io setup, middleware mounting
│   ├── package.json
│   └── .env                    # Environment variables (not committed)
│
└── frontend/                   # React + Vite frontend
    ├── src/
    │   ├── assets/             # Global images and style definitions (dummyStyles.js)
    │   ├── components/         # Reusable UI components
    │   │   └── common/         # Shared components (Navbar, Logo, ...)
    │   ├── context/
    │   │   └── AuthContext.jsx # Authentication state provider
    │   ├── pages/             # Page components organized by role
    │   │   └── shared/         # Pages shared across roles (LandingPage, ...)
    │   ├── config.js           # API base URL and configuration constants
    │   ├── App.jsx             # Application route definitions
    │   ├── main.jsx            # App entry point (BrowserRouter + AuthProvider)
    │   └── index.css           # Global styles and Tailwind imports
    ├── package.json
    └── vite.config.js          # Vite configuration
```

> Note: `pages/` and `components/` are organized by role (shared, buyer, seller, admin) and grow as features are added.

---

## API Reference

All routes are mounted under the `/api` prefix.

| Prefix | Router | Responsibilities |
|---|---|---|
| `/api/auth` | `auth.routes.js` | Registration, login, logout, verification |
| `/api/user` | `user.routes.js` | User profile details and updates |
| `/api/property` | `property.routes.js` | Property CRUD, filtering, status updates |
| `/api/inquiry` | `inquiry.routes.js` | Submit and view property inquiries |
| `/api/wishlist` | `wishlist.routes.js` | Add/remove properties from the wishlist |
| `/api/contact` | `contact.routes.js` | Contact form submissions |
| `/api/chat` | `chat.routes.js` | Chat history and messaging |
| `/api/admin` | `admin.routes.js` | Analytics, user management, listing controls |

---

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- A MongoDB instance (local or hosted, e.g. MongoDB Atlas)
- A Cloudinary account for media uploads

### 1. Clone the repository

```bash
git clone <repository-url>
cd Real-Estate-Platoform
```

### 2. Configure and run the backend

```bash
cd backend
npm install
# Create a .env file (see Environment Variables below)
npm run dev
```

The backend runs at http://localhost:5000.

### 3. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

The application runs at http://localhost:5173.

---

## Environment Variables

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

On the frontend, the API base URL is configured in `frontend/src/config.js`. Update it when deploying to point at your hosted backend.

> **Important:** The `.env` file holds secrets and must never be committed. It is already listed in `.gitignore`. The template above uses placeholder values only — replace them with your own credentials locally and in your deployment environment.

---

## Security

Security practices applied in this project and recommended for deployment:

- **Secrets management** — All credentials (database URI, JWT secret, Cloudinary keys) are loaded from environment variables and kept out of version control via `.gitignore`. Never hard-code secrets or commit `.env` files.
- **Password hashing** — User passwords are hashed with `bcryptjs` before storage; plaintext passwords are never persisted.
- **Authentication** — Stateless authentication uses JSON Web Tokens (`jsonwebtoken`). Use a long, random, unique `JWT_SECRET` and rotate it if it is ever exposed.
- **Authorization** — Role-based access control (Buyer / Seller / Admin) is enforced in middleware to protect restricted routes.
- **CORS** — Cross-origin requests are restricted via CORS middleware; limit the allowed origins to trusted domains in production.
- **File uploads** — Uploads are handled through Multer and stored on Cloudinary rather than the application server; validate file type and size for untrusted input.
- **Transport security** — Serve the application over HTTPS in production and store JWTs securely on the client.

If you discover a security vulnerability, please report it privately to the maintainers rather than opening a public issue.

---

## Available Scripts

### Backend (`/backend`)

| Command | Description |
|---|---|
| `npm run dev` | Start the server in development mode with Nodemon |
| `npm start` | Start the server in production mode |

### Frontend (`/frontend`)

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
