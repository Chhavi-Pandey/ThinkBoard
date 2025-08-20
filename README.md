# ThinkBoard

ThinkBoard is a **full-stack web application** built with the **MERN stack** (MongoDB, Express, React, Node.js) that allows users to **manage notes efficiently**. Designed with a responsive UI, it demonstrates CRUD operations, REST API integration, and modern web development practices.

## Features

- 📝 **Create, Read, Update, Delete (CRUD)** notes with title and description.  
- ⚡ **Fully functional REST API** for backend operations.  
- 🚀 **Responsive frontend** built with React.js.  
- ⚙️ **Rate Limiting** with Upstash Redis
- 🚀 Deployed on Render  

## Tech Stack

- **Frontend:** React.js, Tailwind CSS 
- **Backend:** Node.js, Express.js  
- **Database:** MongoDB  
- **Caching/Rate Limiting:** Upstash Redis  

## 🧪 .env Setup

### Backend (`/backend`)

```
MONGO_URI=<your_mongo_uri>

UPSTASH_REDIS_REST_URL=<your_redis_rest_url>
UPSTASH_REDIS_REST_TOKEN=<your_redis_rest_token>

NODE_ENV=development
```

## 🔧 Run the Backend

```
cd backend
npm install
npm run dev
```

## 💻 Run the Frontend

```
cd frontend
npm install
npm run dev
```
