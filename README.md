🌍 TravelMemory – MERN Stack Deployment on AWS
📌 Project Overview

TravelMemory is a full-stack web application built using the MERN stack (MongoDB, Express.js, React.js, Node.js).
This project demonstrates deployment of a scalable web application on AWS EC2, configured with Nginx reverse proxy, PM2 process manager, and Application Load Balancer.

🚀 Live Application

🌐 URL: http://your-load-balancer-dns

🛠️ Tech Stack
Frontend: React.js
Backend: Node.js, Express.js
Database: MongoDB Atlas
Server: AWS EC2
Web Server: Nginx
Process Manager: PM2
Load Balancing: AWS Application Load Balancer
⚙️ Features
Add and manage travel memories
RESTful API integration
Scalable deployment architecture
Load-balanced infrastructure
Reverse proxy using Nginx
📂 Project Structure
TravelMemory/
│── backend/        # Node.js + Express backend
│── frontend/       # React frontend
│── README.md
🔧 Backend Setup (Local)
cd backend
npm install

Create .env file:

PORT=3000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret

Run server:

npm start
💻 Frontend Setup (Local)
cd frontend
npm install
npm start
☁️ Deployment Steps (AWS EC2)
1. Launch EC2 Instance
Ubuntu Server
Open ports: 22, 80, 443
2. Install Dependencies
sudo apt update
sudo apt install nodejs npm nginx git -y
3. Setup Backend with PM2
cd backend
npm install
pm2 start index.js
pm2 save
4. Configure Nginx
server {
    listen 80;

    location /api {
        proxy_pass http://localhost:3000;
    }

    location / {
        root /var/www/frontend;
        index index.html;
        try_files $uri /index.html;
    }
}

Restart nginx:

sudo systemctl restart nginx
5. Build Frontend
cd frontend
npm run build
sudo cp -r build/* /var/www/frontend/
6. Load Balancer Setup
Create Application Load Balancer
Create Target Group
Register EC2 instances
Health check path: /
🧩 Architecture Diagram
User → Load Balancer → EC2 → Nginx → Backend → MongoDB Atlas
📸 Screenshots
EC2 Instance Running
Nginx Configuration
PM2 Process Status
Load Balancer Dashboard
Application UI
🔒 Security & Best Practices
Environment variables for sensitive data
Reverse proxy for backend protection
Process management using PM2
Scalable architecture with load balancing
📌 Challenges Faced
Node.js version compatibility
Nginx configuration errors
Load balancer target group setup
GitHub permission issues
👨‍💻 Author

Your Name

📎 GitHub Repository

https://github.com/your-username/travelmemory-deployment
