# Using Teldrive with Rclone for Streaming

This guide outlines the best practices for using Teldrive with Rclone, specifically focusing on streaming. It includes recommendations for cache settings and configurations for using Caddy as a file server.

## Recommended Rclone Mount Command

To mount Teldrive using Rclone with appropriate settings, use the following command:

```bash
rclone mount teldrive: /mnt/drive --vfs-cache-mode=full --cache-dir="/var/cache"  --vfs-cache-max-age=7720h --vfs-read-chunk-streams=4 --vfs-read-chunk-size=32M
```

## Memory Leakage Issue with Rclone WebDAV

It's important to note that Rclone's WebDAV implementation has known memory leakage issues when used with remotes. Due to this, using `rclone mount`​ is a more reliable and efficient way to stream files.

## Setting Up Caddy File Server

For streaming, the best approach is to mount the drive and set up a server using Caddy. Below is a Caddy configuration file that can serve as both a WebDAV and HTTP index simultaneously:

### Caddy File

```plaintext
:PORT {
  root * /srv
  header {
    Access-Control-Allow-Origin *
    Access-Control-Allow-Methods "GET, OPTIONS"
  }
  basicauth {
    user pass
  }
  @notget not method GET
  route @notget {
    header {
      Access-Control-Allow-Origin *
      Access-Control-Allow-Methods "POST, PUT, DELETE, OPTIONS, PROPFIND, PROPPATCH, MKCOL, COPY, MOVE, LOCK, UNLOCK"
      Access-Control-Allow-Headers "Authorization, Content-Type, Depth, Destination, If-Modified-Since, Overwrite"
      Access-Control-Allow-Credentials true
    }
    webdav
  }
  file_server browse
}
```

### Docker Configuration

To run Caddy using Docker, you can use the following configuration:

```yaml
services:
  caddy:
    image: ghcr.io/tgdrive/caddy
    container_name: caddy
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /mnt/drive:/srv
      - ./Caddyfile:/etc/caddy/Caddyfile
      - ./caddy/data:/data
```

‍
