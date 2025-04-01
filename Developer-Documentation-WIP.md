# Work in Progresss

## 📋 Overview

The Stationeers Server UI provides comprehensive management for Stationeers dedicated servers through both web and Discord interfaces. This documentation outlines the codebase architecture, components, and integration points for developers.

## 🏗️ System Architecture

The system employs a layered architecture with clear separation of concerns:

```mermaid
flowchart TD
    %% Frontend Layer
    subgraph "Frontend Layer"
        UI["Web UI (UIMod)"]:::frontend
    end

    %% Backend Services
    subgraph "Backend Services"
        Config["Configuration Manager"]:::backend
        Core["Core Operations Module"]:::backend
        Det["Detection Module"]:::backend
        Disc["Discord Integration Module"]:::backend
        Install["Installation & Auto-Updater"]:::backend
        Sec["Security Module"]:::backend
        SSE["Server-Sent Events (SSE) Module"]:::backend
    end

    %% External Systems
    subgraph "External Systems"
        DS["Discord Service"]:::external
        GS["Game Server"]:::external
    end

    %% Deployment Layer
    subgraph "Deployment"
        Deploy["Containerization & Deployment"]:::deployment
    end

    %% Connections between layers
    UI -->|"sendsCommands"| Core
    Core -->|"loadsConfig"| Config
    Config -->|"providesSecrets"| Sec
    Core -->|"monitorsEvents"| Det
    Core -->|"executesUpdates"| Install
    Core -->|"enforcesSecurity"| Sec
    Core -->|"managesProcesses"| GS
    Core -->|"pushesStreams"| SSE
    SSE -->|"realTimeUpdates"| UI
    Disc <-->|"botCommands"| DS
    Deploy -->|"runsServices"| Core

    %% Styling classes
    classDef frontend fill:#f9e6ff,stroke:#8a2be2,stroke-width:2px;
    classDef backend fill:#cce5ff,stroke:#00509e,stroke-width:2px;
    classDef external fill:#d4edda,stroke:#1b5e20,stroke-width:2px;
    classDef deployment fill:#fff3cd,stroke:#856404,stroke-width:2px;

    %% Click Events for Component Mapping
    click UI "https://github.com/jacksonthemaster/stationeersserverui/blob/main/UIMod/index.html"
    click Config "https://github.com/jacksonthemaster/stationeersserverui/blob/main/src/config/config.go"
    click Core "https://github.com/jacksonthemaster/stationeersserverui/blob/main/src/core/index.go"
    click Det "https://github.com/jacksonthemaster/stationeersserverui/blob/main/src/detection/detector.go"
    click Disc "https://github.com/jacksonthemaster/stationeersserverui/blob/main/src/discord/discord.go"
    click Install "https://github.com/jacksonthemaster/stationeersserverui/blob/main/src/install/install.go"
    click Sec "https://github.com/jacksonthemaster/stationeersserverui/blob/main/src/security/auth.go"
    click SSE "https://github.com/jacksonthemaster/stationeersserverui/blob/main/src/ssestream/ssemanager.go"
    click Deploy "https://github.com/jacksonthemaster/stationeersserverui/tree/main/Dockerfile"
```

## 🧩 Core Modules

### 📝 Configuration Manager (`src/config`)

| Aspect | Details |
|--------|---------|
| **Responsibilities** | • Centralized configuration<br>• Secrets handling<br>• Environment variable integration |
| **Key Files** | • `config.go`: Main configuration structure<br>• `secrets.go`: Sensitive data handling |
| **Key Features** | • JSON configuration with env overrides<br>• Automatic JWT key generation<br>• Config validation and defaults<br>• Debug mode logging |

### ⚙️ Core Operations (`src/core`)

| Aspect | Details |
|--------|---------|
| **Responsibilities** | • Server process management<br>• Backup handling<br>• Configuration API endpoints<br>• HTTP server setup |
| **Key Files** | • `processmanagement.go`: Process control<br>• `backups.go`: Backup management<br>• `configuration.go`: API handlers<br>• `serverlog.go`: Log streaming |
| **Key Features** | • Cross-platform process management<br>• Intelligent backup rotation<br>• Configuration persistence<br>• Server argument building |

### 🔍 Detection Module (`src/detection`)

| Aspect | Details |
|--------|---------|
| **Responsibilities** | • Real-time log analysis<br>• Event detection and classification<br>• Custom pattern management |
| **Key Files** | • `detector.go`: Core detection engine<br>• `handlers.go`: Default event handlers<br>• `customdetections.go`: User-defined patterns<br>• `logstream.go`: Log processing pipeline |
| **Key Features** | • Regex and keyword matching<br>• Custom detection rules<br>• Event classification system<br>• Extensible handler architecture |

