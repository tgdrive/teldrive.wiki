# Using Teldrive with Plex/Jellyfin

This guide outlines the best practices for using Teldrive Plex/Jellyfin.

### Setting Up Teldrive

- Read teldrive setup guide.

- Expose teldrive port locally
```yml
ports:
     - 127.0.0.1:8080:8080
```
This will expose port locally.Change ``api_host = http://localhost:8080`` in rclone config file.

### Install Docker Volume Plugin
```bash
docker plugin install ghcr.io/tgdrive/docker-volume-rclone --alias rclone --grant-all-permissions args="--allow-other" config=/etc/rclone cache=/var/cache
```
**Note:** If you are using diff architecture, you can find all plugin tags [here](https://github.com/tgdrive/rclone/pkgs/container/docker-volume-rclone).Change rclone cache and config path acordingly

### Setting Up Jellyfin

To set up Jellyfin with Teldrive, you can use the following Docker configuration:

```yaml
#jellyfin.yml
services:
  jellyfin:
    image: jellyfin/jellyfin
    container_name: jellyfin
    volumes:
      - /path/to/config:/config
      - /path/to/cache:/cache
      - rclone_drive:/media

volumes:
  rclone_drive:
    driver: rclone
    driver_opts:
      remote: 'remote:'
      vfs_cache_max_age: 7720h
      vfs_read_chunk_streams: 4
      vfs_read_chunk_size: 32M
      vfs_cache_max_size: 300G
```
Plex can be configured in a similar way.You can share teldrive volume to any contianer by using rclone volume driver.

> [!IMPORTANT]
> Don't use restart policy in compose file for auto restarting container that uses rclone volume driver.You have to use crontab job to start any container that use rclone volume after teldrive is up.

Add the following line to crontab to start jellyfin server after teldrive is up.Add 10-15 sec delay.

```bash
@reboot /bin/bash -c 'sleep 15; cd /path/to/jellyfin/compose && docker compose up -d
```