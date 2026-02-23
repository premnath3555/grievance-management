# Student Grievance Redressal System

A production-ready, role-based platform for university student grievance submission, tracking, and resolution.

## Tech Stack

- **Frontend:** React (Vite), Tailwind CSS, Lucide React, React Router DOM, Axios
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose)
- **Auth:** JWT, Bcrypt.js
- **File handling:** Multer (evidence uploads)
- **Tools:** ESLint, Prettier, Git

## Project Structure

```
/client          → React Vite app (src/components, pages, context, hooks)
/server          → Express API (config, controllers, middleware, models, routes, uploads)
```

## Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)
- Git

## Setup

### 1. Clone and install

```bash
cd "FSD project"
npm run install:all
```

Or install client and server separately:

```bash
cd client && npm install && cd ..
cd server && npm install && cd ..
```

### 2. Environment

Create `server/.env`:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/grievance-redressal
JWT_SECRET=your-secret-key-change-in-production
NODE_ENV=development
```

### 3. Run

**Terminal 1 – API:**

```bash
npm run server
# or: cd server && node server.js
```

**Terminal 2 – Frontend:**

```bash
npm run client
# or: cd client && npm run dev
```

- API: http://localhost:5000  
- Client: http://localhost:5173  

## Roles

- **Student:** Submit grievances, track status, upload evidence
- **Admin / Faculty:** View all grievances, update status (Pending → Under Review → Resolved), add comments

## Seed users (for testing)

Run from project root: `cd server && npm run seed`

| Email | Password | Role |
|-------|----------|------|
| alice@university.edu | password123 | student |
| bob@university.edu | password123 | student |
| carol@university.edu | password123 | student |
| admin@university.edu | admin123 | admin |

## License

ISC
