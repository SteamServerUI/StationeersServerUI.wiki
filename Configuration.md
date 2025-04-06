## Configuration UI

### Configuring the Interface & Gameserver

The server's user interface (UI) provides an intuitive way to adjust settings without directly editing the configuration file. To access it:

1. Launch the server application.
2. Locate and click the **Config** button on the main screen.
3. A configuration window will appear, allowing you to modify key server parameters.

For detailed explanations of each parameter, refer to the **Configuration File (config.json)** section below. If you're unsure about a setting, the UI includes tooltips or descriptions for most fields.

## Recommended Server Parameters

For a typical multiplayer server, consider the following parameters from the UI:

- `ServerName`: Set your server's name
- `Save File Name / Save Info`: Your Save Name, optionally with a World name to generate (field was renamed from `Save File Name` to `Save Info` in v4.1.12)
- `ServerPassword`: Set a password if you want a private server
- `ServerMaxPlayers`: Set the maximum number of concurrent players
- `AutoSave`: Enable automatic saving
- `SaveInterval`: Set the interval between automatic saves, eg. 300.


## Configuration File (config.json)

### Structure
The `config.json` file is the backbone of the server configuration, storing all settings in a JSON format. Below is a detailed breakdown of its fields:

| Field Name              | Type   | Description                                      | Example Value              | JSON Field Must Exist | Value Required | Default Value          |
|-------------------------|--------|--------------------------------------------------|----------------------------|-----------------------|----------------|-----------------------|
| **Discord Integration** |        |                                                  |                            |                       |                |                       |
| discordToken            | string | Bot token for Discord integration.               | "123456789012345678"      | Yes                   | No             | ""                    |
| controlChannelID        | string | Discord channel ID for control commands.         | "123456789012345678"      | Yes                   | No             | ""                    |
| statusChannelID         | string | Channel ID for server status updates.            | "123456789012345678"      | Yes                   | No             | ""                    |
| connectionListChannelID | string | Channel ID for player connection logs.           | "123456789012345678"      | Yes                   | No             | ""                    |
| logChannelID            | string | Channel ID for general server logs.              | "123456789012345678"      | Yes                   | No             | ""                    |
| saveChannelID           | string | Channel ID for save notifications.               | "123456789012345678"      | Yes                   | No             | ""                    |
| controlPanelChannelID   | string | Channel ID for interactive control panel.        | "123456789012345678"      | Yes                   | No             | ""                    |
| DiscordCharBufferSize   | int    | Buffer size (characters) for Discord messages.   | 1000                      | Yes                   | No             | 1000                  |
| blackListFilePath       | string | File path to the banlist (blacklist).            | "./Blacklist.txt"         | Yes                   | Yes            | "./Blacklist.txt"     |
| isDiscordEnabled        | bool   | Enables/disables Discord integration.            | false                     | Yes                   | No (fallback)  | false                 |
| errorChannelID          | string | Channel ID for error logs.                       | "123456789012345678"      | Yes                   | No             | ""                    |
| **Game Settings**       |        |                                                  |                            |                       |                |                       |
| gameBranch              | string | Game branch to run (e.g., "public" or "beta").   | "public"                  | Yes                   | No (fallback)  | "public"              |
| ServerName              | string | Name displayed in server list.                   | "StationeersServerWithUI" | Yes                   | No (default)   | "StationeersServerWithUI" |
| SaveInfo                | string | Save folder name, optionally with world type.    | "Moon Moon" or "Moon"     | Yes                   | No (default)   | "Moon Moon"                    |
| ServerMaxPlayers        | string | Maximum number of players allowed.               | "2"                       | Yes                   | No (default)   | "2"                   |
| ServerPassword          | string | Password for server access (empty for none).     | ""                        | Yes                   | No (default)   | ""                    |
| ServerAuthSecret        | string | Secret key for server authentication (optional). | ""                        | Yes                   | No (default)   | ""                    |
| AdminPassword           | string | Admin password (currently non-functional).       | ""                        | Yes                   | No (default)   | ""                    |
| GamePort                | string | Port for gameplay traffic.                       | "27016"                   | Yes                   | No (default)   | "27016"               |
| UpdatePort              | string | Port for server updates.                         | "27017"                   | Yes                   | No (default)   | "27017"               |
| UPNPEnabled             | bool   | Enables UPNP for automatic port forwarding.      | false                     | Yes                   | No (default)   | false                 |
| LocalIpAddress          | string | IP address to bind server to. Required on Linux. | "0.0.0.0"                 | Yes                   | On Linux Yes   | "0.0.0.0"             |
| StartLocalHost          | bool   | Restricts server to local network.               | true                      | Yes                   | No (default)   | true                  |
| ServerVisible           | bool   | Makes server visible in public listings.         | true                      | Yes                   | No (default)   | true                  |
| UseSteamP2P             | bool   | Enables Steam Peer-to-Peer networking.           | true                      | Yes                   | No (default)   | true                  |
| AutoSave                | bool   | Enables automatic saving.                        | true                      | Yes                   | No (default)   | true                  |
| SaveInterval            | string | Interval between autosaves in seconds.           | "300"                     | Yes                   | No (default)   | "300"                 |
| AutoPauseServer         | bool   | Pauses server when no players are connected.     | true                      | Yes                   | No (default)   | true                  |
| **Miscellaneous**       |        |                                                  |                            |                       |                |                       |
| ExePath                 | string | Path to server executable (not editable in UI).  | ""                        | Yes                   | No (automatically set) | ""            |
| AdditionalParams        | string | Extra command-line parameters (key-value).       | ""                        | Yes                   | No             | ""                    |
| Username                | string | Username for authentication (optional).          | ""                        | No                    | No (fallback)  | ""                    |
| Password                | string | Password for authentication (optional).          | ""                        | No                    | No (fallback)  | ""                    |
| JwtKey                  | string | JWT key for authentication (optional).           | ""                        | No                    | No (fallback -> generate) | ""         |
| AuthTokenLifetime       | int    | Lifetime of auth token in Minutes (optional).    | 0                         | No                    | No (fallback)  | 1440 (24h)                     |
| Debug                   | bool   | Enables debug mode (optional, default false).    | false                     | No                    | No             | false                 |
| IsUpdateEnabled       | bool   | Enables Auto Updater (optional, default false).    | false                     | No                    | No             | false                 |
| CreateSSUILogFile     | bool   | Enables log file writing (optional, default false).    | false                     | No                    | No             | false                 |
| LogLevel     | int | Sets the log level.    | 20   | No                    | No             | 20 (INFO) |

