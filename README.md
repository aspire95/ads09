# Assignment 09 — MongoDB CRUD with Angular Frontend

**Subject:** Advanced Data Structures Lab (ADS Lab)  
**PRN:** 23510014  
**Tech Stack:** Node.js · Express.js · MongoDB (Atlas) · Angular 19 · Tailwind CSS

---

## 📌 Project Overview

This project demonstrates a full-stack **CRUD (Create, Read, Update, Delete)** application using:

- **MongoDB Atlas** as the NoSQL cloud database (via Mongoose ODM)
- **Express.js** as the REST API backend server
- **Angular 19** (Standalone Components) as the frontend framework
- **Tailwind CSS** for responsive UI styling

The application manages a **Student** collection with fields:
| Field    | Type   | Description               |
|----------|--------|---------------------------|
| `id`     | String | Auto-generated UUID (unique) |
| `prn`    | String | Student PRN (required)    |
| `name`   | String | Student name (required)   |
| `course` | String | Course enrolled in        |
| `email`  | String | Student email address     |

---

## 🗂️ Project Structure

```
Assignment09/
├── backend/
│   ├── index.js            # Express server + Mongoose models + REST API routes
│   ├── package.json        # Node.js dependencies
│   ├── .env                # Environment variables (MongoDB URI, PORT, PRN)
│   └── .env.example        # Sample environment variable template
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── app.component.ts      # Main Angular component (CRUD logic)
│   │   │   ├── app.component.html    # UI template
│   │   │   ├── app.component.css     # Component styles
│   │   │   ├── models/               # Student data model (TypeScript interface)
│   │   │   └── services/             # StudentService (HTTP calls to backend API)
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.css
│   ├── package.json                  # Angular dependencies
│   ├── angular.json
│   └── tailwind.config.js
│
└── TY_BTECH_CSE_2025-26_ADS_LAB_Assign_9.pdf   # Lab assignment PDF
```

---

## ⚙️ Prerequisites

Make sure the following are installed before running:

- [Node.js](https://nodejs.org/) v18+
- [npm](https://www.npmjs.com/) v9+
- [Angular CLI](https://angular.io/cli): `npm install -g @angular/cli`
- A **MongoDB Atlas** account (or local MongoDB instance)

---

## 🚀 Setup & Run Steps

### Step 1 — Clone the Repository

```bash
git clone https://github.com/aspire95/ads09.git
cd ads09
```

------

### Step 2 — Configure the Backend Environment

```bash
cd backend
cp .env.example .env
```

Edit the `.env` file and set your credentials:

```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/<your-prn>?retryWrites=true&w=majority
PRN=23510014
```

> **Note:** You can also use a local MongoDB instance:  
> `MONGODB_URI=mongodb://localhost:27017/23510014`

---

### Step 3 — Install Backend Dependencies & Start Server

```bash
# From the backend/ directory
npm install
npm run dev      # starts with nodemon (auto-reload)
# OR
npm start        # starts with node
```

The backend API will be available at: **`http://localhost:5000`**

---

### Step 4 — Install Frontend Dependencies & Start Angular App

Open a **new terminal window**:

```bash
cd frontend
npm install
npm start        # runs: ng serve
```

The Angular app will be available at: **`http://localhost:4200`**

---

## 🔌 API Endpoints (Backend)

| Method   | Endpoint              | Description              |
|----------|-----------------------|--------------------------|
| `POST`   | `/api/students`       | Create a new student     |
| `GET`    | `/api/students`       | Retrieve all students    |
| `PUT`    | `/api/students/:id`   | Update a student by ID   |
| `DELETE` | `/api/students/:id`   | Delete a student by ID   |

---

## 🗃️ MongoDB Schema (Mongoose)

The `Student` collection schema defined in `backend/index.js`:

```javascript
const StudentSchema = new mongoose.Schema({
    id:     { type: String, default: uuidv4, unique: true },
    prn:    { type: String, required: true },
    name:   { type: String, required: true },
    course: String,
    email:  String
});
```

### Mongoose Queries Used in the Project

| Operation  | Mongoose Query                                              | Description                        |
|------------|-------------------------------------------------------------|------------------------------------|
| **Create** | `new Student({...}).save()`                                 | Insert a new student document      |
| **Read**   | `Student.find()`                                            | Fetch all student documents        |
| **Update** | `Student.findOneAndUpdate({ id }, data, { new: true })`     | Find by custom `id` and update     |
| **Delete** | `Student.findOneAndDelete({ id })`                          | Find by custom `id` and delete     |

---

## 🌐 Technologies Used

| Layer     | Technology              | Version   |
|-----------|-------------------------|-----------|
| Database  | MongoDB Atlas (Mongoose) | ^9.3.1   |
| Backend   | Express.js               | ^5.2.1   |
| Runtime   | Node.js                  | v18+     |
| Frontend  | Angular                  | ^19.2.0  |
| Styling   | Tailwind CSS             | ^3.4.1   |
| Language  | TypeScript               | ~5.7.2   |
| Auth Util | uuid                     | ^13.0.0  |
| Env Config| dotenv                   | ^17.3.1  |

---

## 📝 Notes

- The database name defaults to the student's PRN (`23510014`)
- All student IDs are auto-generated using **UUID v4** to ensure uniqueness
- The Angular frontend uses **Standalone Components** (no NgModule)
- CORS is enabled on the backend to allow cross-origin requests from the Angular dev server