### 🤖 Discord Integration (`src/discord`)

| Aspect | Details |
|--------|---------|
| **Responsibilities** | • Discord bot management<br>• Command processing<br>• Status updates<br>• Reaction-based controls |
| **Key Files** | • `discord.go`: Bot initialization<br>• `handleCommands.go`: Command processing<br>• `reactControl.go`: Reaction interactions<br>• `sendMessage.go`: Message distribution |
| **Key Features** | • Rich Discord integration<br>• Interactive control panel<br>• Real-time status updates<br>• Comprehensive command set |

### 📦 Installation & Auto-Updater (`src/install`)

| Aspect | Details |
|--------|---------|
| **Responsibilities** | • Initial setup<br>• SteamCMD integration<br>• Dependency management |
| **Key Files** | • `install.go`: Main installation logic<br>• `steamcmd.go`: SteamCMD wrapper<br>• `steamcmd-helper.go`: SteamCMD utilities |
| **Key Features** | • Automatic SteamCMD installation<br>• Cross-platform support<br>• Game server updates<br>• Dependency checking |

### 🔐 Security Module (`src/security`)

| Aspect | Details |
|--------|---------|
| **Responsibilities** | • Authentication<br>• Authorization<br>• TLS management |
| **Key Files** | • `auth.go`: JWT-based authentication<br>• `tls.go`: Certificate management |
| **Key Features** | • JWT authentication<br>• Secure cookie handling<br>• Automatic TLS certificate generation<br>• Role-based access control |

### 📡 SSE Module (`src/ssestream`)

| Aspect | Details |
|--------|---------|
| **Responsibilities** | • Real-time event streaming<br>• Connection management<br>• Message broadcasting |
| **Key Files** | • `ssemanager.go`: Core SSE implementation<br>• `sseutils.go`: Utility functions |
| **Key Features** | • Efficient message broadcasting<br>• Connection limits<br>• Non-blocking design<br>• Multiple stream types |

## 🖥️ Frontend Layer (UIMod)

The web interface provides a user-friendly management console with:

- HTML/CSS/JS admin interface
- Configuration pages for server settings
- Detection manager for custom patterns
- Real-time console via SSE

## 👨‍💻 Development Practices

- **Error Handling**: Comprehensive error checking and recovery
- **Logging**: Verbose logging in debug mode
- **Concurrency**: Careful use of mutexes for shared state
- **Documentation**: Extensive code comments
- **Testing**: Important areas have debug modes

## 🚀 Getting Started for Developers

### Prerequisites
- Go
- Git
- 10gb Hard disk space

### Setup
1. Clone the repository
2. Run `go mod tidy` to install dependencies
4. Build the application with `go run ./build.go`

## 🛠️ Common Development Tasks

### Adding a New Detection Pattern
```
1. Add to detection.DefaultHandlers()
2. Define in detection.EventType
3. Add regex pattern in detector.go
```

### Adding a New API Endpoint
```
1. Add route in main.go
2. Create http handler in core package
3. Add frontend integration if possible - all features should be available on the UI.
```

### Extending Discord Functionality (Legacy)
```
1. Add command handler in handleCommands.go
2. Define new reaction in reactControl.go
3. Add message formatting if needed
```

## ⚡ Performance Considerations

| Area | Consideration |
|------|---------------|
| **Log Processing** | Heavy regex can impact performance |
| **Discord Rate Limits** | Message batching implemented |
| **Backup Operations** | File operations are async where possible |

## 🔒 Security Considerations

| Area | Implementation |
|------|---------------|
| **Authentication** | JWT with configurable expiration |
| **TLS** | Auto-generated certs with 90-day validity |
| **Secrets** | Environment variable fallbacks |
| **Input Validation** | Critical for commands and config |

## 🔮 Future Development Areas

- Advanced backup retention strategies
- rebuild Discord integration based on Detector (has own detection logic from v2, detector was rebuild generalized based on discord code in v4)

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| **SteamCMD Failures** | Check dependencies in Wiki |
| **Authentication Problems** | Verify JWT key and your cookie settings |
| **Backup Issues** | Check filesystem permissions and folders. |

---

*For specific implementation details, refer to the inline code comments and the user wiki for end-user documentation.* 
*Alternatively, create an issue and I will be more than happy to help.* 
