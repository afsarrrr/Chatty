# Chatty

A real-time full-stack chat application built with React, Node.js, Express, MongoDB, Socket.IO, and Cloudinary.

## Features

* Real-time messaging using Socket.IO
* JWT Authentication
* User signup and login
* Online user status
* Profile image upload with Cloudinary
* Responsive modern UI

## Tech Stack

### Frontend

* React
* Vite
* Tailwind CSS

### Backend

* Node.js
* Express.js
* MongoDB Atlas
* Socket.IO
* JWT Authentication

## Installation

### Clone Repository

```bash
git clone https://github.com/afsarrrr/Chatty.git
cd Chatty
```

### Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file and add:

```env
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
PORT=5001
```

Start backend:

```bash
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## Author

Md Afsar Ahmed
