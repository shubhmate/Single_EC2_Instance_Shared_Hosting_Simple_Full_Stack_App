# Full-Stack Deployment: Single EC2 Instance

This repository demonstrates the deployment of a **Flask backend** and **Express frontend** on a single **Amazon EC2** instance using **Nginx** as a reverse proxy.

## 🚀 Project Architecture
- **Frontend:** Express.js (Running on Port 3000)
- **Backend:** Flask (Running on Port 5000)
- **Reverse Proxy:** Nginx (Listening on Port 80)
- **Cloud Provider:** AWS (EC2 t3.micro)

## 🛠️ Deployment Steps

### 1. Server Setup
- Launched an Ubuntu 22.04 LTS instance on [AWS EC2](https://console.aws.amazon.com).
- Configured **Security Groups** to allow inbound traffic on ports **80** (HTTP), **22** (SSH).

### 2. Backend Installation (Flask)
```bash
sudo apt update && sudo apt install python3-pip python3-venv -y
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
# Run in background using Gunicorn
gunicorn --bind 0.0.0.0:5000 app:app --daemon
```
### 3. Frontend Installation (Express)
```bash
curl -fsSL https://deb.nodesource.com | sudo -E bash -
sudo apt install -y nodejs
npm install
# Keep process alive using PM2
sudo npm install -g pm2
pm2 start app.js --name "express-frontend"
```
### 4. Nginx Reverse Proxy Configuration
Nginx is configured to route traffic based on the URL path:

-   `/api`  requests are proxied to  `http://localhost:5000`
-   All other requests are proxied to  `http://localhost:3000`

**Configuration File:**  `/etc/nginx/sites-available/default`
```bash
server {
    listen 80;
    server_name _;

    # 1. Route API requests to the Flask Backend
    location /api {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # 2. Route all other requests to the Express Frontend
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
```bash 
sudo systemctl restart nginx
```
## 🔗 Live Demo
-   **Deployed URL:**  `http://<your-ec2-public-ip>`

_Note: To minimize costs, instances are stopped when not in use._

