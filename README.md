#TravelMemory – MERN Stack Deployment on AWS

TravelMemory is a full-stack web application built using the MERN stack (MongoDB, Express.js, React.js, Node.js).
This project demonstrates deployment of a scalable web application on AWS EC2, configured with Nginx reverse proxy, PM2 process manager, and Application Load Balancer.

 Live Application

URL: http://13.233.215.146/

Tech Stack
Frontend: React.js
Backend: Node.js, Express.js
Database: MongoDB Atlas
Server: AWS EC2
Web Server: Nginx
Process Manager: PM2
Load Balancing: AWS Application Load Balancer

 Features
Add and manage travel memories
RESTful API integration
Scalable deployment architecture
Load-balanced infrastructure
Reverse proxy using Nginx
 Project Structure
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
Frontend Setup (Local)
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
 Architecture Diagram
User → Load Balancer → EC2 → Nginx → Backend → MongoDB Atlas
#Screenshots
EC2 Instance Running

<img width="1919" height="875" alt="image" src="https://github.com/user-attachments/assets/3113d6c9-a196-44df-b87a-ea45ddd1ea13" />

Nginx Configuration
PM2 Process Status
Load Balancer Dashboard
Application UI
Security & Best Practices
Environment variables for sensitive data
Reverse proxy for backend protection
Process management using PM2
Scalable architecture with load balancing
Challenges Faced
Node.js version compatibility
Nginx configuration errors
Load balancer target group setup
GitHub permission issues

#Screenshots

<img width="940" height="429" alt="image" src="https://github.com/user-attachments/assets/584f100b-9ecb-42e1-909e-0ba336228dd3" />

<img width="940" height="429" alt="image" src="https://github.com/user-attachments/assets/b28c3bf4-03d7-46cd-91a3-229700c65238" />

<img width="940" height="505" alt="image" src="https://github.com/user-attachments/assets/505598b0-98aa-409b-b35a-120b3b0ffbc9" />

<img width="940" height="492" alt="image" src="https://github.com/user-attachments/assets/206c1c66-d341-4a77-997b-d2b8b2a86bf2" />

<img width="940" height="476" alt="image" src="https://github.com/user-attachments/assets/9b43f9e4-175c-4eca-afd3-3a21e6aba277" />

<img width="940" height="429" alt="image" src="https://github.com/user-attachments/assets/86064ab3-3d81-4d90-aed0-b76a3672e6d0" />

<img width="940" height="432" alt="image" src="https://github.com/user-attachments/assets/baa766d0-c075-4501-a618-9852b6e8d7aa" />

<img width="940" height="434" alt="image" src="https://github.com/user-attachments/assets/b8a4d642-a339-46a0-ac99-05d605d2c583" />

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/a5783e2f-c014-48a5-b447-dbbd6dec6ac6" />

<img width="940" height="192" alt="image" src="https://github.com/user-attachments/assets/8c8d8b7e-3111-4960-907e-a4b0d869a8ea" />











