## Configuration UI

### Configuring the Server

On the UI, you will find a *Config* Button. Pressing it opens a screen where you can edit the Gameserver Parameters to your liking. The Config File Section explains the values, if in question about them!

## Recommended Server Parameters

For a typical multiplayer server, consider the following parameters from the UI:

- `ServerName`: Set your server's name
- `Save File Name`: Your Save Name, optionally with a World name to generate
- `ServerPassword`: Set a password if you want a private server
- `ServerMaxPlayers`: Set the maximum number of concurrent players
- `AutoSave`: Enable automatic saving
- `SaveInterval`: Set the interval between automatic saves, eg. 300.


## Configuration File (config.json)

### Structure
The `config.json` file is the backbone of the server configuration, storing all settings in a JSON format. Below is a detailed breakdown of its fields:

- **discordToken**: Discord bot token for integration.
- **controlChannelID**: Discord channel ID for control commands.
- **statusChannelID**: Discord channel ID for server status updates.
- **connectionListChannelID**: Discord channel ID for connection logs.
- **logChannelID**: Discord channel ID for general logs.
- **saveChannelID**: Discord channel ID for save notifications.
- **controlPanelChannelID**: Discord channel ID for control panel.
- **DiscordCharBufferSize**: Buffer size for Discord messages, in Characters (e.g., `1000`).
- **blackListFilePath**: Path to banlist (blacklist) file (e.g., `./Blacklist.txt`).
- **isDiscordEnabled**: Enables Discord integration (`true`/`false`).
- **errorChannelID**: Discord channel ID for error logs.
- **gameBranch**: Game branch to use (e.g., `public`).
- **ServerName**: Name displayed in server list.
- **SaveInfo**: Save folder name and optional world type (e.g., `Moon Moon`).
- **ServerMaxPlayers**: Maximum number of players (e.g., `2`).
- **ServerPassword**: Password for server access (empty for none).
- **ServerAuthSecret**: Authentication secret (optional).
- **AdminPassword**: Admin password (currently non-functional).
- **GamePort**: Port for gameplay (default: `27500`).
- **UpdatePort**: Port for updates (default: `27015`).
- **UPNPEnabled**: Enables UPNP port forwarding (`true`/`false`).
- **AutoSave**: Enables autosaving (`true`/`false`).
- **SaveInterval**: Autosave interval in seconds (e.g., `300`).
- **AutoPauseServer**: Pauses server when empty (`true`/`false`).
- **LocalIpAddress**: IP to bind to (e.g., `0.0.0.0`).
- **StartLocalHost**: Limits to local network (`true`/`false`).
- **ServerVisible**: Makes server public (`true`/`false`).
- **UseSteamP2P**: Enables Steam P2P (`true`/`false`).
- **ExePath**: Path to server executable (not editable in UI).
- **AdditionalParams**: Extra parameters in key-value format.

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
  "LocalIpAddress": "0.0.0.0",
  "StartLocalHost": true,
  "ServerVisible": true,
  "UseSteamP2P": true,
  "ExePath": "",
  ""
}
```
### Additional Parameters

You can also customize your server even further by adding parameters in the **Additional Parameters** field, both from the Json or the UI. These parameters allow you to control even more aspects of the game, from weird graphics stuff to experimental unity server configuration.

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