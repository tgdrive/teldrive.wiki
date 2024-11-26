# Using Rclone with Aria2c RPC and AriaNg

This guide outlines the best practices for using Rclone  with AriaNg.

### Setting Up Aria2c RPC

```yaml
services:
  aria2c:
    image: ghcr.io/elevatedai/aria2-docker
    container_name: aria2c
    environment:
      - RCLONE_REMOTE=teldrive
      - RCLONE_UPLOAD_REMOTE_PATH=/downloads # Path to upload files to remote
      - RPC_SECRET=secret # Aria2c RPC secret
    command: [./scripts/start.sh]
    ports:
      - 6800:6800
    restart: always
    volumes:
      - /path/to/rclone/configdir:/home/user/.config/rclone
      - /path/to/downloads:/app/downloads
      - /path/to/arai2c/session:/app/session
```
**Make sure create session file before stating container.You can skip this step if you don't want to resume downloads after container restarts.**
```bash
touch /path/to/aria2c/session/aria2.session # Change path accordingly
chown -R 1000:1000 /path/to/aria2c/session # give write permission to user
```

- Now go to https://aria.vercel.app and enter aria2c rpc url `http://localhost:6800` and `RPC_SECRET` in ariang settings.
