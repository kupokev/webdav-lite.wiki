To run in docker use the following command

``` bash
docker run -p 8080:8080 -v C:\Temp\webdav:/app/webdav-storage webdavlite
```

If you exclude the following section, then files will be saved in the docker container under the "webdav-storage" folder.
``` bash
-v C:\Temp\webdav:/app/webdav-storage webdavlite
```