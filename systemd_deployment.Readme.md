

# follow the below flow for systemd deployment

Ensure project clone in the /opt folder

1. Go to cd /etc/systemd/system 

2. create a 2 files with the name of frontend.service and backend.service

3. Open the frontend.service and copy the below content

```bash

[Unit]
Description=Foodie Hub Frontend Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/home/ubuntu/Foodie-Hub/client

ExecStart=/usr/bin/npm start

Restart=always
RestartSec=5

Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

4. open the backend.service and copy the below content

```bash

[Unit]
Description=Foodie Hub backend  Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/home/ubuntu/Foodie-Hub/server

ExecStart=/usr/bin/npm start

Restart=always
RestartSec=5

Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target

```

5. install nginx and paste the below file , after reload verify the public ip, application will reach

sudo ln -s /etc/nginx/sites-available/foodie-hub /etc/nginx/sites-enabled

path : cd /etc/nginx/sites-available


server {
    listen 80;
    listen [::]:80;

    server_name 52.221.244.76;

    <!-- # Redirect homepage to login
    location = / {
        return 302 /auth/login;
    } -->


    # Frontend - Next.js
    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Backend - Express API
    location /api/ {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Socket.IO - WebSocket connection
    location /socket.io/ {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}



