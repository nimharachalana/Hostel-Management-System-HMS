# Hostel-Management-System-HMS

A comprehensive, full-stack **Hostel Management System** built using the PERN stack (**PostgreSQL, Express.js, React, Node.js**). This platform streamlines room allocations, fee tracking, student registration, and maintenance request handling.

## 🛠️ Tech Stack

| Category | Technology |
| :--- | :--- |
| **Language** | JavaScript / Node.js |
| **Frontend Runtime & Build** | React + Vite |
| **Styling & UI** | Tailwind CSS, Lucide React / React Icons |
| **Routing** | React Router |
| **Backend Framework** | Node.js, Express.js |
| **Database** | PostgreSQL |
| **Authentication** | JSON Web Tokens (JWT), bcrypt.js |
| **HTTP Client** | Axios |
| **Forms & Validation** | Formik + Yup |

---

## 📁 Project Structure

```text
Hostel-Management-System-HMS/
├── .github/                 # GitHub workflows / templates
├── backend/                 # Node.js & Express Backend
│   ├── src/
│   │   ├── config/          # Database connection setup
│   │   ├── controllers/     # Business logic functions
│   │   ├── middleware/      # Auth & error handling middleware
│   │   ├── routes/          # API endpoints
│   │   └── server.js        # Entry point
│   ├── .env                 # Backend environment variables
│   └── package.json
│
├── frontend/                # React Frontend (Vite)
│   ├── src/
│   │   ├── api/             # Axios API integration modules
│   │   ├── components/      # Reusable UI components
│   │   ├── context/         # Global state management (Auth, Rooms, Fees)
│   │   ├── hooks/           # Custom React hooks
│   │   ├── layouts/         # Page layout wrappers
│   │   ├── pages/           # Route view pages (Dashboard, Rooms, Fees, Complaints)
│   │   ├── utils/           # Helper functions
│   │   ├── App.jsx          # Root component
│   │   ├── index.css        # Global Tailwind styles
│   │   └── main.jsx         # Entry point with context providers
│   ├── index.html
│   └── package.json
│
├── .gitignore
└── README.md
```
---

### 🔐 Authentication Flow (JWT)

* Authentication is handled via a secure access token / refresh token pattern:

* Access Tokens: Short-lived tokens attached to outgoing Axios requests to authorize access to protected backend endpoints.

* Refresh Tokens: Long-lived tokens used to silently request new access tokens when they expire, maintaining uninterrupted user sessions.

* AuthContext: Centralizes authentication states globally across the React application, automatically redirecting expired or unauthorized sessions to the login gateway.

## ⚙️ Getting Started & Local Setup

# Prerequisites
* Node.js (LTS recommended)
* PostgreSQL installed and running locally or via a cloud instance (e.g., Supabase, Neon)

### 1. Clone the Repository
```bash
# Clone the repository
git clone [https://github.com/nimharachalana/Hostel-Management-System-HMS.git](https://github.com/nimharachalana/Hostel-Management-System-HMS.git)
cd hostel-management-system

```

### 2. Backend Setup
```bash
# Install dependencies
cd backend
npm install
```

### 3. Frontend Setup
```bash
# Install dependencies
cd frontend
npm install
npm run dev
```

### Environment Variables

Create a .env file in the backend project root to configure backend API endpoints, database connection URLs, and JWT-related config.

> ⚠️ Note: Actual required variables depend on backend configuration and are not included in this repository for security reasons.
Available Scripts


### 🔒 License & Usage
---
This is proprietary software developed by the project team for the Hostel Management System. All source code, assets, and business logic are private property. Unauthorized copying, distribution, or reuse of this codebase, in whole or in part, is strictly prohibited without explicit written permission from the owners.

### 👥 Team
---
Developed and maintained by Pixel Pirates

> # Important
> All group members must read the contribution guidelines.
> Don't forget to hit the ⭐ if you like this repo.
