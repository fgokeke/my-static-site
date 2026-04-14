🚀 Static Site Server (Nginx + SSH + rsync)
PROJECT PAGE URL: https://roadmap.sh/projects/static-site-server

This project is part of the DevOps learning roadmap and demonstrates how to set up a basic Linux server to host a static website using Nginx, and deploy updates using rsync over SSH.

Project reference:

📌 Project Overview

In this project, you:

Set up a remote Linux server
Configured SSH access for secure login
Installed and configured Nginx to serve a static website
Built a simple static site using HTML and CSS
Automated deployment using rsync over SSH
Created a reusable deployment script (deploy.sh)
🧠 What You Learned
Linux server setup basics
SSH authentication using public/private keys
Web server configuration with Nginx
Static website hosting
Automated deployment workflows
Basic DevOps principles (manual CI/CD)
🏗️ Project Structure
my-static-site/
│
├── index.html
├── style.css
├── images/
└── deploy.sh

⚙️ Setup Instructions
1. Connect to Server
ssh -i ~/.ssh/id_rsa root@your_server_ip

2. Install Nginx
sudo apt update
sudo apt install nginx -y


Start and enable service:

sudo systemctl start nginx
sudo systemctl enable nginx

3. Deploy Static Site

Upload files to server:

rsync -avz -e "ssh -i ~/.ssh/id_rsa" ./ root@your_server_ip:/var/www/html

🚀 Deployment Script

Create a deploy.sh file:

#!/bin/bash

SERVER="root@your_server_ip"
REMOTE_DIR="/var/www/html"
KEY="$HOME/.ssh/id_rsa"

rsync -avz -e "ssh -i $KEY" ./ $SERVER:$REMOTE_DIR


Make it executable:

chmod +x deploy.sh


Run deployment:

./deploy.sh

🌐 Access Your Site

Once deployed, visit:

http://your_server_ip

🔐 Notes
Ensure SSH keys are correctly configured
Make sure port 80 is open on the server firewall
Nginx default root is /var/www/html
📚 Tools Used
Linux
Nginx
rsync
OpenSSH
🎯 Outcome

After completing this project, you should understand:

How web servers host static content
How deployment works over SSH
How to automate file synchronization
Basic real-world DevOps workflows