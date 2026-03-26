# 🔐 User Authentication System

A production-ready JWT + bcrypt authentication system built with Node.js, Express, and MongoDB.

## ✨ Features
- User registration & login
- Password hashing with bcrypt (salt rounds: 12)
- JWT Access Token (15 min) + Refresh Token (7 days)
- Token refresh endpoint
- Protected routes middleware
- Role-based access (user / admin)
- Logout with token invalidation

## 🛠 Tech Stack
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB + Mongoose
- **Auth**: JWT + bcryptjs

## 📁 Project Structure
```
01-user-auth-system/
├── src/
│   ├── controllers/
│   │   └── auth.controller.js
│   ├── middleware/
│   │   └── auth.middleware.js
│   ├── models/
│   │   └── user.model.js
│   ├── routes/
│   │   └── auth.routes.js
│   └── server.js
├── .env.example
├── package.json
└── README.md
```

## 🚀 Setup & Run
```bash
# Install dependencies
npm install

# Create .env file
cp .env.example .env
# Edit .env with your MongoDB URI and secrets

# Run development server
npm run dev

# Run production
npm start
```

## 📡 API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register` | Register new user | ❌ |
| POST | `/api/auth/login` | Login user | ❌ |
| POST | `/api/auth/refresh` | Refresh access token | ❌ |
| POST | `/api/auth/logout` | Logout user | ✅ |
| GET | `/api/auth/me` | Get current user | ✅ |

## 📋 Request Examples

### Register
```json
POST /api/auth/register
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "secret123"
}
```

### Login
```json
POST /api/auth/login
{
  "email": "john@example.com",
  "password": "secret123"
}
```

### Protected Route Header
```
Authorization: Bearer <accessToken>
```

## 🔒 Security Notes
- Never commit your `.env` file
- Use strong JWT secrets in production
- Consider using HTTPS in production
