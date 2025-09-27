# Cookie Session Authentication API Testing Guide

## 📋 Overview

This project demonstrates a complete authentication system using Express.js, MongoDB sessions, and cookies. The API includes user registration, login, logout, and protected routes with session management.

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Session Management**: express-session with connect-mongo
- **Authentication**: Cookie-based sessions
- **Password Hashing**: bcrypt

## 🚀 Setup & Installation

1. **Install Dependencies**

   ```bash
   npm install
   ```

2. **Start MongoDB**

   - Ensure MongoDB is running on `mongodb://127.0.0.1:27017`
   - Database name: `sessionAuth`

3. **Start Server**
   ```bash
   node app.js
   ```
   Server runs on: `http://localhost:3000`

## 🧪 API Testing Results

### 1. User Registration

- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/register`

**✅ Successful Registration:**
![Registration Success](img/1.png)

**❌ Duplicate User Error:**
![Registration Error - Duplicate User](img/10.png)

### 2. User Login

- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/login`

**✅ Successful Login:**
![Login Success](img/4.png)

**❌ Invalid Credentials Error:**
![Login Error - Invalid Credentials](img/6.png)

### 3. Protected Profile Access

- **Method**: `GET`
- **URL**: `http://localhost:3000/auth/profile`

**❌ Unauthorized Access (No Session):**
![Unauthorized Access](img/11.png)

**✅ Authorized Access (With Valid Session):**
![Authorized Access](img/9.png)

### 4. User Logout

- **Method**: `GET`
- **URL**: `http://localhost:3000/auth/logout`

**✅ Successful Logout:**
![Logout Success](img/8.png)

### 5. MongoDB Session Management

**Sessions Collection After Login** (Session created when user logs in):
![Sessions Collection After Login](img/2.png)

**Sessions Collection After Logout** (Empty after logout):
![Empty Sessions After Logout](img/3.png)

## 📝 API Endpoints Summary

| Method | Endpoint         | Description       | Authentication |
| ------ | ---------------- | ----------------- | -------------- |
| POST   | `/auth/register` | Register new user | No             |
| POST   | `/auth/login`    | User login        | No             |
| GET    | `/auth/profile`  | Get user profile  | Yes            |
| GET    | `/auth/logout`   | User logout       | Yes            |

## 🎯 Testing Checklist

- [x] User Registration (Success & Error Cases)
- [x] User Login (Success & Error Cases)
- [x] Protected Route Access (Authorized & Unauthorized)
- [x] User Logout
- [x] Session Management with MongoDB

## 🚨 Important Notes

1. **Session Cookies**: Automatically handled by Express-session
2. **Database Connection**: Ensure MongoDB is running before testing
3. **Password Security**: All passwords are hashed using bcrypt
4. **Session Persistence**: Sessions stored in MongoDB for scalability

---

**Testing Complete! 🎉**
