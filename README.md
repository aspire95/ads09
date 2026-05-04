# 📦 Assignment 09 — NoSQL Cloud CRUD Application

> **Advanced Database Systems Lab | Semester VI**
> A full-stack Student Record Management System built with **Apache Cassandra / Astra DB** (backend) and **Angular 17** (frontend), demonstrating NoSQL CRUD operations in the cloud.

---

## 🗂️ Project Structure

```
Assignment091/
├── backend/                  # Node.js + Express API (Cassandra / Astra DB)
│   ├── index.js              # Main server file with all API routes & DB logic
│   ├── check_db.js           # Utility script to verify DB connection
│   ├── .env.example          # Environment variable template
│   ├── package.json          # Node.js dependencies
│   └── node_modules/         # Installed packages (not committed)
│
└── frontend/                 # Angular 17 Single Page Application
    ├── src/
    │   ├── app/
    │   │   ├── app.component.ts        # Root component logic (CRUD operations)
    │   │   ├── app.component.html      # UI template (form + student list)
    │   │   ├── app.component.css       # Component styles
    │   │   ├── models/                 # Student data model/interface
    │   │   └── services/               # StudentService (HTTP calls to backend)
    │   ├── styles.css                  # Global styles
    │   └── index.html                  # App entry point
    ├── angular.json
    ├── tailwind.config.js
    └── package.json
```

---

## 🚀 What This Project Does

This project is a **Student Record Management System** that performs full **CRUD operations** (Create, Read, Update, Delete) using:

| Layer     | Technology                        |
|-----------|-----------------------------------|
| Frontend  | Angular 17 (Standalone Components) |
| Backend   | Node.js + Express.js              |
| Database  | Apache Cassandra / DataStax Astra DB (Cloud NoSQL) |
| Styling   | Tailwind CSS                      |

### Features:
- ✅ **Add** new student records (PRN, Name, Course, Email)
- ✅ **View** all records fetched live from Cassandra
- ✅ **Edit** existing student details inline
- ✅ **Delete** student records with confirmation
- ✅ Connects to **Astra DB (cloud)** or **local Cassandra** automatically
- ✅ Auto-creates the keyspace and table on first run

---

## ⚙️ Prerequisites

Make sure the following are installed before running the project:

- [Node.js](https://nodejs.org/) (v18 or above)
- [npm](https://www.npmjs.com/)
- [Angular CLI](https://angular.io/cli) → `npm install -g @angular/cli`
- **One of the following databases:**
  - **Option A:** Local Apache Cassandra running on `127.0.0.1:9042`
  - **Option B:** A free [DataStax Astra DB](https://astra.datastax.com/) cloud account

---

## 🛠️ Setup & Run Instructions

### Step 1 — Clone the Repository

```bash
git clone https://github.com/aspire95/ads09.git
cd ads09
```

---

### Step 2 — Backend Setup

```bash
cd backend
npm install
```

#### Configure Environment Variables

Copy the example file and fill in your credentials:

```bash
copy .env.example .env
```

Edit `.env` with your values:

```env
PORT=5000
PRN=23510014

# --- Option A: Local Cassandra ---
# Leave ASTRA_DB_SECURE_BUNDLE_PATH empty to use local Cassandra
CASSANDRA_CONTACT_POINT=127.0.0.1
CASSANDRA_DATACENTER=datacenter1

# --- Option B: Astra DB Cloud ---
# Fill these in if using Astra DB
ASTRA_DB_SECURE_BUNDLE_PATH=C:/path/to/secure-connect-bundle.zip
ASTRA_DB_CLIENT_ID=your_client_id
ASTRA_DB_CLIENT_SECRET=your_client_secret
ASTRA_DB_KEYSPACE=your_keyspace_name
```

#### Start the Backend Server

```bash
npm start
```

> The backend will run at **http://localhost:5000**
> On first run, it will auto-create the keyspace `ks_23510014` and the `students` table.

---

### Step 3 — Frontend Setup

Open a **new terminal window**:

```bash
cd frontend
npm install
ng serve
```

> The frontend will run at **http://localhost:4200**

Open your browser and navigate to `http://localhost:4200` to use the application.

---

## 🔌 API Endpoints

| Method | Endpoint             | Description             |
|--------|----------------------|-------------------------|
| GET    | `/api/students`      | Fetch all students      |
| POST   | `/api/students`      | Add a new student       |
| PUT    | `/api/students/:id`  | Update a student by ID  |
| DELETE | `/api/students/:id`  | Delete a student by ID  |

---

## 🗄️ Database Queries (CQL — Cassandra Query Language)

All queries used in this project:

### 1. Create Keyspace
```cql
CREATE KEYSPACE IF NOT EXISTS ks_23510014
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': '1'};
```

### 2. Create Table
```cql
CREATE TABLE IF NOT EXISTS students (
    id    uuid PRIMARY KEY,
    prn   text,
    name  text,
    course text,
    email text
);
```

### 3. INSERT — Add a new student record
```cql
INSERT INTO students (id, prn, name, course, email)
VALUES (?, ?, ?, ?, ?);
```

### 4. SELECT — Fetch all student records
```cql
SELECT * FROM students;
```

### 5. UPDATE — Modify an existing student's details
```cql
UPDATE students
SET prn = ?, name = ?, course = ?, email = ?
WHERE id = ?;
```

### 6. DELETE — Remove a student record
```cql
DELETE FROM students WHERE id = ?;
```

---

## 🧑‍💻 Tech Stack Summary

| Component        | Technology / Library        |
|------------------|-----------------------------|
| Frontend         | Angular 17 (Standalone API) |
| HTTP Client      | Angular `HttpClient`        |
| CSS Framework    | Tailwind CSS                |
| Backend Runtime  | Node.js                     |
| Web Framework    | Express.js v5               |
| NoSQL Database   | Apache Cassandra / Astra DB |
| DB Driver        | `cassandra-driver` v4.8     |
| Env Management   | `dotenv`                    |
| Dev Server       | `nodemon`                   |

---

## 📝 Notes

- The backend **auto-creates** the keyspace and table if they do not exist.
- If using **local Cassandra**, ensure the Cassandra service is running before starting the backend.
- If using **Astra DB**, download the Secure Connect Bundle from your Astra DB dashboard and provide its path in the `.env` file.
- The `node_modules` folder is excluded from the repository via `.gitignore`.

---

## 👤 Author

**Mayur Bambale** | PRN: 23510014
Walchand College of Engineering, Sangli
Advanced Database Systems Lab — Assignment 09
