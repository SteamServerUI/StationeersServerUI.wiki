This document explains the various configuration options available for Stationeers Server UI. Configuration can be handled through three different methods, applied in the following order of precedence:

1. Environment variables (highest priority)
2. `config.json` file (middle priority)
3. Default values (lowest priority)

## Configuration UI

### Configuring the Interface & Gameserver

The server's user interface (UI) provides an intuitive way to adjust settings without directly editing the configuration file. To access it:

1. Launch the server application.
2. Locate and click the **Config** button on the main screen.
3. A configuration window will appear, allowing you to modify key server parameters.

For detailed explanations of each parameter, refer to the **Configuration Reference** section below. If you're unsure about a setting, the UI includes tooltips or descriptions for most fields.

## Recommended Server Parameters

For a typical multiplayer server, consider the following parameters:

- `ServerName`: Set your server's name
- `Save Info`: Your Save Name, optionally with a World name to generate
- `ServerPassword`: Set a password if you want a private server
- `ServerMaxPlayers`: Set the maximum number of concurrent players
- `AutoSave`: Enable automatic saving
- `SaveInterval`: Set the interval between automatic saves, e.g. 300 seconds

## Configuration Methods

### Environment Variables

All configuration options can now be set using environment variables. This is particularly useful for containerized deployments or when you want to override configuration without modifying the `config.json` file.

Environment variable names are uppercase with underscores separating words, corresponding to their JSON counterparts. For example:
- `discordToken` in JSON becomes `DISCORD_TOKEN` as an environment variable
- `ServerMaxPlayers` in JSON becomes `SERVER_MAX_PLAYERS` as an environment variable

### Configuration File (config.json)

The `config.json` file stores all settings in JSON format and is located at `./UIMod/config.json`. Changes to this file will be applied upon server restart.

### Default Values

If a configuration value is not specified in either environment variables or the `config.json` file, a default value will be used.

## Configuration Reference

The following table provides a detailed breakdown of all available configuration options:

| Field Name | Environment Variable | Type | Description | Default Value |
|------------|---------------------|------|-------------|---------------|
| **Discord Integration** ||||
| discordToken | DISCORD_TOKEN | string | Bot token for Discord integration | "" |
| controlChannelID | CONTROL_CHANNEL_ID | string | Discord channel ID for control commands | "" |
| statusChannelID | STATUS_CHANNEL_ID | string | Channel ID for server status updates | "" |
| connectionListChannelID | CONNECTION_LIST_CHANNEL_ID | string | Channel ID for player connection logs | "" |
| logChannelID | LOG_CHANNEL_ID | string | Channel ID for general server logs | "" |
| saveChannelID | SAVE_CHANNEL_ID | string | Channel ID for save notifications | "" |
| controlPanelChannelID | CONTROL_PANEL_CHANNEL_ID | string | Channel ID for interactive control panel | "" |
| DiscordCharBufferSize | DISCORD_CHAR_BUFFER_SIZE | int | Buffer size (characters) for Discord messages | 1000 |
| blackListFilePath | BLACKLIST_FILE_PATH | string | File path to the banlist | "" |
| isDiscordEnabled | IS_DISCORD_ENABLED | bool | Enables/disables Discord integration | false |
| errorChannelID | ERROR_CHANNEL_ID | string | Channel ID for error logs | "" |
| **Backup Configuration** ||||
| backupKeepLastN | BACKUP_KEEP_LAST_N | int | Number of last backups to retain | 0 |
| isCleanupEnabled | IS_CLEANUP_ENABLED | bool | Enables cleanup of backups | false |
| backupKeepDailyFor | BACKUP_KEEP_DAILY_FOR | int | Hours to keep daily backups | 24 |
| backupKeepWeeklyFor | BACKUP_KEEP_WEEKLY_FOR | int | Hours to keep weekly backups | 168 |
| backupKeepMonthlyFor | BACKUP_KEEP_MONTHLY_FOR | int | Hours to keep monthly backups | 730 |
| backupCleanupInterval | BACKUP_CLEANUP_INTERVAL | int | Hours between cleanup operations | 730 |
| backupWaitTime | BACKUP_WAIT_TIME | int | Seconds to wait before copying backups to Safebackups | 30 |
| **Game Settings** ||||
| gameBranch | GAME_BRANCH | string | Game branch to run (e.g., "public" or "beta") | "public" |
| ServerName | SERVER_NAME | string | Name displayed in server list | "" |
| SaveInfo | SAVE_INFO | string | Save folder name, optionally with world type | "Moon Moon" |
| ServerMaxPlayers | SERVER_MAX_PLAYERS | string | Maximum number of players allowed | "" |
| ServerPassword | SERVER_PASSWORD | string | Password for server access | "" |
| ServerAuthSecret | SERVER_AUTH_SECRET | string | Secret key for server authentication | "" |
| AdminPassword | ADMIN_PASSWORD | string | Admin password | "" |
| GamePort | GAME_PORT | string | Port for gameplay traffic | "" |
| UpdatePort | UPDATE_PORT | string | Port for server updates | "" |
| UPNPEnabled | UPNP_ENABLED | bool | Enables UPNP for automatic port forwarding | false |
| AutoSave | AUTO_SAVE | bool | Enables automatic saving | false |
| SaveInterval | SAVE_INTERVAL | string | Interval between autosaves in seconds | "" |
| AutoPauseServer | AUTO_PAUSE_SERVER | bool | Pauses server when no players are connected | false |
| LocalIpAddress | LOCAL_IP_ADDRESS | string | IP address to bind server to (required on Linux) | "" |
| StartLocalHost | START_LOCAL_HOST | bool | Restricts server to local network | false |
| ServerVisible | SERVER_VISIBLE | bool | Makes server visible in public listings | false |
| UseSteamP2P | USE_STEAM_P2P | bool | Enables Steam Peer-to-Peer networking | false |
| **Server UI Settings** ||||
| ExePath | EXE_PATH | string | Path to server executable | (platform-dependent) |
| AdditionalParams | ADDITIONAL_PARAMS | string | Extra command-line parameters | "" |
| Username | SSUI_USERNAME | string | Username for UI authentication | "admin" |
| Password | SSUI_PASSWORD | string | Password for UI authentication | "password" |
| JwtKey | SSUI_JWT_KEY | string | JWT key for authentication | (auto-generated) |
| AuthTokenLifetime | SSUI_AUTH_TOKEN_LIFETIME | int | Lifetime of auth token in minutes | 1440 |
| Debug | DEBUG | bool | Enables debug mode | false |
| CreateSSUILogFile | CREATE_SSUI_LOGFILE | bool | Enables log file writing | false |
| LogLevel | LOG_LEVEL | int | Sets the log level | 20 |
| IsUpdateEnabled | IS_UPDATE_ENABLED | bool | Enables Auto Updater | false |

