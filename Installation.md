# Installation

## Windows Installation

Setting up Stationeers Dedicated Server Control is designed to be straightforward. Follow these instructions to get your server up and running quickly.

## Quick Installation Instructions

1. **Download and Run the Application**

   - Download the latest release executable file from the [releases page](https://github.com/JacksonTheMaster/StationeersServerUI/releases).
   - Place it in an empty folder of your choice.
   - Run the executable. A console window will open, displaying output. Read it and Navigate to `https://<IP-OF-YOUR-SERVER>:8443`.

2. **Access the Web Interface**

   - Open your web browser.
   - Navigate to `https://<IP-OF-YOUR-SERVER>:8443`.
     - Replace `<IP-OF-YOUR-SERVER>` with the local IP address of your server. You can find this by opening Command Prompt and typing `ipconfig`.

## Linux Installation

For Linux users, the installation process is similar:

_(use some base image of your choise, Ubuntu and Debian have been tested)_

0. **Install Dependencies**

   ```sh
   sudo apt-get update && sudo apt-get install -y lib32gcc-s1
   ```


1. **Clone the Repository**

   ```sh
   git clone https://github.com/jacksonthemaster/StationeersServerUI.git
   cd StationeersServerUI
   ```
**1.1 **Or just download the latest release with wget****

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

## Updating StationeersServerUI

To update to the latest version, you can use the built-in update system if enabled in the configuration (see [Configuration](https://github.com/JacksonTheMaster/StationeersServerUI/wiki/Configuration) for `IsUpdateEnabled`).

Alternatively, download the latest release from the [GitHub releases page](https://github.com/JacksonTheMaster/StationeersServerUI/releases) and read the release notes. 
Generally, a MAJOR.minonr.patch release with a MAJOR increase indicates breaking changes that require migration of some sort.


## Next Steps

- [First-Time Setup](First-Time-Setup) - Configure your server for first use
- [Docker Guide](Docker-Guide) - For containerized deployment options
- [Web Interface](Web-Interface) - Learn how to use the web interface
