This is the docker compose file we use of the server
```dockerfile
services:
  lindacraft-server:
    image: marctv/minecraft-papermc-server:1.21.6
    restart: unless-stopped
    container_name: survival-1
    user: "${USER}:${USER}"
    environment:
      TZ: Europe/Stockholm
      MEMORYSIZE: ${TOTAL_RAM}
      PAPERMC_FLAGS: ${PAPER_FLAGS}
      SKIP_PERM_CHECK: ${PERM_CHECK}
    ports:
      - "25565:25565" # Minecraft port
      - "127.0.0.1:9940:9940" # Metrics
      - "127.0.0.1:7867:7867" # MCDash
      - "127.0.0.1:8123:8123" # Dynmap
    volumes:
      - /path/to/data/survival-1:/data
    stdin_open: true
    tty: true
```