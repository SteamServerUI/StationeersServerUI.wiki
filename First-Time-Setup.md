# First-Time Setup Guide

This guide walks you through configuring and launching your Stationeers Server UI for the first time after you've completed the [Installation](Installation) process.

## Prerequisites

- You've downloaded and installed the Stationeers Dedicated Server Control software
- You can access the WebUI at `https://[server-ip]:8443`
- (If you're having trouble with the login credentials, check the [Security Considerations](Security-Considerations) page)

## Detailed Setup Process

### 1. Prepare Your Game World

You have two options for setting up a game world:

#### Option A: Create a New World

You can create a fresh world directly from the server:

- Think of a name for your new world like `MyBase` and keep it in your head for now
- The server will automatically generate a new world with this name when you start it for the first time.

#### Option B: Use an Existing Save File

If you already have a Stationeers world you want to use:

- Locate your existing Stationeers save folder (typically found in `Documents\My Games\Stationeers\saves` on Windows)
- Copy the entire save folder into the `/saves` directory created during installation
- Make sure the first letter of your Save foler name is capitalized and **has no spaces** (`MyBase` instead of `mybase` or `stationeers euroa base`)
- Make note of the exact folder name as you'll need it in the configuration step

### 2. Configure Your Server Through the WebUI

1. **Access the WebUI**
   - Open your web browser and navigate to `https://[server-ip]:8443`
   - Enter your credentials or the defaults (found on the [Security Considerations](Security-Considerations) page)
   - After Successfull login, you'll see the main dashboard. Get used to the layout, have a look around.

2. **Navigate to Configuration**
   - Click on the **Config** button in the navigation menu
   - This opens the server configuration page with multiple settings and options.

3. **Essential Configuration Settings**
   - **Required fields** Generally, all fields are optional, but some are required to start the server and be able to connect to it successfully.
   - **Save File Name**: Enter the exact name of your save folder (case-sensitive)
     - If using an existing save, this must match your folder name exactly
     - The first letter of your Save foler name must be capitalized and **have no spaces** (`MyBase` instead of `mybase` or `stationeers euroa base`) for Stationeers to recognize it.
     - If creating a new world, enter your desired world type after the save name (e.g., `MyBase Moon`)
     - Choose from Moon, Mars, Europa, etc. [About World Types (Stationeers Wiki)](https://stationeers-wiki.com/Dedicated_Server_Guide)
   - **Server Name**: Set a name for your server as it will appear in the server browser. Accepts Spaces.
   - **Max Players**: Set the maximum number of concurrent players allowed
   - **Server Password**: Optional password protection for your server
   - **Local IP Address**: Set the IP address to bind to.(e.g `192.168.10.10`) REQUIRED for Linux, recommended for Windows.
   - See [Configuration](Configuration) for more information.

5. **Save Your Configuration**
   - After making your changes, click the **Save** button
   - Your settings will be applied without requiring a restart of the control software. 
   - If you enabled Discord, you will need to restart the software to establish the connection.

### 3. Start Your Server

1. **Return to Dashboard**
   - Click the **Back** button to return to the main interface

2. **Launch the Server**
   - Click the **Start Server** button
   - The server will initialize and load your world
   - You can monitor startup progress in the real-time console output display or event steam console.

3. **Verify Server Status**
   - Watch for the "Server started successfully" message in the console
   - The server should now be visible in the Stationeers server browser in-game

### 4. Connect to Your Server

1. **From the Same Network**:
   - Launch Stationeers
   - Go to Join Game
   - Your server should appear in the list (if not, use Direct Connect)

2. **From Outside Your Network**:
   - Make sure you've set up port forwarding on your router for selected ports (TCP)
     - If you want others to access the server UI or the gameserver, you'll need to adjust your Windows Firewall settings as well:
     - Go to **Control Panel > System and Security > Windows Defender Firewall**.
     - Click on **Advanced settings**.
     - Select **Inbound Rules** and click on **New Rule...**.
     - Choose **Port** and click **Next**.
     - For the gameserver, select **TCP** and enter `27016, 27017` or the ports you configured in the **Specific local ports** field.
     - For the WebUI (This Software), select **TCP** and enter `8443` in the **Specific local ports** field.
     - Click **Next**.
     - Choose **Allow the connection** and click **Next**.
     - Select the network profiles of your choice (Domain, Private, Public) and click **Next**.
     - Name the rule (e.g., "Stationeers Server Ports") and click **Finish**.
   - **Note:** Depending on your network setup, you may need to configure port forwarding on your router to allow external connections. Please refer to your router's documentation for instructions.

## Troubleshooting Common Issues

### Server Won't Start

- Check the console output on the UI and the CLI for error messages
- Verify the save file name matches exactly (including capitalization)
- Ensure you have sufficient disk space, CPU power, and RAM available
- Try deleting the UIMod folder andrestarting the control software, enabling a redownload of the UIMod files.

### Can't Connect to Server

- Set the Local IP Address to the correct IP address for your server.
- Verify the server is registered with [RocketNet's backend](http://40.82.200.175:8081/List)
- For local network: Make sure your firewall allows connections to selected ports
- For external connections: Verify your port forwarding is set up correctly
- Check if the server has a password that players need to enter

### World Generation Failed

- Try using "Moon Moon" as the save name.
- Ensure you have the latest version of the control software
- Read the logs for more information.
- Open an issue on the [GitHub Issues](https://github.com/jacksonthemaster/StationeersServerUI/issues) page.

## Next Steps

After completing your initial setup, consider exploring these additional features:

- [Web Interface Guide](Web-Interface) - Learn all the features of the web control panel
- [Discord Integration](Discord-Integration) - Set up Discord notifications and remote control
- [Server Backup](Server-Backup) - Configure automated backups of your world
- [Mod Support](Mod-Support) - Learn how to add and manage mods on your server
- [Advanced Configuration](Advanced-Configuration) - Fine-tune your server for optimal performance
