# Nginx Reverse Proxy

The Docker Compose configuration runs the Nginx reverse proxy defined in
`compose.yaml`.

## Start and stop

Run the commands below from this directory:

```bash
cd ~/apps/rp
```

Start the proxy in the background:

```bash
docker compose up -d
```

Stop the running containers:

```bash
docker compose stop
```

Start previously stopped containers:

```bash
docker compose start
```

Stop and remove the Compose containers and network:

```bash
docker compose down
```

## Status and logs

Show the container status:

```bash
docker compose ps
```

Follow the Nginx logs:

```bash
docker compose logs -f nginx
```

## Configuration changes

Reload Nginx after changing `nginx.conf`, without stopping the container:

```bash
docker compose exec nginx nginx -s reload
```

Recreate the container after changing `compose.yaml`:

```bash
docker compose up -d --force-recreate
```
