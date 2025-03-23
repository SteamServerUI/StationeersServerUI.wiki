This guide covers how to run StationeersServerUI using Docker and Docker Compose.

## Resource Considerations

Before proceeding with Docker, consider the resource implications:

Stationeers servers can be resource-intensive depending on:
- Base size and complexity
- Logic systems
- Number of players
- Atmosphere calculations

Large setups may require 12+ CPU cores and 30GB+ of RAM. Docker adds some overhead that may impact performance for resource-intensive servers.

Docker works well for lightweight setups, but bare metal or a VM might be better for larger projects.

## Building Your Own Docker Image

To build the Docker image locally:

1. **Clone the Repository**

   ```sh
   git clone https://github.com/jacksonthemaster/StationeersServerUI.git
   cd StationeersServerUI
   ```

2. **Build the Image**

   ```sh
   docker build -t stationeers-server-ui:latest .
   ```

## Running with Docker Compose (Own Image)

1. **Create a docker-compose.yml File**

   ```yaml
   services:
     stationeers-server:
       container_name: stationeers-server
       build: .
       image: stationeers-server-ui:latest
       ports:
         - "8080:8080" # Only do this if you've secured the connection
         - "27016:27016"
       volumes:
         - ./saves:/app/saves
         - ./config:/app/config
       environment:
         - STEAMCMD_DIR=/app/steamcmd
       restart: unless-stopped
       command: ["/app/StationeersServerControl"]
   ```

2. **Run Docker Compose**

   ```sh
   docker compose up -d
   ```

3. **Check Logs (Optional)**

   ```sh
   docker compose logs -f
   ```

   Press **CTRL+C** to exit the log view.

## Using the GitHub Container Registry Image

1. **Pull the Docker Image**

   ```sh
   docker pull ghcr.io/mitoskalandiel/stationeers-server-ui:latest
   ```

2. **Run the Docker Container**

   ```sh
   docker run -d \
     --name stationeers-server \
     -p 8080:8080 \
     -p 27016:27016 \
     -v $(pwd)/saves:/app/saves \
     -v $(pwd)/config:/app/config \
     -e STEAMCMD_DIR=/app/steamcmd \
     ghcr.io/mitoskalandiel/stationeers-server-ui:latest
   ```

3. **Using Docker Compose with Registry Image**

   Create a docker-compose.yml file:

   ```yaml
   services:
     stationeers-server:
       container_name: stationeers-server
       image: ghcr.io/mitoskalandiel/stationeers-server-ui:latest
       ports:
         - "8080:8080" # Only do this if you've secured the connection
         - "27016:27016"
       volumes:
         - ./saves:/app/saves
         - ./config:/app/config
       environment:
         - STEAMCMD_DIR=/app/steamcmd
       restart: unless-stopped
       command: ["/app/StationeersServerControl"]
   ```

4. **Run Docker Compose**

   ```sh
   docker compose up -d
   ```

## Using Private Registry with Authentication

1. **Create a Personal Access Token (PAT)**:
   - Go to your GitHub account settings
   - Navigate to **Developer settings** > **Personal access tokens**
   - Generate a new token with the `read:packages` scope

2. **Create a `.env` File**:

   ```env
   GITHUB_USERNAME=your-github-username
   GITHUB_TOKEN=your-personal-access-token
   ```

3. **Update Docker Compose File**:

   ```yaml
   services:
     stationeers-server:
       container_name: stationeers-server
       image: ghcr.io/thenoviceprospect/stationeers-server-ui:latest
       ports:
         - "8080:8080"
         - "27016:27016"
       volumes:
         - ./saves:/app/saves
         - ./config:/app/config
       environment:
         - STEAMCMD_DIR=/app/steamcmd
       restart: unless-stopped
       command: []
       auth:
         username: $GITHUB_USERNAME
         password: $GITHUB_TOKEN
   ```

4. **Log in to the GitHub Container Registry**:

   ```sh
   docker login ghcr.io -u $GITHUB_USERNAME -p $GITHUB_TOKEN
   ```

5. **Run Docker Compose with Environment Variables**:

   ```sh
   docker-compose --env-file .env up -d
   ```

## Next Steps

- [First-Time Setup](First-Time-Setup) - Configure your server for first use
- [Security Considerations](Security-Considerations) - Important security notes
