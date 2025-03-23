StationeersServerUI provides a user-friendly web interface for managing your server. Here's how to use it effectively.

## Accessing the Interface

- Open your web browser
- Navigate to `http://<IP-OF-YOUR-SERVER>:8080`
  - Replace `<IP-OF-YOUR-SERVER>` with the local IP address of your server

## Main Controls

The main page provides these core functions:

- **Start Server**: Launches the Stationeers server
- **Stop Server**: Gracefully shuts down the server
- **Console Output**: View real-time server output directly in the browser
- **Navigation**: Access to the Configuration, Backup Management, and Further Setup pages

## Managing Configurations

Click on the **Game Server Config** button to access server settings:

- **Save File Name**: Set the name of your save folder
- **Additional Parameters**: Customize server behavior with additional parameters
- **Apply Changes**: Save your configuration settings

## Backup Management

The **Backups** section provides tools for managing your server backups:

- **List Backups**: View all available backups for the specified save
- **Restore Backup**: Select and restore a specific backup
- **Auto-Cleanup**: System automatically deletes backups older than 2 days _(more functionality here was planned, but halted. This should be optional.)_

## Discord Setup

This page contains advanced configuration options:

- **Discord Integration**: Configure the Discord bot connection
- **Discord Channel IDs**: Set up Discord channel integrations

## Tips for Effective Use

- **Monitor Console**: Keep an eye on the console output for errors or player activity
- **Configuration Changes**: Most configuration changes require a gameserver restart to take effect
- **Resource Monitoring**: Watch your system resources, especially with larger server instances

## Next Steps

- [First-Time Setup](First-Time-Setup) - Configure your server for first use
- [Discord Integration](Discord-Integration) - Set up Discord integration for remote management
- [Security Considerations](Security-Considerations) - Important security notes
