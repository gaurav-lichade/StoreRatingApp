# ⭐ Store Ratings System

A **Full Stack Web Application** that enables seamless interaction between **Admins**, **Store Owners**, and **Users** around store rating and review functionalities.

---

## 🚀 Overview

- 👤 **Admins** can manage users and stores.
- 🧑‍💼 **Store Owners** can view store-specific ratings and statistics.
- 🙋‍♂️ **Users** can browse, rate, and review stores.

---

## 🛠️ Tech Stack

| Frontend        | Backend              | Database   |
| --------------- | -------------------- | ---------- |
| React.js (Vite) | Node.js + Express.js | PostgreSQL |
| Tailwind CSS    | JWT Authentication   | pg Pooling |

---

## 🔐 Authentication & Authorization

- Role-based login/signup (Admin, Store Owner, User)
- JWT-based protected routes
- Automatic dashboard redirection based on role

---

## ✨ Features

### 👨‍💼 Admin Dashboard

- View counts of users, stores, and ratings
- Add new users with role assignment
- Add and assign stores to store owners
- Filter/search users and stores

### 🏪 Store Owner Dashboard

- View users who rated their store
- See average rating of their store
- Change password

### 👥 User Dashboard

- Browse all stores
- Rate stores (1–5 stars)
- Edit/update ratings
- Search stores by name or address
- Change password

---

### Backend Setup

cd backend
npm install

# Create a `.env` file with DB config and JWT_SECRET

npm start

### Frontend Setup

cd ../frontend
npm install
npm run dev
