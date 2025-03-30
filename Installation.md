# Installation

## Windows Installation

Setting up Stationeers Dedicated Server Control is designed to be straightforward. Follow these instructions to get your server up and running quickly.

## Quick Installation Instructions

1. **Download and Run the Application**

   - Download the latest release executable file from the [releases page](https://github.com/JacksonTheMaster/StationeersServerUI/releases).
   - Place it in an empty folder of your choice.
   - Run the executable. A console window will open, displaying output. Read it and Navigate to `http://<IP-OF-YOUR-SERVER>:8080`.

2. **Access the Web Interface**

   - Open your web browser.
   - Navigate to `http://<IP-OF-YOUR-SERVER>:8080`.
     - Replace `<IP-OF-YOUR-SERVER>` with the local IP address of your server. You can find this by opening Command Prompt and typing `ipconfig`.

3. **Allow External Connections (Optional)**

   - If you want others on your network to access the server UI or the gameserver, you'll need to adjust your Windows Firewall settings:
     - Go to **Control Panel > System and Security > Windows Defender Firewall**.
     - Click on **Advanced settings**.
     - Select **Inbound Rules** and click on **New Rule...**.
     - Choose **Port** and click **Next**.
     - For the gameserver, select **TCP** and enter `27015, 27016` in the **Specific local ports** field.
     - For the WebUI (This Software), select **TCP** and enter `8080` in the **Specific local ports** field.
     - Click **Next**.
     - Choose **Allow the connection** and click **Next**.
     - Select the network profiles of your choice (Domain, Private, Public) and click **Next**.
     - Name the rule (e.g., "Stationeers Server Ports") and click **Finish**.
   - **Note:** Depending on your network setup, you may need to configure port forwarding on your router to allow external connections. Please refer to your router's documentation for instructions.

## Linux Installation

For Linux users, the installation process is similar:

_(use some base image of your choise, Ubuntu and Debian have been tested)_

1. **Clone the Repository**

   ```sh
   git clone https://github.com/jacksonthemaster/StationeersServerUI.git
   cd StationeersServerUI
   ```

2. **Chmod the Executable**
_**Your version might differ**_
   ```sh
   chmod +x StationeersServerControl1.2.3_release
   ```

3. **Run the Server**
_**Your version might differ**_
   ```sh
   ./StationeersServerControl1.2.3_release
   ```

4. **VERY OPTIONAL If you run into weird issues, try this:**
_**Check and Install all sorts of possible dependencies I found while experimenting**_
   ```sh
   sudo dpkg --add-architecture i386; sudo apt update; sudo apt install bsdmainutils bzip2 jq lib32gcc-s1 lib32stdc++6 libsdl2-2.0-0:i386 libxml2-utils netcat pigz steamcmd unzip
   ```


## Next Steps

- [First-Time Setup](First-Time-Setup) - Configure your server for first use
- [Docker Guide](Docker-Guide) - For containerized deployment options
- [Web Interface](Web-Interface) - Learn how to use the web interface