No (fallback) means the value will be set automatically if not specified in the config.json file.
No (default) means **Stationeers** will use the default value if not specified in the config.json file.

#### Logging Configuration

- **LogLevel:** Sets the logging severity level. Options: Debug, Info, Error. Default: Info.
- **CreateSSUILogFile:** Enables logging to a file located at `./UIMod/ssui.log`. Default: false.

#### Backup Configuration

- **BackupRetention:** Specifies the number of backups to retain.
- **BackupDirectory:** Sets the directory where backups are stored.
- **BackupDirectory:** Sets the directory where backups are stored.
- **BackupDirectory:** Sets the directory where backups are stored.
- **BackupDirectory:** Sets the directory where backups are stored.

	BackupKeepLastN         int    `json:"backupKeepLastN"`
	IsCleanupEnabled        bool   `json:"isCleanupEnabled"`
	BackupKeepDailyFor      int    `json:"backupKeepDailyFor"`
	BackupKeepWeeklyFor     int    `json:"backupKeepWeeklyFor"`
	BackupKeepMonthlyFor    int    `json:"backupKeepMonthlyFor"`
	BackupCleanupInterval   int    `json:"backupCleanupInterval"`
	BackupWaitTime          int    `json:"backupWaitTime"`

#### Update Configuration

- **IsUpdateEnabled:** Enables or disables automatic executable update checks. If enabled, this downloads a newer release from GitHub if there is one. Default: false.

### Example
Below is a sample `config.json` file:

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
  "errorChannelID": "ChangeMe",
  "gameBranch": "public",
  "ServerName": "StationeersServerWithUI",
  "SaveInfo": "Moon Moon",
  "ServerMaxPlayers": "2",
  "ServerPassword": "",
  "ServerAuthSecret": "",
  "AdminPassword": "",
  "GamePort": "27016",
  "UpdatePort": "27017",
  "UPNPEnabled": false,
  "AutoSave": true,
  "SaveInterval": "300",
  "AutoPauseServer": true,
  "LocalIpAddress": "",
  "StartLocalHost": true,
  "ServerVisible": true,
  "UseSteamP2P": true,
  "ExePath": "",
}
```

### Additional Parameters (Gameserver)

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

