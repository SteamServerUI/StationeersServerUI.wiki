StationeersServerUI offers comprehensive Discord integration, allowing you to monitor and manage your server directly from Discord.

## Features

### Real-Time Monitoring

- View server status and console output directly in Discord
- Receive notifications for server events such as:
  - Player connections/disconnections
  - Exceptions and errors
  - Server status changes

### Server Management Commands

- Start, stop, and restart the server
- Restore backups
- Ban and unban players by their Steam ID
- Update server files (currently supports the stable branch only)

### Access Control

- Utilize Discord's role system for granular access control
- Restrict server management commands to specific roles

## Discord Notifications

The bot can send notifications for the following events:

- **Server Ready:** Notifies when the server status changes to ready
- **Player Connection/Disconnection:** Alerts when a player connects or disconnects
- **Exceptions and Errors:** Sends notifications when exceptions or errors are detected
- **Player List:** Provides a table of connected players and their Steam IDs

## Setup Instructions

1. **Create a Discord Bot**

   - Follow the instructions on [Discord's Developer Portal](https://discord.com/developers/applications) to create a new bot
   - Add the bot to your Discord server

2. **Obtain the Bot Token**

   - In the bot settings, under the **Bot** tab, copy the **Token**
   - Keep this token secure

3. **Configure the Bot in the Server Control UI**

   - In the web interface, click on the **Config** button
   - Enter the bot's token in the **Discord Token** field
   - Create a Discord Server if not already done
   - Create the following Discord channels:
     - Server Control Channel (for commands)
     - Server Status Channel
     - Server Log Channel
     - Control Panel Channel
     - Error Channel

   - Input the **Channel IDs** on the Further Setup Page:
     - **Server Control Channel ID**: For sending commands to the bot
     - **Server Status Channel ID**: For receiving server status notifications
     - **Server Log Channel ID**: For viewing real-time console output
     - **Control Panel Channel ID**: For the Control Panel
     - **Error Channel ID**: For the Error Channel
     - **Same Channel**: While you could use the same channel for all streams, I highly discourage you to do so.



   > **Note:** To get a channel's ID, right-click on the channel in Discord and select **Copy ID**

4. **Enable Discord Integration**

   - On the **Discord *Config* page, check the **Discord Enabled** checkbox.

5. **Restart the Application**

   - Close the application and run the executable again to apply the changes

## Discord Commands

| Command                       | Description                                                         |
|-------------------------------|---------------------------------------------------------------------|
| `!start`                      | Starts the server                                                  |
| `!stop`                       | Stops the server                                                   |
| `!restore:<backup_index>`     | Restores a backup at the specified index                           |
| `!list:<number/all>`          | Lists recent backups (defaults to 5 if number not specified)       |
| `!ban:<SteamID>`              | Bans a player by their SteamID                                     |
| `!unban:<SteamID>`            | Unbans a player by their SteamID                                   |
| `!update`                     | Updates the server files if a game update is available             |
| `!help`                       | Displays help information for the bot commands                     |

## Next Steps

- [Web Interface](Web-Interface) - Learn how to use the web interface
- [Security Considerations](Security-Considerations) - Important security notes
