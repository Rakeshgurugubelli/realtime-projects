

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

