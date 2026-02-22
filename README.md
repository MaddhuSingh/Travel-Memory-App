#Travel Memory Application – AWS Deployment

 Author: Madhu Singh  
 Course: AWS Cloud Deployment  
 Submission Date: 22-02-2026  

---

##  Project Overview

The Travel Memory application is a full-stack MERN (MongoDB, Express.js, React, Node.js) application deployed on AWS using production-level cloud architecture.

This project demonstrates:

- EC2-based backend hosting
- React frontend deployment
- Reverse proxy using Nginx
- Load balancing using AWS Application Load Balancer
- Custom domain integration via Cloudflare
- Secure and scalable cloud infrastructure

---

## Architecture Overview

### High-Level Flow

User  
↓  
Cloudflare DNS  
↓  
Application Load Balancer  
↓  
EC2 Instances (Multiple)  
↓  
Nginx Reverse Proxy  
↓  
Node.js Backend  
↓  
MongoDB Atlas  

---

##  Architecture Diagram

<img width="940" height="1410" alt="image" src="https://github.com/user-attachments/assets/137a2056-00f6-417b-877b-04963cc2ccb5" />


---

##  AWS Infrastructure Setup

### 🔹 Region
- ap-south-1 (Mumbai)

- <img width="940" height="309" alt="image" src="https://github.com/user-attachments/assets/78f28e60-d936-44a0-bcc0-699009527f14" />


### 🔹 EC2 Configuration
- Ubuntu 22.04 LTS
- t2.micro
- 20GB Storage
- Custom Security Group
- <img width="940" height="272" alt="image" src="https://github.com/user-attachments/assets/c205cb28-034d-4dd3-8bda-b53a5eaf0b3c" />


- <img width="940" height="216" alt="image" src="https://github.com/user-attachments/assets/2b724ca4-cfa1-4946-a5f0-55b18f6f1a28" />


### 🔹 Security Group Rules

| Type  | Port | Source |
|--------|------|--------|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

⚠ Port 3000 not exposed publicly.

---

##  Backend Deployment

### Clone Repository

```bash
git clone https://github.com/yourusername/travel-memory.git
cd travel-memory

<img width="940" height="167" alt="image" src="https://github.com/user-attachments/assets/e6f16d11-596d-4a07-9977-d418855cafdc" />


2️ Install Dependencies
npm install

<img width="404" height="114" alt="image" src="https://github.com/user-attachments/assets/88a21e7a-c628-4bad-b9e3-05f0b613c157" />


3️ Configure Environment Variables

Create .env file:

MONGO_URI=your_mongodb_connection_string
PORT=3001

<img width="926" height="163" alt="image" src="https://github.com/user-attachments/assets/ecf922a8-7c15-4ca5-80be-a3322a2a3eec" />


4️ Start Backend with PM2
pm2 start app.js
pm2 save



**Nginx Reverse Proxy Configuration**

File: /etc/nginx/sites-available/travelmemory

server {
    listen 80;
    server_name tempsiingh.xyz;

    location / {
        proxy_pass http://localhost:3001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}


Enable and restart:

sudo ln -s /etc/nginx/sites-available/travelmemory /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx


Load Balancer Configuration

Target Type: Instance
Port: 80
Health Check Path: /
3 EC2 instances registered
All targets healthy

<img width="940" height="238" alt="image" src="https://github.com/user-attachments/assets/ec9a8755-8d67-449c-ab9c-30d36df93f3b" />


<img width="940" height="303" alt="image" src="https://github.com/user-attachments/assets/4b7c91a8-b6fd-42e1-a629-b77e6b0c2f47" />


Domain & DNS Configuration

Domain: tempsiingh.xyz
Managed via Cloudflare
DNS Records
A Record → Elastic IP
CNAME Record → www → root domain

<img width="940" height="497" alt="image" src="https://github.com/user-attachments/assets/a2b529fc-8c4c-49be-8beb-c1d7c709ff6b" />


Deployment Screenshots
Description	Screenshot
EC2 Instance Running	

Security Group	
Target Group Health	
Nginx Config	
Final Application Running

<img width="940" height="332" alt="image" src="https://github.com/user-attachments/assets/01f81230-7453-47ae-994f-bf7b6fdcdaaf" />

<img width="940" height="567" alt="image" src="https://github.com/user-attachments/assets/586121fe-1c5e-44a4-bf2c-aefa09ac0537" />



Security & Best Practices

✔ Reverse proxy using Nginx
✔ SSH restricted to personal IP
✔ Port 3000 not publicly exposed
✔ Load balancing implemented
✔ Health checks enabled
✔ Elastic IP for IP stability
✔ Environment variables secured

Scaling Strategy

Created AMI from configured EC2
Launched additional EC2 instances
Attached to Target Group
Enabled Application Load Balancer

Final Output

Application successfully accessible via:
http://tempsiingh.xyz


✔ Backend API functional
✔ Load balancing operational
✔ Scalable architecture
✔ Production-ready setup

 Conclusion

This project demonstrates practical implementation of:
Cloud infrastructure setup
Reverse proxy configuration
Load balancing
DNS management
High availability architecture

Security best practices
It reflects real-world DevOps deployment standards.

----