### Field Details

#### Logging Configuration

- **LogLevel:** Sets the logging severity level:
  - 10: Debug
  - 20: Info (Default)
  - 30: Warn
  - 40: Error

- **CreateSSUILogFile:** When enabled, logs UI operations to `./UIMod/ssui.log`. Default: false.

**Note:** Gameserver logs are only saved to a file on Linux systems, where `debug.log` is written by the gameserver.

#### Backup Configuration

- **BackupKeepLastN:** Specifies the number of most recent backups to keep.
- **IsCleanupEnabled:** When true, enables automatic cleanup of the Backups and Safebackups folders.
- **BackupKeepDailyFor:** Retention period in hours for daily backups.
- **BackupKeepWeeklyFor:** Retention period in hours for weekly backups.
- **BackupKeepMonthlyFor:** Retention period in hours for monthly backups.
- **BackupCleanupInterval:** Hours between backup cleanup operations.
- **BackupWaitTime:** Seconds to wait before copying backup groups to the Safebackups folder.

#### Update Configuration

- **IsUpdateEnabled:** When true, automatically checks for and downloads new executable updates from GitHub. Default: false.

### Save Info Format

The `SaveInfo` parameter has a special format that affects how the world is generated:
- Single word (e.g., "Moon"): Uses only the save name
- Two words (e.g., "Moon Moon"): First word is the save name, second is the world type

When this parameter is processed, the system automatically sets:
- `WorldName`: The first part of SaveInfo
- `BackupWorldName`: The second part of SaveInfo (if provided)

## Example Configuration

### Example JSON Configuration

```json
{
  "discordToken": "",
  "controlChannelID": "",
  "statusChannelID": "",
  "connectionListChannelID": "",
  "logChannelID": "",
  "saveChannelID": "",
  "controlPanelChannelID": "",
  "DiscordCharBufferSize": 1000,
  "blackListFilePath": "./Blacklist.txt",
  "isDiscordEnabled": false,
  "errorChannelID": "",
  "backupKeepLastN": 5,
  "isCleanupEnabled": true,
  "backupKeepDailyFor": 24,
  "backupKeepWeeklyFor": 168,
  "backupKeepMonthlyFor": 730,
  "backupCleanupInterval": 730,
  "backupWaitTime": 30,
  "gameBranch": "public",
  "ServerName": "StationeersServerWithUI",
  "SaveInfo": "Moon Moon",
  "ServerMaxPlayers": "8",
  "ServerPassword": "secret",
  "ServerAuthSecret": "",
  "AdminPassword": "",
  "GamePort": "27016",
  "UpdatePort": "27017",
  "UPNPEnabled": false,
  "AutoSave": true,
  "SaveInterval": "300",
  "AutoPauseServer": true,
  "LocalIpAddress": "0.0.0.0",
  "StartLocalHost": false,
  "ServerVisible": true,
  "UseSteamP2P": true,
  "ExePath": "",
  "AdditionalParams": "",
  "Username": "admin",
  "Password": "password",
  "JwtKey": "",
  "AuthTokenLifetime": 1440,
  "Debug": false,
  "CreateSSUILogFile": true,
  "LogLevel": 20,
  "IsUpdateEnabled": false
}
```

