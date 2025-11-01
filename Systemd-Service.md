# Creating Systemd service

First thing you will need to do is create a service file for systemd. You can do this by using your favorite cli text editor such as nano. 

```bash
sudo nano /etc/systemd/system/webdavlite.service
```

Once you have created the file, copy the code below into your new file and modify it as needed. The below code is just an example and will vary based upon how you are configuring your install. 

```bash
[Unit]
Description=WebDav Lite Docker Container
Requires=docker.service
After=docker.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/docker stop webdavlite
ExecStartPre=-/usr/bin/docker rm webdavlite
# For basic testing. Exposes service on port 8080/TCP.
ExecStart=/usr/bin/docker run --name webdavlite -p 8080:8080 
# This example is much more elaborate
# -p 8080:8080 | Exposes port 8080 of the docker container and maps to port 8080 in the container
# -v /mnt/sync:/app/webdav-storage | Maps the server directory /mnt/sync to the container's default storage directory of /app/webdav-storage
# -v /opt/webdav-lite/config.json:/app/config.json | Maps config.json to use a persisted local version
# -v /opt/webdav-lite/users.json:/app/users.json | Maps users.json to use a persisted local version
#ExecStart=/usr/bin/docker run --name webdavlite -p 8080:8080 -v /mnt/sync:/app/webdav-storage -v /opt/webdav-lite/config.json:/app/config.json -v /opt/webdav-lite/users.json:/app/users.json webdavlite
ExecStop=/usr/bin/docker stop webdavlite
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

# Running the service

After the service file is created, you will need to reload Systemd so that it knows your new service exists. Then we will want to "Enable" the service which just tells Systemd to start this service again if Linux restarts. You can then "Start" the service which should run your docker container if everything is configured correctly. 

``` bash
# Reload systemd 
sudo systemctl daemon-reload

# Enable new webdavlite.service
sudo systemctl enable webdavlite.service

# Start the service
sudo systemctl start webdavlite.service

# Check the service's status
sudo systemctl status webdavlite.service
```