# Student Management System (Frontend)

A modern **Student Management** web application built with **Vue.js**, integrated with a custom **Go RESTful API** (`https://github.com/Livazze/RESTFUL-API`). It provides a clean, modular interface for managing student records with full CRUD functionality.

## Backend Repository
- **Go RESTful API:** [Livazze/RESTFUL-API](https://github.com/Livazze/RESTFUL-API)

## Features
- **Student Management (CRUD):** Create new student entries, update existing records, view details, and delete records.
- **Centralized State Management:** Managed cleanly using Pinia (`studentStore.js`).
- **Client-Side Routing:** Seamless navigation across views (`Home`, `About Us`, `Students`) via Vue Router.
- **Deployment-Ready Configuration:** Includes `Dockerfile` and `nginx.conf` for containerized and production-ready setups.

## Tech Stack
- **Frontend:** Vue.js, Vite, Pinia, Vue Router, JavaScript
- **Backend Integration:** Go (RESTful API)
- **DevOps & Deployment:** Docker, Nginx, Environment Configurations (`.env`)

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Livazze/Frontend-in-Vue.js.git](https://github.com/Livazze/Frontend-in-Vue.js.git)
   cd Frontend-in-Vue.js

 * Install dependencies:
   npm install

 * Configure environment variables:
   Set your backend API base URL inside .env or .env.development.
 * Run the development server:
   npm run dev

 * Build for production:
   npm run build
