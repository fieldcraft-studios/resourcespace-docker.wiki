# ResourceSpace installation

## 1. Docker installation

1. [`ssh`](https://en.wikipedia.org/wiki/Secure_Shell) into the NAS box as [`admin`](https://en.wikipedia.org/wiki/Superuser).
2. In the [`home directory`](https://en.wikipedia.org/wiki/Home_directory) (`/share/CACHEDEV2_DATA/home/` on the Hard Disk Drive array), create 3 folders:
    1. `home/resourcespace/volumes/filestore`
    2. `home/resourcespace/volumes/include`
    3. `home/resourcespace/volumes/mysql`
3. [`cd`](https://en.wikipedia.org/wiki/Cd_(command)) into `home/resourcespace`
4. [`wget`](https://en.wikipedia.org/wiki/Wget) latest [Fieldcraft resourcespace-docker zipfile](https://github.com/fieldcraft-studios/resourcespace-docker/archive/master.zip)
5. `unzip` then delete file, 
6. Rename unzipped folder `resourcespace`
7. `cd` into `home/resourcespace/resourcespace`
8. Create `.env` file, with contents from `.env ResourceSpace` from qnap Slack channel
9. Run `docker-compose up -d` command

## 2. Admin browser setup

1. Open browser at http://localhost:4880
2. To find the Docker MySQL container IP address, run:
```
`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name_or_id`
```
(to find the container name & id, run `docker ps`)
3. Fill in remaining fields with details from `ownCloud & ResourceSpace details` file in qnap Slack channel
4. Remove write access to `volumes/include` directory, by running command `chmod 755 include`

**Problem:** `$baseurl` not being set in `volumes/include/config.default.php`, need to edit by hand to `http://localhost:4480` 