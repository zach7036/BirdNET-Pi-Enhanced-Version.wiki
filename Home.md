# BirdNET-Pi: Modern Version Installation Guide

Welcome to the BirdNET-Pi Modern Version! This guide will walk you through the process of setting up a fresh, standalone installation of BirdNET-Pi on your Raspberry Pi.

## Requirements
* **Raspberry Pi Hardware:** A Raspberry Pi 5, 4B, 400, 3B+, or 0W2.
  * *Note: Due to the heavy data processing required for the modern Analytics and Insights pages, a newer Raspberry Pi (4B, 400, or 5) is highly recommended for optimal performance.*
* **Storage:** A high-quality MicroSD card (32GB or larger is recommended for long-term recording retention).
* **Audio Input:** A USB Microphone or USB Sound Card.
* **Network:** Access to your local network via Wi-Fi or Ethernet.
* **Software:** A desktop or laptop computer to flash the SD card using the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

---

## 🚀 Step 1: Flashing the Operating System

1. Download, install, and open the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your computer.
2. Click **"CHOOSE DEVICE"** and select your Raspberry Pi model from the list.
3. Click **"CHOOSE OS"** to select the operating system.
   * Go to **"Raspberry Pi OS (other)"**
   * Select **"Raspberry Pi OS Lite (64-bit)"**. *(Note: A 64-bit OS based on Debian 12 Bookworm or Debian 13 Trixie is **required**; do not use older Legacy OS versions.)*
4. Click **"CHOOSE STORAGE"** and select your MicroSD card.
5. Click **"NEXT"**. The imager will ask if you would like to apply OS customisation settings. Click **"EDIT SETTINGS"** to configure your Pi before booting.

### Configuring OS Customization Settings
In the customisation menu, configure the following settings:
* **Set hostname:** Give your device a unique name (e.g., `birdnetpi` or `birdnetpi1`). This will be the web address you use to access the dashboard later (e.g., `http://birdnetpi.local`).
* **Set username and password:** Create a user account for the Raspberry Pi (e.g., username `birder`, and a strong password). You will need this to log into the system securely via SSH.
* **Configure wireless LAN:** Check this box, enter your Wi-Fi network's name (SSID), password, and select your country from the dropdown. *(Skip this if you are using an Ethernet cable).*
* **Set locale settings:** Adjust your Time zone and Keyboard layout accordingly.
* **Services tab:** Check **"Enable SSH"** and select **"Use password authentication"**.

6. Click **"SAVE"**, then confirm **"YES"** to apply the settings. Finally, confirm **"YES"** to write the image to the SD card.
7. Wait while the image is written and verified. Once complete, you will be notified that it is safe to remove the SD card.

---

## 🚀 Step 2: Booting Up the Raspberry Pi

1. Remove the MicroSD card from your computer and insert it into your Raspberry Pi.
2. Plug in your USB Microphone (or Sound Card) and power on the Raspberry Pi.
3. **Wait at least 3-5 minutes** for the system to fully boot, connect to your network, and prepare itself for the first time. 

---

## 🚀 Step 3: Connect via SSH

You will now connect to the Raspberry Pi remotely to run the installation script.
1. Open a terminal emulator on your computer:
   * **macOS / Linux:** Open your default Terminal application.
   * **Windows:** Open PowerShell or Command Prompt.
2. Type the following command to connect to your Pi via SSH, replacing `birder` with the username you created, and `birdnetpi.local` with your chosen hostname:
   ```bash
   ssh birder@birdnetpi.local
   ```
3. If warned about connecting to a newly recognized host, type `yes` and press Enter.
4. Enter the password you set during the OS customization step (the characters will remain invisible as you type) and press Enter. 

You should now see a command prompt indicating you are successfully logged into the Raspberry Pi!

---

## 🚀 Step 4: Installing BirdNET-Pi Modern Version

1. Copy the following installation command:
   ```bash
   curl -s https://raw.githubusercontent.com/zach7036/BirdNET-Pi-Modern-Version/main/newinstaller.sh | bash
   ```
2. Paste the command into your SSH terminal window. *(Note: On Windows PowerShell/PuTTY, you usually right-click to paste; on macOS/Linux, try `Cmd+V` or `Ctrl+Shift+V`)*.
3. Press **Enter**. 

The installation will now run automatically. It will format the environment, pull the latest scripts, configure the backend, and apply the beautiful new UI. **Please be patient.** It may take 15 to 30 minutes depending on your internet connection and the speed of your MicroSD card.

When the installation is completely finished, the system will **automatically reboot**. Your SSH connection will be closed.

---

## 🚀 Step 5: Accessing Your Dashboard & Finalizing Setup

1. Give the Pi a few minutes to boot back up.
2. Open any web browser on a device connected to the same network (Wi-Fi or Ethernet).
3. Navigate to **`http://birdnetpi.local`** (or whichever hostname you entered in Step 1).
   * *Note: Don't worry if the dashboard looks empty or weird at first; the system is just hungry for data. It needs some time to hear its first birds!*

### Final Adjustments
To ensure your system is accurately tracking localized bird presence, you must double-check your coordinates.
1. In the top-right corner of the web interface, click on **"Tools"**.
2. You will be prompted to log in:
   * **Username:** `birdnet`
   * **Password:** *(leave blank)*
3. Click the **"Settings"** tab on the far left.
4. Scroll down and verify your **Latitude** and **Longitude** values. If they were auto-discovered incorrectly, adjust them to accurately reflect your location. 
5. Under settings, you can also claim your **BirdWeather ID**, adjust your **Database Language** (for localized translating of bird names), and explore other "Advanced Settings".
6. When finished, scroll to the bottom and click **"Update Settings"**.

**Happy birding! The microphones are hot, and your system is listening!** 

---

*Note: For further help, troubleshooting, or sharing ideas, please visit the [Discussions and Issues trackers on our official repository.](https://github.com/zach7036/BirdNET-Pi-Modern-Version)*
