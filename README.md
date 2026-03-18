# 🍵 Tea Essence - Full Stack E-Commerce

A high-performance, full-stack tea shop application built with the **MERN** stack. This project features a secure admin dashboard, dynamic product variants (50g, 100g, 170g), and role-based access control.

## 🚀 Live Links
- **Frontend:** https://vercel.com/maorahahmads-projects/dbfrontend
- **API Base:** https://vercel.com/maorahahmads-projects/ecommerce-website

---

## 🛠 Tech Stack

### Frontend
- **React + Vite** (Fast Refresh & Optimized Bundling)
- **Tailwind CSS** (Utility-first styling)
- **Axios** (Centralized API service with Bearer Token Interceptors)
- **React Router v6** (Protected Admin Routes & Navigation)

### Backend
- **Node.js & Express** (RESTful API Design)
- **MongoDB Atlas** (Cloud Database)
- **Mongoose** (ODM for Schema Validation)
- **JWT & BcryptJS** (Secure Authentication & Hashing)

---

## ⚙️ Configuration & Environment

To run this project locally, you must set up the following environment variables.

### Backend `.env`
```env
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secret_key
