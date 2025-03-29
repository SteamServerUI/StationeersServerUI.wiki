To successfully run the server for the first time, follow these steps after completing the [Installation](Installation) process. 

## Setting Up Your Server

1. **Prepare Your Save File**

   - Copy an existing Stationeers save folder into the `/saves` directory created during the installation.
   - **Alternatively, use the Save File Name field on the Config Page to Create a world on the server.**

2. **Accessing The WebUI**

   - Log in to the WebUI on https://<<server-ip>>:8443. For the default credentials and how to change them, check [Security Considerations](Security-Considerations)
   - Once connected, follow these steps:
   - In the web interface, click on the **Config** button.
   - Enter the name of your desired save **folder** in the **Save File Name** field.
   - Fill or changes other fields as you need.
   - More parameters can be added in the **Additional Parameters** field (see section below).
   - Click on the **Save Configuration** button.
   - It's **not** necessary to restart the Software to apply those changes.

3. **Start the Server**

   - Return to the main page of the web interface with the **Back to Dashboard** button.
   - Click on the **Start Server** button.
   - The server will begin to start up, and you can monitor the console output in real-time.

## Additional Parameters

You can customize your server by adding parameters in the **Additional Parameters** field. These parameters allow you to control even more aspects of the game, from weird graphics settings to experimental unity server configuration.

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

## Recommended Server Parameters

For a typical multiplayer server, consider the following parameters:

- `ServerName`: Set your server's name
- `ServerPassword`: Set a password if you want a private server
- `AdminPassword`: Set an admin password for server management
- `ServerMaxPlayers`: Set the maximum number of concurrent players
- `AutoSave`: Enable automatic saving
- `SaveInterval`: Set the interval between automatic saves, eg. 300.

## Next Steps

- [Web Interface](Web-Interface) - Learn how to use the web interface
- [Discord Integration](Discord-Integration) - Set up Discord integration for remote management
