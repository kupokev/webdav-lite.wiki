# Running docker container
To run in docker use the following command

``` bash
docker run -p 8080:8080 -v C:\Temp\webdav:/app/webdav-storage webdavlite
```

If you exclude the following section, then files will be saved in the docker container under the "webdav-storage" folder.
``` bash
-v C:\Temp\webdav:/app/webdav-storage webdavlite
```

# Persisting Settings

Each time you restart the docker container, your settings will be reverted. The way around this is to export your settings when you get them the way you want them. After you export the settings, you can export them and pass the configs into the docker container. 

After starting the docker container, you can do things such as add or remove users. Once you get your users set, you can export the user.conf file and then restart Docker with the new settings. 

``` bash
# After container has been started

# Add new user
docker exec webdavlite dotnet WebDavLite.dll adduser kevin password

# Remove user
docker exec webdavlite dotnet WebDavLite.dll removeuser admin

# Verify your users
docker exec webdavlite dotnet WebDavLite.dll listusers

# Export users
docker cp webdavlite:/app/users.json /opt/webdav-lite/users.json

# Restart service
sudo systemctl restart webdavlite.service
```
