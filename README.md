🚀 Mini Team Chat Application

A real-time chat application built using React, Node.js, Socket.io and MongoDB, allowing users to communicate instantly inside chat rooms. Supports live messaging, authentication, online status tracking, and message history.

✨ Features

🔐 User authentication (Login / Register)

💬 Real-time messaging using Socket.io

🏠 Multiple chat rooms (create or join)

👀 Online users presence indicator

🕒 Message history stored in MongoDB

🔄 Auto-refresh on new messages

📍 Responsive UI

🌍 Deployed and publicly accessible

🛠 Tech Stack
Category	Technology
Frontend	React + Vite + Tailwind CSS
Backend	Node.js + Express
Real-Time	Socket.io
Database	MongoDB Atlas
Deployment	Vercel (Frontend) / Render (Backend)
🏗 Architecture
Frontend (React)  <-->  Backend (Express + Socket.io)  <-->  MongoDB Atlas
            |------------ Real-time WebSocket Events ------------|

📦 Installation & Setup
🔧 Backend
cd server
npm install
npm start

💻 Frontend
cd client
npm install
npm run dev

🌐 Live Demo

Frontend: https://chat-app-peach-iota-91.vercel.app

Repository: https://github.com/LPoojitha16/Chat-App

📹 Demo Recording (Will be included)

Will cover:

Login & Register functionality

Creating or joining chat room

Real-time messaging between two browsers

Online User Indicator

Code walkthrough (folder structure, socket logic, message store logic)

⚙ Key Implementation Details
Real-time Messaging

Using Socket.io broadcast & room join features

Messages stored in MongoDB with timestamps

Authentication

JWT token-based auth

Protected chat screens

Message History

Fetched from database on room load

💡 Future Enhancements (Optional)

Typing indicator

Message search

Message deletion or edit

Pagination

📧 Submission Details

Subject: Full-Stack Internship Assignment – Poojitha Lingubothu

💛 Author

Poojitha Lingubothu
Full-Stack Developer | UX enthusiast
GitHub: https://github.com/LPoojitha16
