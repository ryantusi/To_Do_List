# 📝 To-Do List (PERN Stack)

A simple **To-Do List application** built with the **PERN stack** (PostgreSQL, Express, React, Node.js). This project demonstrates how to perform **CRUD operations** in a full-stack environment.

## 🚀 Features

  * ➕ Add a new task
  * ✏️ Update/edit existing tasks (Do it yourself)
  * ❌ Delete tasks (Do it yourself)
  * ✅ Mark tasks as complete/incomplete
  * 📦 PostgreSQL for persistent storage
  * 🎨 React frontend with modern UI


## 📂 Project Structure

```
TO_DO_LIST/
│
├── controller/          # Controller logic for API
│   └── index.js
│
├── model/               # Database + query logic
│   ├── database.js      # PostgreSQL connection
│   ├── todo.js          # Query functions
│   └── todo.sql         # SQL schema
│
├── routes/              # Express routes
│   └── todo.js
│
├── view/                # Frontend (React)
│   ├── public/          # Static assets
│   └── src/             # React components
│
├── util/                # Helper functions
│   └── index.js
│
├── .env                 # Environment variables
├── index.js             # Entry point for backend
├── package.json
└── README.md
```


## 🛠️ Tech Stack

  * **Frontend**: React (CRA)
  * **Backend**: Node.js + Express
  * **Database**: PostgreSQL
  * **ORM/Query Layer**: Raw SQL with `pg`


## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/To_Do_List.git
cd To_Do_List
```

### 2️⃣ Install dependencies

For backend:

```bash
npm install
```

For frontend:

```bash
cd view
npm install
```

### 3️⃣ Configure environment variables

Create a `.env` file inside the `backend` folder:

```bash
DATABASE_URL=your_postgres_connection_string
PORT=5000
```

### 4️⃣ Setup database

Run the SQL script to create the `todos` table:

```sql
-- todo.sql
CREATE DATABASE todo;

CREATE TABLE todo(
    todo_id SERIAL PRIMARY KEY,
    description VARCHAR(225) NOT NULL 
);
```

### 5️⃣ Run the app

Start backend:

```bash
npm run start
```

Start frontend:

```bash
cd view
npm start
```

The app should now be running at:

  * Backend → `http://localhost:8000`
  * Frontend → `http://localhost:3000`


## 📌 Future Improvements

  * Add user authentication (JWT)
  * Deploy on Render + Netlify
  * Add filters & sorting (e.g. Completed, Pending)
  * Modern UI with Tailwind/DaisyUI


## 📜 License

This project is licensed under the MIT License.