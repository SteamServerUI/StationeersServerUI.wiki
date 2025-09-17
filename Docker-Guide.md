This guide covers how to run StationeersServerUI using Docker and Docker Compose.

## Running through docker

To build the Docker image locally:

1. **Run the Image**

   ```sh
   docker run -d --name stationeers-ui -p 8443:8443 -p 27016:27016/udp -p 27016:27016/tcp -p 27015:27015/udp -p 27015:27015/tcp -v app-data:/app -v "./saves:/app/saves:rw" -v "./UIMod/config:/app/UIMod/config:rw" -v "./UIMod/tls:/app/UIMod/tls:rw" stationeers-server-ui:latest
   ```

2. **Check if the container is running:**

   ```sh
   docker ps
   ```

3. **View logs (if debugging is needed):**

   ```sh
   docker logs stationeers-ui
   ```

4. **Stop the container:**

   ```sh
   docker stop stationeers-ui
   ```

## Running with Docker Compose (Own Image)

1. **Create (or use provided) compose.yml File**

   ```yaml
   services:
     stationeers-server:
     container_name: stationeers-server
     image: stationeers-server-ui:latest
     deploy:
       resources:
         limits:
           cpus: '8'
           memory: 16G
         reservations:
           cpus: '4'
           memory: 8G
      ports:
         - "8443:8443"
         - "27016:27016/udp"
         - "27016:27016/tcp"
         - "27015:27015/udp"
         - "27015:27015/tcp"
      volumes:
         # Persist app data between container restarts
         - app-data:/app
         # Mount saves and config for easy access/editing outside the container
         - ./saves:/app/saves:rw
         - ./UIMod/config:/app/UIMod/config:rw
         - ./UIMod/tls:/app/UIMod/tls:rw
       restart: unless-stopped

   volumes:
     app-data:
```

2. **Build the Docker Image**
   ```sh
   docker compose build
   ```

3. **Run Docker Compose**

   ```sh
   docker compose up -d
   ```

4. **Check Logs (Optional)**

   ```sh
   docker compose logs -f
   ```

   Press **CTRL+C** to exit the log view.


## Next Steps

- [First-Time Setup](First-Time-Setup) - Configure your server for first use
- [Security Considerations](Security-Considerations) - Important security notes
