# Full Stack Realtime Chat App

A modern, realtime chat application built with the MERN stack, featuring user authentication, image sharing, and live messaging via Socket.io.

## Features

- 🌟 Tech stack: MERN + Socket.io + TailwindCSS + Daisy UI
- 🎃 Authentication & Authorization with JWT
- 👾 Real-time messaging with Socket.io
- 🚀 Online user status
- 👌 Global state management with Zustand
- 🖼️ Image uploads via Cloudinary
- 📱 Responsive design

## Prerequisites

- Node.js (v16+)
- MongoDB Atlas account (free)
- Cloudinary account (free)

## Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

### 2. Install Dependencies
```bash
# Install root dependencies (for build scripts)
npm install

# Install backend dependencies
cd backend
npm install
cd ..

# Install frontend dependencies
cd frontend
npm install
cd ..
```

### 3. Set Up Environment Variables
Create a `.env` file in the `backend/` directory:

```env
MONGODB_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/yourdb?retryWrites=true&w=majority
PORT=5001
JWT_SECRET=your_super_secret_jwt_key_here
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
NODE_ENV=development
```

- **MongoDB**: Sign up at [MongoDB Atlas](https://www.mongodb.com/atlas), create a free cluster, and get the connection string.
- **Cloudinary**: Sign up at [Cloudinary](https://cloudinary.com), get API credentials from Dashboard > Account Details.
- **JWT_SECRET**: Use a random string generator for security.

### 4. Run the Application Locally

#### Backend
```bash
cd backend
npm run dev
```
Runs on http://localhost:5001

#### Frontend
```bash
cd frontend
npm run dev
```
Runs on http://localhost:5173

Open http://localhost:5173 in your browser to use the app.