### Example Environment Variables Setup

```bash
# Discord Configuration
export DISCORD_TOKEN="your_discord_token"
export IS_DISCORD_ENABLED=true
export CONTROL_CHANNEL_ID="123456789012345678"

# Game Settings
export SERVER_NAME="My Stationeers Server"
export SAVE_INFO="Mars Mars"
export SERVER_MAX_PLAYERS="10"
export SERVER_PASSWORD="mysecretpassword"

# Backup Configuration
export BACKUP_KEEP_LAST_N=10
export IS_CLEANUP_ENABLED=true

# UI Authentication
export SSUI_USERNAME="admin"
export SSUI_PASSWORD="secureadminpassword"

# Logging
export LOG_LEVEL=10
export CREATE_SSUI_LOGFILE=true
```

## Configuration Hierarchy Process

When the server starts, it follows this process to determine the final configuration:

1. First, attempt to load `config.json` from the default location (`./UIMod/config.json`)
2. For each configuration option:
   - Check if an environment variable exists for that option
   - If it exists, use that value regardless of what's in the JSON file
   - If no environment variable exists, use the value from the JSON file
   - If neither exists, use the default value

This hierarchy allows for flexible configuration management, especially in containerized environments where environment variables are commonly used for configuration.


## Additional Parameters (Gameserver)

You can also customize your gameserver even further by adding parameters in the **Additional Parameters** field, both from the Json or the UI. These parameters allow you to control even more aspects of the game, from weird graphics stuff to experimental unity server configuration.

<details>
<summary>Click to view the full list of available parameters</summary>

- `get_Path`
- `set_Path`
- `Save`
- `Load`
- `Equals`
- `GetHashCode`
- `GetType`
- `ToString`
- `.ctor`
- `Path`
- `SettingsVersion`
- `ShowFps`
- `ShowLatency`
- `AutoSave`
- `SaveInterval`
- `SavePath`
- `HUDScale`
- `TooltipOpacity`
- `IngamePortrait`
- `ExtendedTooltips`
- `ChatFadeTimer`
- `DayLength`
- `LegacyInventory`
- `ShowSlotToolTips`
- `DeleteSkeletonOnDecay`
- `Monitor`
- `ScreenWidth`
- `ScreenHeight`
- `RefreshRate`
- `GraphicQuality`
- `TextureQuality`
- `FullScreen`
- `Vsync`
- `Shadows`
- `ShadowResolution`
- `ShadowDistance`
- `LightShadowDistance`
- `RoomControlTickSpeed`
- `ShadowNearPlaneOffset`
- `ShadowCascades`
- `ThingShadowMode`
- `ThingShadowDistanceMultiplier`
- `RenderDistance`
- `WorldOrigin`
- `Brightness`
- `FieldOfView`
- `ColorBlind`
- `ParticleQuality`
- `SoftParticles`
- `EnvironmentElements`
- `ExtendedTerrain`
- `VolumeLight`
- `PixelLightCount`
- `MaxThingLights`
- `Antialiasing`
- `FrameLock`
- `AtmosphericScattering`
- `AmbientOcclusion`
- `LensFlares`
- `ChunkRenderDistance`
- `MineableRenderDistance`
- `DisableWaterVisualizer`
- `Clouds`
- `HelmetOverlay`
- `WeatherEventQuality`
- `MasterVolume`
- `SoundVolume`
- `VoiceNotificationVolume`
- `MusicVolume`
- `InterfaceVolume`
- `VirtualVoices`
- `RealVoices`
- `UserSpeakerMode`
- `ServerName`
- `StartLocalHost`
- `ServerVisible`
- `ServerPassword`
- `AdminPassword`
- `ServerAuthSecret`
- `ServerMaxPlayers`
- `UpdatePort`
- `GamePort`
- `UPNPEnabled`
- `UseSteamP2P`
- `DisconnectTimeout`
- `NetworkDebugFrequency`
- `LocalIpAddress`
- `AutoPauseServer`
- `LanguageCode`
- `VoiceLanguageCode`
- `Voice`
- `PopupChat`
- `CameraSensitivity`
- `KeyList`
- `InvertMouse`
- `InvertMouseWheelInventory`
- `MenuLite`
- `MouseWheelZoom`
- `FirstRun`
- `VoiceNotifications`
- `CompletedTutorials`
- `CompletedScenarios`
- `DisplayHelperHints`
- `AutoExpandHelperHints`
- `VerticalMovementAxis`
- `HorizontalMovementAxis`
- `ForwardMovementAxis`
- `VerticalLookAxis`
- `HorizontalLookAxis`
- `UseCustomWorkThreadsCount`
- `MinWorkerThreads`
- `MinCompletionPortThreads`
- `MaxWorkerThreads`
- `MaxCompletionPortThreads`
- `CoroutineTimeBudget`
- `SmoothTerrain`
- `SmoothTerrainAngle`
- `ConsoleBufferSize`
- `LegacyCpu`
</details>

