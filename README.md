
# Safe Shutdown of Docker on Ubuntu

This guide explains how to properly stop Docker and Docker Compose projects on Ubuntu. Following these steps ensures that containers, networks, and sockets are properly handled, avoiding errors like "permission denied" or "cannot connect to the Docker daemon" on the next run.

---

## 1. Stop All Running Containers

Before stopping Docker, stop all running containers to prevent abrupt termination:

```bash
docker ps -q | xargs -r docker stop
````

* `docker ps -q` → lists IDs of all running containers.
* `xargs -r docker stop` → stops all containers safely.
* The `-r` option prevents errors if there are no running containers.

Alternatively, stop containers individually by name:

```bash
docker stop <container_name_1> <container_name_2>
# Example:
docker stop my-web-app my-database
```

> **Tip:** Replace `<container_name>` with the actual name of your containers.

---

## 2. Stop Docker Compose Projects

If you are using Docker Compose, stop your project safely:

```bash
docker compose down
```

* Stops all containers created by the Compose file.
* Removes networks and temporary volumes associated with the project.

> Run this command in the directory containing your `docker-compose.yml` file.

---

## 3. Stop the Docker Daemon

After containers are stopped, stop the Docker service:

```bash
sudo systemctl stop docker
```

* Stops the Docker daemon and closes its API socket (`/run/docker.sock`).
* Ensures no lingering processes that could cause permission issues.

---

## 4. Optional: Stop containerd

To fully shut down all container runtime services:

```bash
sudo systemctl stop containerd
```

* Not strictly necessary, as Docker manages `containerd` automatically.
* Use this only if you want a **complete shutdown of all container runtime processes**.

---

## 5. Verify Everything Has Stopped

Check the status of Docker and containers:

```bash
docker ps -a          # Should show all containers as stopped
sudo systemctl status docker
ps aux | grep dockerd # Should not show running dockerd processes
```

---

## Best Practices

1. **Always stop containers first**, then the Docker daemon.
2. Use `docker compose down` for Compose projects to safely remove networks and volumes.
3. Avoid killing Docker processes manually (`pkill dockerd`)—this can leave broken sockets and cause permission issues.
4. Stopping Docker daily is optional; you can let it start automatically at boot via:

```bash
sudo systemctl enable docker
```

5. Replace container names in examples with your actual container/project names to avoid confusion.

---

## Optional: One-Command Safe Shutdown Script

You can create a script to automate the safe shutdown process:

```bash
#!/bin/bash
echo "Stopping all running containers..."
docker ps -q | xargs -r docker stop

echo "Shutting down Docker Compose projects..."
docker compose down

echo "Stopping Docker daemon..."
sudo systemctl stop docker

echo "Shutdown complete."
```

* Save this as `docker-shutdown.sh` and make it executable:

```bash
chmod +x docker-shutdown.sh
./docker-shutdown.sh
```

* This ensures a **clean shutdown** every time with minimal commands.

---

## Notes for Viewers

* Example container names like `my-web-app` or `my-database` are placeholders. Replace them with your actual container names.
* Following these steps prevents errors like:

```
cannot connect to the Docker daemon at unix:///var/run/docker.sock
permission denied
```

* Proper shutdown is essential when working with Docker in multi-user environments or when switching between projects.


