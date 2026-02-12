# CSRF_TOKEN-REST_API
# 🏥 Patient Management REST API (Core PHP + JWT + CSRF)

A secure REST API built using **Core PHP (MVC Architecture)** with:

- 🔐 JWT Authentication (Access + Refresh Tokens)
- 🔁 Refresh Token Rotation
- 🛡 HMAC Binding Protection
- 🧾 Session-Based CSRF Protection
- 🗄 MySQL Database
- 📦 Clean MVC Structure

---

## 🚀 Features

### 🔐 Authentication
- User Registration
- User Login
- JWT Access Token (Short Expiry)
- Refresh Token (Stored Hashed in DB)
- Logout (Session & Token Revocation)

### 🛡 Security Layers
- Password hashing using `password_hash()`
- Refresh token hashed in database
- Access token signed using HMAC (HS256)
- Refresh token binding inside JWT
- CSRF protection (Session + Header validation)
- Session destruction on logout

### 🏥 Patients API
- GET /api/patients (Read Only)
- POST /api/patients (Protected + CSRF)
- PUT /api/patients/{id}
- DELETE /api/patients/{id}



