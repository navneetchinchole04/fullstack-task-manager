# Full Stack Task Manager

A simple and clean full stack Task Manager application built to demonstrate core frontend and backend development skills. The app allows users to create, view, update, and delete tasks with real-time interaction between client and server.

---

## 🚀 Features

- Add new tasks
- View all tasks
- Mark tasks as completed
- Delete tasks
- Loading and error handling
- Clean and responsive UI

---

## 🛠 Tech Stack

### Frontend
- React (Vite)
- Axios

### Backend
- Node.js
- Express

---

## 📂 Project Structure

task-manager/
├── backend/
│ ├── server.js
│ └── package.json
├── frontend/
│ ├── src/
│ │ └── App.jsx
│ └── package.json
└── README.md


---

## 🔗 API Endpoints

| Method | Endpoint        | Description             |
|--------|---------------|-------------------------|
| GET    | /tasks        | Get all tasks           |
| POST   | /tasks        | Create a new task       |
| PATCH  | /tasks/:id    | Update task status      |
| DELETE | /tasks/:id    | Delete a task           |

---

## ⚙️ Setup Instructions

### 1. Clone the repository

git clone <your-repo-link>
cd task-manager

---

### 2. Run Backend

cd backend
npm install
node server.js


Server runs on:

http://localhost:5000


---

### 3. Run Frontend

cd frontend
npm install
npm run dev

App runs on:

http://localhost:5173


---

## 📌 Assumptions

- Data is stored in memory (no database used)
- Focus is on functionality, API integration, and clean structure

---

## ⚖️ Trade-offs

- No persistent storage (data resets on server restart)
- Minimal UI design to prioritize functionality and performance

---

## 🎯 Evaluation Focus

This project emphasizes:
- Clean code structure
- REST API design
- Component-based frontend
- Error handling and validation

---

## 👨‍💻 Author

Developed as part of a Full Stack Developer assignment.

Navneet Chinchole

B.Tech Electronics & Computer Engineering  
